# ARA 3153 · Agrupador de fretes

**Shipment consolidator · Consolidador de envíos**

## Português

Agrupar volumes por destino em caixas de capacidade fixa com first-fit decrescente. Passe um arquivo JSON ou use a entrada padrão. O agente valida o lote inteiro e escreve as decisões em `items`. Para integrar com outra automação, encadeie a saída JSON ou use `--jsonl` para vários lotes independentes.

```sh
python agent.py --lang pt examples/input.json
```

## English

Pack parcels per destination using first-fit decreasing and a fixed capacity. Pass a JSON file or use standard input. The agent validates the entire batch and writes its decisions to `items`. Pipe the JSON output into your automation or use `--jsonl` for multiple independent batches.

```sh
python agent.py --lang en examples/input.json
```

## Español

Agrupar paquetes por destino con capacidad fija y primer ajuste decreciente. Pasa un archivo JSON o utiliza la entrada estándar. El agente valida el lote completo y escribe las decisiones en `items`. Conecta la salida JSON a tu automatización o usa `--jsonl` para varios lotes independientes.

```sh
python agent.py --lang es examples/input.json
```

## JSON · records

| JSON | Português | English | Español |
|---|---|---|---|
| `destination` | texto não vazio | nonblank text | texto no vacío |
| `parcel` | texto não vazio | nonblank text | texto no vacío |
| `weight` | inteiro positivo | positive integer | entero positivo |
| `capacity` | inteiro positivo | positive integer | entero positivo |

## CLI · Python 3.10+

```sh
python agent.py --example
python agent.py --lang es --schema
python agent.py --lang en --jsonl < batches.jsonl
python -m unittest -v
```

PT · Código de saída 0 indica sucesso, 2 indica erro. Em JSONL, linhas vazias são ignoradas e lotes válidos continuam após um erro.

EN · Exit code 0 means success, 2 indicates an error. In JSONL mode, blank lines are skipped and valid batches continue after an error.

ES · El código de salida 0 indica éxito y 2 indica error. En JSONL se omiten las líneas vacías y los lotes válidos continúan tras un error.

## Exemplo · Example · Ejemplo

[Entrada / Input](examples/input.json) → [Decisões / Decisions / Decisiones](examples/expected.json)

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

- **PT** · Em **Actions → Run agent → Run workflow**, escolha o idioma e cole um lote JSON. Deixe o campo vazio para executar o exemplo. Baixe o artefato `decisions` para obter a saída.
- **EN** · In **Actions → Run agent → Run workflow**, choose a language and paste a JSON batch. Leave the field empty to run the example. Download the `decisions` artifact for the output.
- **ES** · En **Actions → Run agent → Run workflow**, elige el idioma y pega un lote JSON. Deja el campo vacío para ejecutar el ejemplo. Descarga el artefacto `decisions` para obtener la salida.
