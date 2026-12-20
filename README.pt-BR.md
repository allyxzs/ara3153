# ARA 3153 · Agrupador de fretes

![ARA 3153](docs/banner.svg)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

Agrupar volumes por destino em caixas de capacidade fixa com first-fit decrescente.

O `agent.py` original, `examples/`, `test_agent.py` e `.github/workflows/agent.yml` da primeira versão deste repositório foi **mantido sem alterações**; este complemento adiciona a interface web, READMEs trilíngues separados, changelog, licença, banner e testes da interface.

## Interface web

Abra o `index.html` no navegador (ou o site do GitHub Pages quando publicado). Edite as linhas, aperte **Calcular** e leia as decisões. Linhas e preferência de idioma ficam só no seu navegador (`localStorage`); sem conta e nada é enviado.

## Campos de entrada

| JSON | Campos de entrada | |
|---|---|---|
| `destination` | Destino | texto não vazio |
| `parcel` | Volume | texto não vazio |
| `weight` | Peso | inteiro positivo |
| `capacity` | Capacidade da caixa | inteiro positivo |

## Como rodar

```sh
python agent.py --lang pt examples/input.json
python agent.py --schema
python agent.py --lang pt --jsonl < batches.jsonl
python -m unittest -v
node tests/run.mjs
```

## Decisões do exemplo incluído

[examples/input.json](examples/input.json) → [examples/expected.json](examples/expected.json)

```json
[
  {
    "destination": "Rio",
    "oversize": "c"
  },
  {
    "destination": "Rio",
    "parcels": [
      "a",
      "b"
    ],
    "free": 0
  }
]
```

## GitHub Actions

Em **Actions → Run agent → Run workflow**, escolha o idioma e cole um lote JSON. Deixe o campo vazio para executar o exemplo. Baixe o artefato `decisions` para obter a saída.

## Limites honestos

É uma calculadora determinística pequena, não um sistema de estoque: não conecta em ERP, transportadora ou marketplace, não valida contra estoque real, e as decisões valem o que valerem as linhas digitadas. Valores monetários são centavos inteiros onde o campo indica.
