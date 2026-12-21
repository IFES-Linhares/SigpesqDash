# SigpesqDash — Dashboard de Pesquisa IFES Campus Linhares

Sistema que coleta automaticamente dados de **projetos, grupos de pesquisa** (SIGPESQ) e
**editais de fomento** (FAPES, CNPq, CAPES, FINEP) e publica um dashboard estático,
visível publicamente via GitHub Pages.

Repositório: [IFES-Linhares/SigpesqDash](https://github.com/IFES-Linhares/SigpesqDash)

## O que o projeto faz

1. **Coleta automática**
   - `bot_sigpesq.py` — loga no SIGPESQ (login com CPF/senha via Playwright) e extrai projetos e grupos.
     A **vigência** (`inicio`/`fim`) de cada projeto é lida no modal "Visualizar" da listagem
     (o SIGPESQ não mostra as datas na tabela). Para pular essa etapa, use `SIGPESQ_VIGENCIA=0`.
   - `coletor_editais.py` — baixa editais públicos de FAPES, CNPq (via Playwright) e FINEP (via API/requests).
   - `coletor.py` — orquestra tudo (`full`, `--bot`, `--edit`).

2. **Gera dados estruturados**
   - `docs/dados.json`, `docs/grupos.json`, `docs/editais.json`, `docs/meta.json` (públicos).
   - Cada projeto traz `inicio` e `fim` (vigência, `dd/mm/aaaa`), além de `anoInicio`, `parecer` etc.
   - `dados/` e `dashboard/` (internos, ignorados pelo git).

3. **Publica um site estático**
   - `dashboard/index.html` — dashboard local (admin/preview).
   - `build_public.py` — gera `docs/index.html` (versão pública, sem backend).
   - `docs/` é servido pelo GitHub Pages (sem Python em produção).

4. **Atualiza sozinho na nuvem**
   - GitHub Action `Coleta diaria de dados` roda o coletor 1x/dia (06:00 em Brasília, ajustável) e faz push de `docs/` se houver mudança.

## Estrutura

- `server.py` — servidor local para preview/admin (dashboard + coleta manual). **Não** é usado em produção.
- `build_public.py` — transforma o dashboard em versão estática para páginas públicas.
- `requirements.txt` — dependências (Playwright, requests).

## Como rodar localmente

**Pré-requisitos:** Python 3.12, `pip install -r requirements.txt` e `playwright install chromium`.

- Preview do site: `python3 server.py` (abre http://127.0.0.1:8080 e coleta no início; use `--skip-coleta` para pular).
- Coletar tudo: `python3 coletor.py`
- Só SIGPESQ: `python3 coletor.py --bot` | Só editais: `python3 coletor.py --edit`
- Só projetos/grupos, sem abrir o modal de vigência (mais rápido): `SIGPESQ_VIGENCIA=0 python3 coletor.py --bot`

A coleta salva os dados **somente se** vier pelo menos metade dos projetos já publicados.
Se o SIGPESQ retornar uma lista muito menor (falha de paginação), nada é sobrescrito;
para forçar mesmo assim, use `SIGPESQ_FORCAR_SALVAR=1`.

## Consultar projetos por vigência

Na aba **Projetos** há a coluna **Vigência** (situação + período) e o filtro **Vigência**:

| Situação | Regra |
| --- | --- |
| Em andamento | hoje entre `inicio` e `fim` (ou sem data de término) |
| A iniciar | `inicio` no futuro |
| Finalizado | `fim` já passou |
| Sem informação | projeto sem as datas no SIGPESQ |

Os KPIs **Em Andamento** e **Finalizados** (no Dashboard) funcionam como atalhos: ao clicar,
a tabela já abre filtrada. O CSV exportado também inclui `Inicio Vigencia`, `Fim Vigencia`
e `Situacao Vigencia`, e o Relatório traz a contagem por situação.

## Projetos em execução do IFES Linhares: grupo, professor e laboratórios

A aba **Projetos** abre por padrão no recorte **IFES Linhares · Em execução**
(`campusExecucao`/`campusLotacao` = Linhares e vigência ativa). O seletor de escopo
(`IFES Linhares · Em execução` / `Todos os projetos`) fica acima dos filtros, e o KPI
**Em Andamento** leva direto para esse recorte.

- **Grupo de pesquisa**: vínculo direto quando o(a) coordenador(a) é liderança de um grupo
  de `grupos.json`; caso contrário, correspondência aproximada pela área do conhecimento
  (marcada como "aproximada").
- **Laboratórios possíveis**: sugestão automática por área do projeto e palavras-chave do
  título, usando o catálogo `LABORATORIOS` embutido em `dashboard/index.html`
  (Bloco B: B-101 a B-205, B-106/208; LaTIC; LaTeC; Laboratório de Biologia; Laboratório de Física).
  As regras (`areas` e `palavras`) ficam no próprio catálogo e podem ser ajustadas ali.
- Novos filtros na aba Projetos: **Grupo de pesquisa** e **Laboratório** (incluindo
  "Sem grupo identificado" e "Sem laboratório específico"). O CSV exportado inclui
  `Grupo de Pesquisa` e `Laboratorios Possiveis`.
- A aba **Relatórios** abre em **IFES Linhares · Em execução** com: panorama (projetos,
  professores, grupos, laboratórios), tabela por projeto (professor, grupo, laboratórios
  possíveis com o motivo da sugestão), consolidado por laboratório, consolidado por grupo
  e lista de projetos sem laboratório específico mapeado. O botão **Imprimir** usa layout
  A4 paisagem. O seletor **Todos os projetos** mantém o relatório geral anterior.
- A aba **Laboratórios** lista o catálogo do campus, quantos projetos em execução cada
  laboratório pode atender e o botão **Ver projetos** (abre Projetos já filtrado por
  aquele laboratório no escopo IFES Linhares · Em execução).

> As sugestões de laboratório e as correspondências aproximadas de grupo são um apoio
> automático: a disponibilidade do espaço deve ser confirmada com a coordenação do
> laboratório e com o portfólio de laboratórios do Integra IFES.

## Editais com link para o PDF / página oficial

Na aba **Editais**, o título de cada edital e o botão **Abrir PDF** / **Abrir página** levam
para o campo `url` de `editais.json` em nova aba:

- quando a URL aponta diretamente para um arquivo `.pdf` (ex.: FAPES e alguns editais da CAPES),
  o botão aparece como **Abrir PDF** e o selo **PDF** é exibido;
- quando a URL é a página oficial da chamada (ex.: CNPq, FINEP e demais CAPES), o botão aparece
  como **Abrir página** e o selo **Página oficial** indica que o PDF/arquivo fica naquela página.

As URLs são validadas para aceitar apenas `http`/`https`. Editais sem `url` válida mostram
"Sem link". Para que um edital passe a abrir o PDF direto, basta que o coletor grave em `url`
o endereço do PDF (como já ocorre com a FAPES).

## Publicação (Rota A — GitHub Pages)

1. A coleta atualiza `docs/`.
2. Commit/push de `docs/` mantém o GitHub Pages do repositório em dia.
3. O site do IFES pode linkar a URL pública gerada pelo Pages.

## Automação na nuvem (GitHub Actions)

- Arquivo: `.github/workflows/coleta.yml`.
- **Secrets necessários** (Settings → Secrets and variables → Actions):
  - `SIGPESQ_CPF` e `SIGPESQ_SENHA` (credenciais do SIGPESQ; a senha é gravada literalmente, ex.: `$`).
- Disparos: cron diário + `workflow_dispatch` (manual).
- Publica `docs/` usando `GITHUB_TOKEN` (sem expor PAT).

## Hospedagem alternativa (Rota B — Hostinger)

Veja [`DEPLOY_HOSTINGER.md`](DEPLOY_HOSTINGER.md). O site é estático, então basta enviar o conteúdo de `docs/`
para a pasta pública do Hostinger (via FTP). Não há runtime Python no servidor.

## Segurança

- Credenciais do SIGPESQ ficam **apenas** em secrets do GitHub (ou digitadas no prompt do `server.py`); nunca em arquivos/código.
- Tokens de acesso pessoal (PAT) não são usados na automação; só `GITHUB_TOKEN`.
- Evite expor PAT/senhas em chat/logs — revogue se vazarem.

## Observações

- **Cota**: o site é estático (sem API) → sem risco de sobrecarga por tráfego. As cotas do GitHub (minutos de Actions e banda do Pages) são folgadas para este uso.