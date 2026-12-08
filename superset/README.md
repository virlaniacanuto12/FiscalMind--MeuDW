# Apache Superset — Dashboards do FiscalMind

O Superset é a interface de dashboards do FiscalMind. Ele lê os dados do Data Warehouse (`fiscalmind_dw`) e mostra os indicadores de compras em gráficos e filtros interativos.

Este guia explica como instalar o Superset no seu computador, importar o dashboard da equipe, receber atualizações e publicar alterações.

---

## 1. Como funciona

```
Docker
├── superset        Interface web (http://localhost:8088)
└── superset-db     PostgreSQL 16, só para o Superset
                    (usuários, gráficos, dashboards e conexões)

PostgreSQL do seu computador
└── fiscalmind_dw   Data Warehouse, carregado pelo Airflow
```

- O **PostgreSQL 16 do Docker** guarda apenas as configurações do Superset. Ele não recebe notas fiscais.
- O **`fiscalmind_dw`** continua no PostgreSQL do seu computador. O Superset só **lê** os dados dele, com o usuário `superset_leitura`, que recebe permissão apenas de leitura nas tabelas do schema `dw`. A conexão no Superset também bloqueia comandos de escrita.
- Cada integrante tem o **próprio** Superset, com o próprio login. O dashboard é compartilhado por **um único arquivo**: `superset/dashboards/fiscalmind_analise_compras.zip`.

### Arquivos

| Arquivo | Função |
|---|---|
| `airflow/dockerfile.superset` | Constrói a imagem do Superset 6.1.0 com o driver do PostgreSQL |
| `airflow/docker-compose.superset.yaml` | Define o Superset, o banco interno e a inicialização automática |
| `airflow/superset_config.py` | Chave de segurança, banco interno, formato brasileiro de números e datas (1.234,56 e dd/mm/aaaa), moeda BRL e a paleta de cores **FiscalMind Dark** |
| `superset/dashboards/fiscalmind_analise_compras.zip` | Dashboard da equipe: conexão, 5 datasets, 13 gráficos, 4 filtros, layout e CSS |

---

## 2. Pré-requisitos

- Docker Desktop instalado e em execução.
- Repositório atualizado (`git pull`).
- O `fiscalmind_dw` criado no PostgreSQL do seu computador e **com dados**, ou seja, as DAGs do Airflow já executadas ao menos uma vez. O Airflow não precisa estar ligado para ver o dashboard: ele só é necessário para carregar ou atualizar os dados.
- Acesso ao pgAdmin, conectado ao `fiscalmind_dw`, com um usuário que possa criar usuários e conceder permissões (normalmente o dono das tabelas ou o administrador do banco, como o `postgres`).

---

## 3. Primeira instalação

Faça esta parte **uma única vez**. Se você já tem o Superset instalado, vá para o item 6.2.

### 3.1. Configurar o `.env`

No arquivo `airflow/.env` (o mesmo usado pelo Airflow), **acrescente** ao final as variáveis do Superset que estão no `airflow/.env.example`. Não substitua o arquivo inteiro: as variáveis do Airflow precisam continuar lá.

```
SUPERSET_SECRET_KEY=
SUPERSET_DB_PASSWORD=
SUPERSET_ADMIN_USERNAME=admin
SUPERSET_ADMIN_PASSWORD=
SUPERSET_ADMIN_EMAIL=admin@fiscalmind.local
```

Para gerar a chave e a senha do banco interno, rode no PowerShell e copie os dois valores:

```powershell
python -c "import secrets; print('SUPERSET_SECRET_KEY=' + secrets.token_hex(32)); print('SUPERSET_DB_PASSWORD=' + secrets.token_hex(24))"
```

Em `SUPERSET_ADMIN_PASSWORD`, defina a senha que você vai usar para entrar no Superset.

> **Importante:** os valores gerados ficam só no seu `.env`, que nunca vai para o GitHub. Depois da primeira instalação, **não altere a `SUPERSET_DB_PASSWORD`**: o banco interno já foi criado com ela, e mudar a variável não muda a senha do banco. O Superset deixaria de conseguir se conectar.

### 3.2. Criar o usuário `superset_leitura` no Data Warehouse

O dashboard se conecta ao DW com o usuário `superset_leitura`. Cada integrante precisa criá-lo no **próprio** `fiscalmind_dw`.

No pgAdmin, conectado ao `fiscalmind_dw`, descubra primeiro o dono das tabelas do schema `dw`:

```sql
SELECT DISTINCT tableowner FROM pg_tables WHERE schemaname = 'dw';
```

Depois execute o script abaixo, com o mesmo usuário administrador do pré-requisito, trocando:
- `TROQUE_ESTA_SENHA` pela senha que você vai digitar ao importar o dashboard. Evite usar apóstrofo (`'`) na senha: ele encerra o texto no SQL;
- `SEU_USUARIO` pelo nome retornado na consulta acima.

```sql
DO $$
BEGIN
    IF EXISTS (SELECT 1 FROM pg_roles WHERE rolname = 'superset_leitura') THEN
        ALTER ROLE superset_leitura LOGIN PASSWORD 'TROQUE_ESTA_SENHA';
    ELSE
        CREATE ROLE superset_leitura LOGIN PASSWORD 'TROQUE_ESTA_SENHA';
    END IF;
END
$$;

GRANT CONNECT ON DATABASE fiscalmind_dw TO superset_leitura;
GRANT USAGE ON SCHEMA dw TO superset_leitura;
GRANT SELECT ON ALL TABLES IN SCHEMA dw TO superset_leitura;

-- Tabelas criadas no futuro por SEU_USUARIO também poderão ser lidas.
-- Se a consulta mostrou mais de um dono, repita este comando para cada um.
ALTER DEFAULT PRIVILEGES FOR ROLE SEU_USUARIO IN SCHEMA dw
    GRANT SELECT ON TABLES TO superset_leitura;
```

O script pode ser executado novamente sem erro: se o usuário já existir, apenas a senha é atualizada.

### 3.3. Subir o Superset

Na pasta `airflow`:

```powershell
docker compose -f docker-compose.yaml -f docker-compose.superset.yaml up -d superset
```

O comando indica só o serviço `superset`. O Docker sobe junto o `superset-db` e o `superset-init`, que são dependências dele, e não mexe no Airflow. Na primeira vez, o Docker também constrói a imagem e prepara o banco interno sozinho. Pode levar alguns minutos.

Confira o resultado:

```powershell
docker compose -f docker-compose.yaml -f docker-compose.superset.yaml ps -a superset-db superset-init superset
```

O esperado é:

| Serviço | Status |
|---|---|
| `superset-db` | `Up (healthy)` |
| `superset-init` | `Exited (0)`: terminou com sucesso |
| `superset` | `Up (healthy)` |

> **Nome do projeto Docker.** Execute os comandos sempre na pasta `airflow`. Se você costuma subir o Airflow com `-p <nome>` (ou definiu `COMPOSE_PROJECT_NAME` no `.env`), use o mesmo nome em **todos** os comandos deste guia: iniciar, parar, ver logs e conferir status. Com um nome diferente, o Docker trata os comandos como outro projeto e cria um segundo conjunto de contêineres e volumes.

### 3.4. Importar o dashboard

1. Abra `http://localhost:8088` e entre com o `SUPERSET_ADMIN_USERNAME` e a `SUPERSET_ADMIN_PASSWORD` do seu `.env`.
2. No menu superior, clique em **Dashboards**.
3. No canto superior direito, clique no ícone de **importar**.
4. Selecione `superset/dashboards/fiscalmind_analise_compras.zip`.
5. No campo de senha da conexão **FiscalMind DW**, digite a senha do `superset_leitura` (item 3.2).
6. Clique em **Import** e abra o dashboard **FiscalMind - Análise Gerencial de Compras**.

Os números exibidos são os do **seu** `fiscalmind_dw`.

Confira a importação: em **Charts**, devem aparecer os **13 gráficos** do item 4.2; em **Datasets**, os **5 datasets** do item 4.1.

---

## 4. Conteúdo do dashboard

### 4.1. Datasets e métricas

Todos os datasets são **virtuais** (consultas SQL sobre o schema `dw`) e ficam dentro do ZIP. Para ver ou alterar a consulta: **Datasets → editar → Source**.

| Dataset | Uma linha é | Métricas salvas | Uso |
|---|---|---|---|
| **FiscalMind - Compras** | um item de nota fiscal de compra | `valor_total_compras` = `SUM(valor_produto)` | Cartões, pizza, tabelas, tabela dinâmica e filtros do dashboard |
| **FiscalMind - Alerta de custo** | um produto em um mês | `count` | Alertas de variação de custo e de volume atípico |
| **FiscalMind - Tendência semanal** | uma semana | `valor_compras_semana`, `tendencia_semana`, `inclinacao_semanal`, `r2_regressao` | Regressão linear do valor comprado |
| **FiscalMind - Previsão semanal** | um método de previsão em uma semana | `valor_serie`, `dam`, `eqm`, `reqm`, `epam` | Série temporal e acurácia das previsões |
| **FiscalMind - Escolha do alfa** | um valor de α testado | `reqm_alfa` = `MAX(reqm)` | Curva de escolha do α pelos mínimos quadrados |

Os gráficos do dataset **Compras** usam métricas escritas no próprio gráfico (aba **Custom SQL**), por exemplo o ticket médio: `SUM(valor_produto) / NULLIF(COUNT(DISTINCT nota), 0)`.

### 4.2. Gráficos

| Nº | Gráfico | Tipo | Dataset |
|---|---|---|---|
| 01 | Valor total de compras | Big Number | Compras |
| 04 | Ticket médio por nota fiscal | Big Number | Compras |
| 07 | Compras por região do fornecedor | Pizza | Compras |
| 09 | Concentração de compras por fornecedor (%) | Tabela | Compras |
| 10 | Monitoramento da variação dos preços de aquisição | Tabela | Compras |
| 11 | Alertas de variação de custo | Tabela | Alerta de custo |
| 12 | Variação atípica de volume | Barras | Alerta de custo |
| 13 | Tendência semanal das compras (regressão linear) | Misto (barras e linha) | Tendência semanal |
| 14 | Variação semanal da tendência | Big Number | Tendência semanal |
| 16 | Compras por região e mês (tabela dinâmica) | Tabela dinâmica | Compras |
| — | Série temporal: previsão semanal das compras | Linha | Previsão semanal |
| — | Acurácia dos métodos de previsão (menor é melhor) | Barras | Previsão semanal |
| — | Escolha do α pelos mínimos quadrados | Linha | Escolha do alfa |

A aparência do dashboard (fundo, cartões e títulos) vem do **CSS do dashboard**, que vai dentro do ZIP. A paleta **FiscalMind Dark** fica no `airflow/superset_config.py` (item 6.2).

### 4.3. Regras dos alertas, da regressão e da previsão

Os limites abaixo são **regras de negócio** definidas pela equipe. Para alterá-los, edite o SQL do dataset (**Datasets → editar → Source**).

| Indicador | Regra |
|---|---|
| **Alerta de custo** | Compara o custo médio ponderado do mês com o da **compra anterior** do mesmo produto. Alta: subiu 10% ou mais. Queda: caiu 10% ou mais. Estável: variou menos de 10%. |
| **Volume atípico** | Compara a quantidade do mês com a média mensal do produto (meses com compra). Acima do normal: 1,5 vez a média ou mais. Abaixo do normal: metade da média ou menos. Exige pelo menos 3 meses de compra; com menos, fica como "Histórico insuficiente". |
| **Regressão linear** | Reta do valor comprado por semana, calculada no PostgreSQL com `REGR_SLOPE`, `REGR_INTERCEPT` e `REGR_R2`. A inclinação mostra quanto o valor sobe ou desce por semana; o R² mostra quanto da variação a reta explica. |
| **Previsão semanal** | Compara o valor real de cada semana com médias móveis (k = 3 e k = 4) e com a suavização exponencial. O α da suavização é escolhido pelos **mínimos quadrados**: o SQL testa α de 0,001 a 0,999 e fica com o de menor EQM. A acurácia (DAM, EQM, REQM e EPAM) é medida a partir do 5º período, para que todos os métodos sejam comparados nas mesmas semanas. As 4 semanas seguintes ao histórico são a previsão. |
| **Escolha do α** | Mostra o REQM para α de 0,01 a 0,99; o ponto mais baixo da curva é o α escolhido. |

Os alertas, a regressão e a previsão são calculados sobre **todo o histórico**. Os filtros do dashboard só escondem linhas; eles não refazem as comparações, a reta nem as previsões.

### 4.4. Filtros e exploração

- **Filtros do dashboard:** Período, Região, Categoria (NCM) e Fornecedor. Depois de escolher os valores, clique em **Apply filters**. No filtro Período, prefira o tipo **Advanced**, com datas: opções como "Last month" contam a partir de hoje e podem não ter dados.
- **Drill by:** clique com o botão direito numa barra ou fatia (por exemplo, uma região) e escolha outra coluna (Fornecedor, Produto...) para detalhar.
- **Drill to detail:** clique com o botão direito e veja as linhas que formam aquele valor.

### 4.5. Limitações dos dados atuais

- A `fato_compra` ainda não filtra o **CFOP**: devoluções e bonificações entram nos valores.
- Os dados de teste cobrem poucos meses. Por isso os alertas, a regressão e a previsão são **demonstrativos**.

---

## 5. Usuário gerente (somente consulta)

Usuários **não** vão no ZIP: cada integrante cria o seu no próprio Superset. Nunca coloque senhas no GitHub.

1. **Publicar o dashboard:** o dashboard já vem como **Published** no ZIP. Confira no topo do dashboard; se estiver **Draft**, clique para trocar. Dashboards em rascunho só aparecem para os donos.
2. **Criar o papel:** em **Settings → List Roles → + Role**, crie o papel `Gerente`. Em **Permissions**, digite `FiscalMind` na busca e marque a permissão `database access on [FiscalMind DW]`. Ela libera os **5 datasets** de uma vez, inclusive os que forem criados depois. (Alternativa: marcar uma `datasource access` para **cada um** dos 5 datasets; nesse caso, todo dataset novo precisa ser marcado também.)
3. **Criar o usuário:** em **Settings → List Users → + User**, preencha nome, usuário, e-mail e senha, e marque os papéis **Gamma** e **Gerente**.
4. **Testar:** numa janela anônima, entre com o usuário criado. O dashboard deve abrir com os 13 gráficos, filtros e drill, e **sem** o botão **Edit dashboard**.

O papel **Gamma** é o perfil de consulta do Superset: o gerente não altera os gráficos nem o dashboard da equipe, nem mexe em conexões, datasets e usuários. Os dados continuam protegidos pelo `superset_leitura`, que só tem permissão de leitura no DW.

> Ao reimportar o dashboard (item 6.2), os datasets são recriados. Se o papel `Gerente` usa `datasource access`, marque de novo os 5 datasets. Com `database access`, nada muda.

---

## 6. Uso diário

Todos os comandos são executados na pasta `airflow`, **sempre com os dois arquivos** (`-f`) e indicando os serviços do Superset, para não afetar o Airflow:

| Ação | Comando |
|---|---|
| Ligar | `docker compose -f docker-compose.yaml -f docker-compose.superset.yaml up -d superset` |
| Desligar | `docker compose -f docker-compose.yaml -f docker-compose.superset.yaml stop superset superset-db` |
| Ver status | `docker compose -f docker-compose.yaml -f docker-compose.superset.yaml ps -a superset-db superset-init superset` |
| Ver logs | `docker compose -f docker-compose.yaml -f docker-compose.superset.yaml logs superset` |

Usuários, gráficos e dashboards ficam guardados no volume do Docker e continuam disponíveis depois de desligar o computador.

> ⚠️ **Nunca use `down -v`.** O `-v` apaga o volume do banco interno, com todos os seus dashboards, gráficos e usuários.

> ⚠️ **Não use `restart` para ligar o Superset.** O `restart` não liga o `superset-db`; se ele estiver parado, o Superset não abre. Use sempre o comando **Ligar** (`up -d superset`), que sobe as dependências e também aplica mudanças do `superset_config.py`.

> Os logs podem mostrar senhas do seu `.env`. Não os compartilhe sem antes apagar essas linhas.

### 6.1. Receber uma atualização da equipe

1. Na raiz do projeto: `git pull`.
2. Na pasta `airflow`, ligue (ou religue) o Superset com o comando **Ligar**. Se o `superset_config.py` mudou, é esse comando que aplica a mudança. Espere o `superset` ficar `Up (healthy)`.
3. Siga o item 6.2.

### 6.2. Reimportar o dashboard

> **Por que apagar antes?** Ao importar um ZIP, o Superset **substitui só o dashboard**. Datasets e gráficos que já existem no seu Superset (mesmo identificador) são **mantidos como estão**, ou seja, as versões antigas continuam. Por isso, antes de importar uma versão nova, apague os objetos do FiscalMind. A **conexão FiscalMind DW não deve ser apagada**.

Apague nesta ordem:

1. **Dashboards:** marque **FiscalMind - Análise Gerencial de Compras** e apague (**Bulk select → Delete**). Se houver mais de um com esse nome, apague todos.
2. **Charts:** clique em **Bulk select**, marque todos os gráficos do FiscalMind (os numerados 01 a 17 e os de série temporal, acurácia e escolha do α) e apague.
3. **Datasets:** clique em **Bulk select**, marque os datasets que começam com **FiscalMind -** e apague.
4. **Não apague** nada em **Settings → Database Connections**.
5. Importe o ZIP (item 3.4). Se pedir a senha da conexão, digite a do `superset_leitura`.
6. Confira: **13 gráficos** em **Charts**, **5 datasets** em **Datasets** e o dashboard abrindo com dados. Recarregue a página com **Ctrl+F5**.
7. Se você tem o usuário gerente, confira o item 5.

Apagar os objetos do FiscalMind **não apaga dados**: o `fiscalmind_dw` não é alterado. Gráficos que você criou e ainda não exportou serão perdidos; exporte-os antes, se precisar.

---

## 7. Criar indicadores e atualizar o dashboard da equipe

Qualquer integrante pode criar indicadores no próprio Superset. Para que a equipe receba a alteração, é preciso exportar um ZIP novo e publicá-lo no GitHub.

> **Regra: uma pessoa altera o dashboard por vez.** O ZIP não pode ser mesclado pelo Git. Se duas pessoas publicarem versões ao mesmo tempo, a última apaga as alterações da outra.

### Passo a passo

1. **Avise a equipe** de que vai alterar o dashboard.
2. **Atualize o repositório** (`git pull`) e crie uma branch: `git checkout -b <seu-nome>/<assunto>`.
3. **Parta da versão mais recente:** reimporte o ZIP do repositório seguindo o item 6.2 (apagar e importar).
4. **Crie ou altere o gráfico:** em **Charts → + Chart**, escolha o dataset, o tipo de gráfico e as métricas. Ao salvar, escolha o dashboard em **Add to dashboard**. Ao alterar um gráfico existente, use **Save (Overwrite)**: o **Save as** cria uma cópia nova, sem vínculo com o dashboard.
5. **Posicione o gráfico no dashboard:** abra o dashboard, clique em **Edit dashboard**, arraste o gráfico para o lugar desejado e salve.
6. **Exporte o dashboard:** em **Dashboards**, exporte **FiscalMind - Análise Gerencial de Compras**. Logo depois, aperte **Ctrl+J** no navegador para pegar o arquivo **mais recente**: todos os exports começam com `dashboard_export_` e é fácil abrir um antigo.
7. **Copie o arquivo** para o projeto, **sempre com o mesmo nome**, e confira o conteúdo:
   ```powershell
   Copy-Item "$HOME\Downloads\NOME_DO_ARQUIVO.zip" superset\dashboards\fiscalmind_analise_compras.zip -Force
   tar -tf superset/dashboards/fiscalmind_analise_compras.zip
   ```
   A lista deve mostrar o gráfico novo em `charts/` (e o dataset novo em `datasets/`, se houver). Não descompacte o ZIP dentro do repositório.
8. **Publique só o ZIP** (e este README, se mudou). Nunca use `git add .`:
   ```powershell
   git add superset/dashboards/fiscalmind_analise_compras.zip
   git commit -m "feat: adiciona indicador <nome do indicador> ao dashboard"
   git push -u origin <seu-nome>/<assunto>
   ```
   Abra um Pull Request para a `main`.
9. Depois do merge, **avise a equipe** para seguir o item 6.1.

Se o novo indicador precisar de uma coluna que o dataset não tem, edite a consulta em **Datasets → editar → Source**. A alteração vai junto no ZIP exportado.

Se o indicador precisar comparar uma linha com outra (por exemplo, um mês com o anterior do mesmo produto), de uma regressão ou de uma previsão, uma métrica não resolve: crie um dataset virtual no **SQL Lab** (**Save dataset**), como os datasets *Alerta de custo*, *Tendência semanal* e *Previsão semanal*.

---

## 8. Problemas comuns

| Sintoma | Causa provável | Solução |
|---|---|---|
| `required variable ... is missing a value` | Falta uma variável no `.env` | Conferir o item 3.1 |
| `superset-init` com `Exited (1)` | Falha na inicialização | Ver o motivo com `docker compose -f docker-compose.yaml -f docker-compose.superset.yaml logs superset-init` |
| `localhost:8088` não abre | O `superset-db` está parado (por exemplo, depois de um `restart`) ou o Superset ainda está iniciando | Usar o comando **Ligar** do item 6, esperar `Up (healthy)` no **Ver status** e recarregar a página |
| `Metric '...' does not exist` ou gráfico sem as alterações novas depois de importar | Dataset ou gráfico antigo continuou no Superset: a importação não substitui o que já existe | Seguir o item 6.2 (apagar e importar) |
| Dois dashboards com o mesmo nome | Versão antiga importada antes | Seguir o item 6.2 |
| Erro de conexão ao importar ou ao abrir os gráficos | `superset_leitura` não existe, senha errada ou sem permissão | Refazer o item 3.2 e reimportar, digitando a mesma senha |
| Porta 8088 em uso | Outro Superset já está ligado | Desligar o outro antes de subir este |
| Valores sem R$ ou no formato 1,234.56; paleta FiscalMind Dark não aparece | O Superset não leu o `superset_config.py` atualizado | `git pull`, comando **Ligar** do item 6 e Ctrl+F5 |
| Gráfico novo não aparece no ZIP exportado | O gráfico não está vinculado ao dashboard (coluna **On dashboards** vazia em **Charts**), ou foi aberto um export antigo | Abrir o gráfico, **Save → Save (Overwrite)**, escolher o dashboard em **Add to dashboard**, exportar de novo e pegar o arquivo mais recente com Ctrl+J |
| O usuário gerente não vê o dashboard ou alguns gráficos | Dashboard em rascunho, ou papel sem acesso aos 5 datasets | Publicar o dashboard e conferir o item 5 |
| Dashboard vazio ou sem dados | O `fiscalmind_dw` ainda não tem dados, ou o `superset_leitura` não tem acesso às tabelas | Executar as DAGs do Airflow, conferir o item 3.2 e os filtros do dashboard |
