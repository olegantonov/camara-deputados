# Changelog

Todas as mudanças relevantes deste projeto ficam registradas aqui, no formato
[Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/), com uma seção por mês.
As versões publicadas no ClawHub saem por tag `v*`. Entre parênteses, os commits de
cada item.

## 2026-12 (ainda sem versão publicada)

### Corrigido

- `scripts/camara.py`: se a API de legislaturas falhar, a legislatura atual passa a
  ser calculada pela data (quatro anos a partir de 1º de fevereiro; a 58ª começa em
  01/02/2027), em vez de abortar com erro. A ajuda do CLI dos comandos `frentes` e
  `mesa` deixa de citar a 57 como padrão e passa a dizer "legislatura atual".
  (`afa4f0f`)

### Alterado

- README reescrito com a explicação de uso e o diagrama do fluxo em `docs/fluxo.svg`.
  (`20449a8`)
- README com uma seção em inglês. (`3842c49`)

## 2026-08 (versões 1.1.0 e 1.1.1)

### Adicionado

- `scripts/validate_skill.py`, que valida o frontmatter do `SKILL.md`. (`a003a9e`)
- Referências novas: `references/cross-house.md`, sobre consultas que envolvem a
  Câmara e o Senado, e `references/response-shapes.md`, com o formato das respostas
  da API. (`a003a9e`)
- Testes de contrato contra a API real, que rodam toda segunda-feira e sob demanda,
  separados da publicação. (`c9b7c25`)

### Alterado

- `SKILL.md` reescrito: descrição nova e autor, versão e licença no bloco `metadata`.
  (`a003a9e`)
- `camara_client.py`, o CLI `scripts/camara.py` e `references/api-endpoints.md`
  revisados para validar e reforçar os contratos da skill, com os testes unitários e
  de integração ajustados. (`a003a9e`)
- A publicação no ClawHub passa a sair só por tag `v*`, depois da validação, e não
  mais a cada push. (`c9b7c25`)

## 2026-04

### Adicionado

- Dia 18: suíte de testes, com 20 testes unitários com mock e 5 de integração
  contra a API real; README com exemplos de uso e referência dos métodos;
  `requirements.txt` e `requirements-dev.txt`. (`36902e8`)
- Dia 18: retry com backoff exponencial também para erros HTTP 5xx, limite de 50
  páginas em `_get_list()` e endpoints novos (orientações de bancada em votação,
  membros de órgão, pauta de evento, membros de órgão por período e órgãos de um
  deputado). (`516b56a`)
- Dia 18: `.gitignore`, licença MIT e `pyproject.toml` (build, pytest e ruff).
  (`49d8603`)
- Dia 19: 22 métodos novos no `CamaraClient`: ocupações do deputado, proposições
  relacionadas, deputados, órgãos e votações de evento, votações de órgão, blocos
  parlamentares, frentes parlamentares (lista, detalhe e membros), detalhe e membros
  de partido, mesa diretora da legislatura e 7 métodos `get_referencias_*`. Também os
  parâmetros `tema` e `tramitacao_senado` em `pesquisar_proposicoes`, 8 comandos novos
  no CLI (`ocupacoes`, `relacionadas`, `blocos`, `frentes`, `frente`, `partido`,
  `mesa` e `referencias`), 16 testes unitários (36 no total) e a seção de
  peculiaridades da API no `SKILL.md`. (`1c9f8b0`)
- Dia 22: publicação automática no ClawHub a cada push, com aumento automático da
  versão patch. (`911ba13`, `1877e15`, `fe1ef9c`, `c60cc82`)
- Dia 22: autor, versão e licença no cabeçalho do `SKILL.md`. (`cdc1048`)

### Corrigido

- `_get_list()` passou a usar `_get_raw()` com retry em vez de chamar o httpx direto.
  (`516b56a`)
- `get_proposicoes_recentes()` passou a enviar os parâmetros de data. (`516b56a`)
- `pesquisar_proposicoes()` usa `codSituacao=903` no lugar de `situacao=TRAMITANDO`.
  (`516b56a`)
- A legislatura deixou de ser fixa em 57 e virou parâmetro opcional. (`516b56a`)
- Erros de digitação em português nas docstrings. (`516b56a`)
- Caracteres Unicode de junção (ZWJ) removidos e nome do autor corrigido no README.
  (`cdc1048`)

## 2026-03 (versão 1.0.0)

### Adicionado

- Dia 4: versão inicial, com `SKILL.md`, referência de endpoints e CLI. (`85d28b7`)
- Dia 10: cliente assíncrono `camara_client.py` com httpx (deputados, proposições,
  votações, eventos e demais consultas básicas) e seção do cliente Python no
  `SKILL.md`. (`588791a`)
