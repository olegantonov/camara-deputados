# camara-deputados

[![Python](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![CI](https://github.com/olegantonov/camara-deputados/actions/workflows/publish-clawhub.yml/badge.svg)](https://github.com/olegantonov/camara-deputados/actions/workflows/publish-clawhub.yml)

**English:** [see below](#english).

Skill para agentes de código compatíveis com SKILL.md e cliente Python assíncrono que consulta a API de Dados Abertos da Câmara dos Deputados, para quem pesquisa, apura ou acompanha deputados, proposições, votações e gastos sem montar cada requisição à mão.

![Fluxo em quatro colunas: quem pergunta, a skill e o pacote camara-deputados, as rotas oficiais da API v2 da Câmara e o que volta](docs/fluxo.svg)

## Para quem é

- **Pesquisa:** proposições por tipo, ano e tema; votações por período; composição de órgãos, frentes e blocos.
- **Jornalismo:** agenda do dia, votos de cada deputado numa votação, despesas da cota parlamentar (CEAP).
- **Assessoria:** tramitação, autores e votações de uma proposição; pauta de eventos; membros de comissões.
- **Consulta cidadã:** perfil de um deputado, partidos e a Mesa Diretora.

## Dados e fonte

Fonte: [API de Dados Abertos da Câmara dos Deputados](https://dadosabertos.camara.leg.br), versão 2, em `https://dadosabertos.camara.leg.br/api/v2`. As consultas usam GET público, sem cadastro nem chave. O cliente chama 51 rotas.

| Tema | Rotas |
| --- | --- |
| Deputados e despesas (CEAP) | `/deputados`, `/deputados/{id}`, `/deputados/{id}/despesas`, `/discursos`, `/frentes`, `/orgaos`, `/ocupacoes` |
| Proposições | `/proposicoes`, `/proposicoes/{id}`, `/tramitacoes`, `/votacoes`, `/autores`, `/temas`, `/relacionadas` |
| Eventos e agenda | `/eventos`, `/eventos/{id}`, `/deputados`, `/orgaos`, `/pauta`, `/votacoes` |
| Votações | `/votacoes`, `/votacoes/{id}`, `/votos`, `/orientacoes` |
| Órgãos e comissões | `/orgaos`, `/orgaos/{id}`, `/eventos`, `/membros`, `/votacoes` |
| Partidos, blocos, frentes e grupos | `/partidos`, `/blocos`, `/frentes`, `/grupos` e subrotas |
| Legislaturas e Mesa | `/legislaturas`, `/legislaturas/{id}/mesa` |
| Tabelas de referência | `/referencias/deputados/codSituacao`, `/referencias/proposicoes/codSituacao`, `codTema`, `siglaTipo`, `/referencias/tiposEvento`, `tiposOrgao`, `uf` |

A pasta [`references/`](references/) descreve rotas, formatos de resposta e o cruzamento com o Senado.

## Estado atual

- Versão 1.1.1, conforme `pyproject.toml` e `SKILL.md`. Tags publicadas: `v1.1.0` e `v1.1.1`.
- Python 3.11 ou mais novo. A única dependência de execução é `httpx`.
- O cliente tenta cada requisição até 3 vezes em timeout, erro de conexão ou HTTP 5xx, com espera crescente. Listas seguem o link `next` da API até 50 páginas.
- O workflow [`publish-clawhub.yml`](.github/workflows/publish-clawhub.yml) valida a skill e roda ruff, mypy e os testes de unidade em cada push e pull request. Toda segunda-feira, e sob demanda, roda os testes de integração contra a API real. Numa tag `v*`, publica a skill no ClawHub.
- Limites conhecidos:
  - A API v2 não tem rota de presença. `get_presenca_deputado()` levanta `CamaraValidationError`.
  - `pesquisar_proposicoes(tramitando=True)` levanta `CamaraValidationError`. Use `cod_situacao` com um código de `get_referencias_situacao_proposicao()`.

## Instalação

### Como skill

Clone o repositório na pasta de skills do seu agente. O agente lê `SKILL.md`, consulta `references/` e roda `scripts/camara.py`.

```bash
git clone https://github.com/olegantonov/camara-deputados.git
```

### Como pacote Python

```bash
git clone https://github.com/olegantonov/camara-deputados.git
cd camara-deputados
pip install -r requirements.txt        # httpx
pip install -r requirements-dev.txt    # pacote editável com pytest, ruff e mypy
```

## Exemplo

```python
import asyncio

from camara_client import CamaraClient


async def main():
    client = CamaraClient()
    try:
        partidos = await client.lista_partidos()
        print(f"{len(partidos)} partidos")
        for partido in partidos[:3]:
            print(partido["sigla"], "-", partido["nome"])
    finally:
        await client.close()


asyncio.run(main())
```

Saída real em 18/12/2026:

```text
21 partidos
AVANTE - Avante
CIDADANIA - Cidadania
MDB - Movimento Democrático Brasileiro
```

## Linha de comando

`scripts/camara.py` usa só a biblioteca padrão do Python e imprime o resultado no terminal.

```bash
python3 scripts/camara.py agenda                     # agenda de hoje
python3 scripts/camara.py buscar-pl "energia solar"  # proposições por palavra-chave
python3 scripts/camara.py referencias temas          # códigos de tema
```

| Comando | O que faz |
| --- | --- |
| `agenda [data]` | Agenda do dia, hoje por padrão. Data no formato `AAAA-MM-DD` |
| `deputado <nome>` | Busca deputado por nome |
| `deputado-id <id>` | Perfil de um deputado |
| `ocupacoes <id>` | Ocupações declaradas por um deputado |
| `proposicao <id>` | Detalhes de uma proposição |
| `relacionadas <id>` | Proposições relacionadas |
| `buscar-pl <palavras>` | Busca proposições por palavras-chave |
| `votacoes [data]` | Votações do dia, hoje por padrão |
| `votos <id_votacao>` | Votos de cada deputado numa votação |
| `comissao <sigla>` | Busca comissão por sigla |
| `blocos` | Blocos parlamentares |
| `frentes [legislatura]` | Frentes parlamentares, da legislatura atual por padrão |
| `frente <id>` | Detalhes e membros de uma frente |
| `partido <id>` | Detalhes e membros de um partido |
| `mesa [legislatura]` | Mesa Diretora |
| `referencias <tipo>` | Tabelas de referência: `situacao-dep`, `situacao-prop`, `tipo-prop`, `temas`, `tipos-evento`, `tipos-orgao`, `uf` |

## Métodos do cliente

Todos os métodos são assíncronos e pertencem a `CamaraClient`.

### Deputados

- `lista_deputados(legislatura=None)`
- `buscar_deputado_por_nome(nome, legislatura=None)`
- `get_deputado_detalhe(id_deputado)`
- `get_despesas_deputado(id_deputado, ano=None)`: despesas da CEAP
- `get_discursos_deputado(id_deputado, ...)`
- `get_frentes_deputado(id_deputado)`
- `get_deputado_orgaos(id_deputado)`
- `get_deputado_ocupacoes(id_deputado)`
- `get_presenca_deputado(id_deputado, data_inicio, data_fim)`: levanta erro, a API não oferece presença

### Proposições

- `pesquisar_proposicoes(keywords, sigla_tipo, numero, ano, autor, cod_tema, cod_situacao, tramitacao_senado)`
- `get_proposicao_detalhe(id_proposicao)`
- `get_proposicao_tramitacao(id_proposicao)`
- `get_proposicao_votacoes(id_proposicao)`
- `get_proposicao_autores(id_proposicao)`
- `get_proposicao_temas(id_proposicao)`
- `get_proposicao_relacionadas(id_proposicao)`
- `get_proposicoes_recentes(dias=7)`

### Eventos

- `get_eventos_dia(data=None)`
- `get_eventos_periodo(data_inicio, data_fim)`
- `get_eventos_semana()`
- `get_evento_detalhe(id_evento)`
- `get_evento_deputados(id_evento)`
- `get_evento_orgaos(id_evento)`
- `get_evento_votacoes(id_evento)`
- `get_pauta_evento(id_evento)`

### Votações

- `get_votacoes_periodo(data_inicio, data_fim, id_orgao=None)`
- `get_votacoes_semana()`
- `get_votacao_detalhe(id_votacao)`
- `get_votos_votacao(id_votacao)`
- `get_orientacoes_votacao(id_votacao)`

### Órgãos e comissões

- `lista_orgaos()`
- `get_orgao_detalhe(id_orgao)`
- `get_eventos_orgao_periodo(id_orgao, data_inicio, data_fim)`
- `get_membros_orgao(id_orgao)`
- `get_orgao_membros_periodo(id_orgao, data_inicio, data_fim)`
- `get_votacoes_orgao(id_orgao, ...)`

### Legislaturas, partidos, blocos, frentes e grupos

- `lista_legislaturas()`, `get_legislatura_detalhe(id_legislatura)`, `get_legislatura_mesa(id_legislatura)`
- `lista_partidos()`, `get_partido_detalhe(id_partido)`, `get_partido_membros(id_partido)`
- `lista_blocos()`, `get_bloco_detalhe(id_bloco)`
- `lista_frentes(id_legislatura=None)`, `get_frente_detalhe(id_frente)`, `get_frente_membros(id_frente)`
- `lista_grupos()`, `get_grupo_detalhe(id_grupo)`, `get_grupo_historico(id_grupo)`, `get_grupo_membros(id_grupo)`

### Referências

- `get_referencias_situacao_deputado()`
- `get_referencias_situacao_proposicao()`
- `get_referencias_tipo_proposicao()`: siglas como PL e PEC
- `get_referencias_temas()`
- `get_referencias_tipos_evento()`
- `get_referencias_tipos_orgao()`
- `get_referencias_uf()`

## Erros e logs

```python
from camara_client import (
    CamaraAPIError,         # base de todos os erros
    CamaraConnectionError,  # falha de conexão
    CamaraTimeoutError,     # tempo esgotado
    CamaraNotFoundError,    # HTTP 404
    CamaraValidationError,  # parâmetro inválido
)

try:
    deputados = await client.lista_deputados()
except CamaraTimeoutError:
    print("A API demorou para responder")
except CamaraNotFoundError:
    print("Recurso não encontrado")
except CamaraAPIError as erro:
    print(f"Erro na API: {erro}")
```

O módulo registra avisos no logger `camara_client`. Para ver os detalhes:

```python
import logging

logging.basicConfig(level=logging.DEBUG, format="%(asctime)s - %(name)s - %(levelname)s - %(message)s")
```

## Testes

```bash
pytest -m "not integration"                       # unidade, sem rede
pytest -m integration                             # integração, chama a API real
pytest --cov=camara_client --cov-report=html      # cobertura
```

## Mais exemplos

### Projetos de lei de um ano por palavra-chave

```python
pls = await client.pesquisar_proposicoes(keywords="educação", sigla_tipo="PL", ano=2026)
for pl in pls[:5]:
    print(f"{pl['siglaTipo']} {pl['numero']}/{pl['ano']}: {pl['ementa'][:80]}")
```

### Votações da semana e votos nominais

```python
votacoes = await client.get_votacoes_semana()
if votacoes:
    votos = await client.get_votos_votacao(votacoes[0]["id"])
    print(f"{len(votos)} votos registrados")
```

### Despesas da CEAP somadas por tipo

```python
from collections import Counter

despesas = await client.get_despesas_deputado(id_deputado, ano=2026)
por_tipo = Counter()
for despesa in despesas:
    por_tipo[despesa["tipoDespesa"]] += float(despesa["valorDocumento"])
for tipo, total in por_tipo.most_common(5):
    print(f"{tipo}: R$ {total:,.2f}")
```

`id_deputado` vem de `lista_deputados()` ou `buscar_deputado_por_nome()`.

### Tabelas de referência

```python
temas = await client.get_referencias_temas()
ufs = await client.get_referencias_uf()
```

## Links

- [Portal de Dados Abertos da Câmara](https://dadosabertos.camara.leg.br)
- [Swagger da API v2](https://dadosabertos.camara.leg.br/swagger/api.html)
- [SKILL.md](SKILL.md), instruções para o agente
- [references/](references/), rotas, formatos de resposta e cruzamento com o Senado

## Licença e autoria

Licença MIT. Autor: Daniel Marques ([@olegantonov](https://github.com/olegantonov)).

## English

`camara-deputados` is a skill for coding agents that read `SKILL.md`, plus an async Python client for the Open Data API of Brazil's Chamber of Deputies (Câmara dos Deputados). It is for people who research, report on or follow deputies, bills, votes and expenses and do not want to build each request by hand.

### Who it is for

- **Research:** bills by type, year and topic; votes by period; membership of committees, parliamentary fronts and blocs.
- **Journalism:** the day's agenda, how each deputy voted in a roll call, and expenses under the parliamentary allowance (CEAP).
- **Advisory work:** a bill's progress, authors and votes; event agendas; committee members.
- **Citizens:** a deputy's profile, the parties and the Chamber's Board (Mesa Diretora).

### Data source

All data comes from the [Chamber of Deputies Open Data API](https://dadosabertos.camara.leg.br), version 2, at `https://dadosabertos.camara.leg.br/api/v2`. Requests are public GETs, with no sign-up or key. The client calls 51 routes, listed by topic in [Dados e fonte](#dados-e-fonte); every client method is listed in [Métodos do cliente](#métodos-do-cliente). The [`references/`](references/) folder documents routes, response formats and how to cross-reference records with the Senate.

### Installation

**As a skill:** clone the repository into your agent's skills folder. The agent reads `SKILL.md`, checks `references/` and runs `scripts/camara.py`.

```bash
git clone https://github.com/olegantonov/camara-deputados.git
```

**As a Python package:** requires Python 3.11 or newer. The only runtime dependency is `httpx`.

```bash
git clone https://github.com/olegantonov/camara-deputados.git
cd camara-deputados
pip install -r requirements.txt        # httpx
pip install -r requirements-dev.txt    # pacote editável com pytest, ruff e mypy
```

### Quick start

```python
import asyncio

from camara_client import CamaraClient


async def main():
    client = CamaraClient()
    try:
        partidos = await client.lista_partidos()
        print(f"{len(partidos)} partidos")
        for partido in partidos[:3]:
            print(partido["sigla"], "-", partido["nome"])
    finally:
        await client.close()


asyncio.run(main())
```

Actual output on 2026-12-18:

```text
21 partidos
AVANTE - Avante
CIDADANIA - Cidadania
MDB - Movimento Democrático Brasileiro
```

`scripts/camara.py` uses only the Python standard library and prints results to the terminal. The full command list is in [Linha de comando](#linha-de-comando).

```bash
python3 scripts/camara.py agenda                     # agenda de hoje
python3 scripts/camara.py buscar-pl "energia solar"  # proposições por palavra-chave
python3 scripts/camara.py referencias temas          # códigos de tema
```

### Status and limits

- Version 1.1.1, per `pyproject.toml` and `SKILL.md`. Published tags: `v1.1.0` and `v1.1.1`.
- The client retries each request up to 3 times on timeout, connection error or HTTP 5xx, waiting longer each time. List calls follow the API's `next` link for up to 50 pages.
- API v2 has no attendance route. `get_presenca_deputado()` raises `CamaraValidationError`.
- `pesquisar_proposicoes(tramitando=True)` raises `CamaraValidationError`. Use `cod_situacao` with a code from `get_referencias_situacao_proposicao()` instead.
- All client errors derive from `CamaraAPIError`. See [Erros e logs](#erros-e-logs).
- The [`publish-clawhub.yml`](.github/workflows/publish-clawhub.yml) workflow validates the skill and runs ruff, mypy and the unit tests on every push and pull request. Every Monday, and on demand, it runs the integration tests against the live API. On a `v*` tag, it publishes the skill to ClawHub.
- `pytest -m "not integration"` runs the unit tests without network access; `pytest -m integration` calls the live API.

### License

MIT License. Author: Daniel Marques ([@olegantonov](https://github.com/olegantonov)).
