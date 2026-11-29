# Diário de operações de renda fixa

Transforma anotações livres de investimentos de renda fixa em registros
estruturados (JSON) para um diário de operações.

Projeto P0 (TrendsIA), em Python, com chamada REST a um LLM. O provedor é escolhido
por variável de ambiente: **Gemini** (Google AI Studio) ou **Ollama** (servidor
institucional da plataforma Devel Lab).

**Vídeo de demonstração:** https://www.youtube.com/watch?v=p_xIPmpylTU

## Problema, público e limites

**Problema.** Quem investe em renda fixa costuma anotar as operações de formas muito
diferentes: com gíria e abreviação, com informações faltando, ou misturando operação,
opinião e dúvida no mesmo texto. Isso dificulta montar um histórico organizado.

**Público.** Pessoas físicas que registram suas operações em texto livre (uso individual).

**Resultado esperado.** A partir de uma anotação, o programa imprime um registro com
campos fixos (tipo de operação, produto, emissor, valor, taxa, vencimento, liquidez etc.),
indicando o que o relato não informou.

**Limites do projeto.** O programa **só organiza o que a pessoa relatou**: não recomenda,
não sugere e não avalia investimentos, não confere se valores e taxas existiram e não
guarda histórico (apenas imprime o JSON). Não há banco de dados nem interface web, e o
foco é o português do Brasil.

## Por que um LLM

Os relatos têm gíria, abreviações, informação faltando e opinião misturada com
operação. Regras fixas (expressões regulares, palavras-chave) não cobrem essa variedade.
O LLM interpreta o texto e devolve os campos fixos; o código valida a **forma** da
resposta e recalcula `campos_ausentes`, que é uma derivação determinística e não deve
depender do modelo.

## Como funciona

```text
entrada → configuração → preparação da solicitação → chamada ao modelo → tratamento da resposta → saída
 cli        config           prompts                    llm_client           parser                 cli
```

1. O `cli` recebe a anotação (argumento, variável `DIARIO_ANOTACAO` ou terminal) e rejeita
   entrada vazia.
2. O `config` lê e valida as variáveis de ambiente (`.env`).
3. O `prompts` monta o prompt de sistema (regras e exemplos) e coloca o relato entre tags.
4. O `llm_client` chama o provedor escolhido. No Ollama, espera antes o servidor ficar pronto.
5. O `parser` valida o JSON, normaliza os campos e recalcula `campos_ausentes`.
6. O `cli` imprime o resultado, ou uma mensagem de erro compreensível.

## Pré-requisitos

- Python 3.10 ou superior (testado com Python 3.12.3; a imagem Docker usa `python:3.12-slim`)
- **Gemini:** uma chave de API do Google AI Studio (aistudio.google.com), plano gratuito,
  e conexão com a internet
- **Ollama:** acesso de rede a um servidor Ollama com o modelo já baixado
  (nos testes: `qwen3.5:9b-q4_K_M`). O servidor institucional da plataforma Devel Lab só
  é acessível de dentro do container
- Docker, só para executar na plataforma

### Versões

| Componente | Versão |
|---|---|
| Python | 3.12.3 |
| requests | 2.34.2 |
| python-dotenv | 1.2.4 |
| pytest (só desenvolvimento) | 9.2.0 |

## Instalação

```bash
git clone https://github.com/Doug-oss-cyber/diario-renda-fixa.git
cd diario-renda-fixa
python -m venv .venv
source .venv/bin/activate            # Linux/macOS
pip install -r requirements-dev.txt  # desenvolver e rodar os testes (inclui requirements.txt)
```

Para apenas executar o programa: `pip install -r requirements.txt`.
No Windows (PowerShell), ative o ambiente com `.venv\Scripts\Activate.ps1`.

## Configuração do acesso ao LLM

```bash
cp .env.example .env
```

Edite o `.env`. Ele guarda a chave e **nunca vai para o Git** (está no `.gitignore`).
O `.env.example` traz as duas configurações, a do Gemini e, comentada, a do Ollama.

| Variável | Obrigatória | Padrão | O que é |
|---|---|---|---|
| `LLM_PROVEDOR` | não | `ollama` | `gemini` ou `ollama` |
| `LLM_BASE_URL` | sim | — | Endereço base. Gemini: `https://generativelanguage.googleapis.com/v1beta`. Ollama: o endereço do servidor (`http://` ou `https://`) |
| `LLM_MODEL` | sim | — | Gemini: `gemini-3.1-flash-lite` (o usado nos testes). Ollama: `qwen3.5:9b-q4_K_M` |
| `LLM_API_KEY` | Gemini: sim. Ollama: não | — | Chave de API (segredo). No Ollama, só se o servidor exigir (enviada como `Bearer`) |
| `LLM_TEMPERATURE` | não | `0` | Baixa, para respostas consistentes na extração |
| `LLM_MAX_TOKENS` | não | `2048` | Limite de saída. Relatos com mais de uma operação geram JSON longo |
| `LLM_TIMEOUT_SEGUNDOS` | não | `120` | Tempo máximo de espera pela resposta do modelo |
| `LLM_ESPERA_PRONTIDAO_SEGUNDOS` | não | `180` | Só Ollama: quanto esperar o servidor responder antes de chamar o modelo (o container pode levar 1 a 2 minutos para subir); `0` faz uma única tentativa |
| `LLM_VERIFICAR_SSL` | não | `true` | `false` desativa a verificação do certificado HTTPS (veja abaixo) |
| `LLM_CA_BUNDLE` | não | — | Caminho de um arquivo de CA própria para validar o servidor; tem prioridade sobre `LLM_VERIFICAR_SSL` |
| `LOG_ARQUIVO` | não | — | Caminho de um arquivo para gravar também o registro de execução (veja "Registro de execução") |
| `DIARIO_ANOTACAO` | não | — | Anotação lida de variável de ambiente (usada no container, que não tem terminal) |

Como cada provedor é chamado:

- **Gemini:** API REST `generateContent`, com `responseMimeType: application/json`. A chave
  vai no cabeçalho `x-goog-api-key`, nunca na URL.
- **Ollama:** API de chat (`/api/chat`), com `format: "json"` e `think: false`. A chave, se
  existir, vai em `Authorization: Bearer`.

Outro provedor exige adaptar o `llm_client.py`.

### Certificado HTTPS

Por padrão o certificado do servidor é verificado (isso não se aplica ao Gemini, que usa
certificado público). Se o servidor ainda não tem um certificado válido para o seu endereço
(por exemplo, um ingress de Kubernetes que apresenta o certificado de reserva do
controlador), a chamada falha com "Não foi possível validar o certificado HTTPS do
servidor da LLM."

- **Solução correta:** configurar um certificado válido no servidor e, se for de uma CA
  própria, apontar `LLM_CA_BUNDLE` para ela.
- **Contorno temporário:** `LLM_VERIFICAR_SSL=false`. O programa registra um aviso a cada
  execução. Sem verificação, o tráfego fica exposto a interceptação, inclusive a chave de
  API, então **não use em produção nem com dados reais**.

## Execução

```bash
export PYTHONPATH=src
python -m diario_rf.cli "Tirei 1500 do CDB de liquidez diária do Nubank, ficaram uns 6 mil lá."
```

A anotação vem, nesta ordem, de: argumento da linha de comando, variável `DIARIO_ANOTACAO`
ou terminal (o programa pede `Anotação:`). No PowerShell, defina antes
`$env:PYTHONPATH="src"`.

Códigos de saída: `0` sucesso; `1` erro previsto, com mensagem ao usuário; `2` erro
inesperado, sem traceback.

No Ollama, antes de chamar o modelo, o programa espera o servidor responder (até
`LLM_ESPERA_PRONTIDAO_SEGUNDOS`). Se o container acabou de subir, a primeira execução pode
levar alguns minutos.

### Reproduzir os cenários de falha (Gemini)

Variáveis exportadas na linha de comando têm prioridade sobre o `.env`:

```bash
python -m diario_rf.cli ""                                       # anotação vazia
LLM_API_KEY=chave-falsa python -m diario_rf.cli "oi"             # credencial inválida
LLM_API_KEY=" " python -m diario_rf.cli "oi"                     # credencial ausente
LLM_MODEL=modelo-inexistente python -m diario_rf.cli "oi"        # modelo não encontrado
```

No PowerShell, use `$env:NOME="valor"` antes do comando e `Remove-Item Env:NOME` depois.

### Execução em container (plataforma Devel Lab)

A plataforma recebe uma imagem Docker exportada em `.tar`; ela não compila o código. Nome
da imagem: o identificador exigido pela plataforma (seu e-mail em minúsculas, sem
caracteres especiais, ex.: `SEU_IDENTIFICADOR:latest`).

```bash
docker build -t SEU_IDENTIFICADOR:latest .
docker save --output SEU_IDENTIFICADOR.tar SEU_IDENTIFICADOR:latest
```

No dashboard, envie o `.tar` e configure as variáveis, uma por linha e sem aspas:

```text
LLM_PROVEDOR=ollama
LLM_BASE_URL=https://llm-internal.softex:9001
LLM_MODEL=qwen3.5:9b-q4_K_M
LLM_ESPERA_PRONTIDAO_SEGUNDOS=180
DIARIO_ANOTACAO=Tirei 1500 do CDB de liquidez diaria do Nubank
```

O programa não escuta porta (é um CLI): ele roda, imprime o resultado e termina. A saída
fica em **Logs** do dashboard. O espaço persistente do container é `/persistent` (por
exemplo, `LOG_ARQUIVO=/persistent/diario.log`).

O `Dockerfile` tem dois estágios. O último (`app`) é o padrão. O estágio `diagnostico`
mostra o certificado que o servidor apresenta (`scripts/obter_certificado.py`):

```bash
docker build --target diagnostico -t SEU_IDENTIFICADOR:latest .
```

## Exemplos

Saídas reais; o modelo pode variar a redação entre execuções.

**1. Relato com operação** (Gemini, 26/11/2026)

Entrada:

> Tirei 1500 do CDB de liquidez diária do Nubank, ficaram uns 6 mil lá.

Saída:

```json
{
  "operacao_valida": true,
  "motivo_invalida": null,
  "operacoes": [
    {
      "tipo_operacao": "resgate_parcial",
      "data_operacao": null,
      "produto": "CDB",
      "emissor": "Nubank",
      "valor": 1500.0,
      "indexador": null,
      "taxa_tipo": null,
      "taxa_valor": null,
      "data_vencimento": null,
      "liquidez": "diária",
      "motivo_declarado": null,
      "campos_ausentes": [
        "data_operacao",
        "indexador",
        "taxa_tipo",
        "taxa_valor",
        "data_vencimento"
      ],
      "ambiguidades": []
    }
  ],
  "observacoes": "O autor menciona que ficaram aproximadamente 6 mil reais no investimento após o resgate."
}
```

**2. Relato sem operação realizada** (intenção, sem recomendação do modelo)

Entrada:

> Estou pensando em aplicar 20 mil em algum Tesouro Prefixado, o que vocês mandam?

Saída:

```json
{
  "operacao_valida": false,
  "motivo_invalida": "Intenção e pedido de recomendação; nenhuma operação realizada.",
  "operacoes": [],
  "observacoes": null
}
```

**3. Erro tratado** (credencial inválida)

```text
Erro: A API recusou a credencial (chave inválida ou sem permissão). Confira o valor de LLM_API_KEY.
```

**4. Erro tratado** (servidor ainda não respondeu)

```text
Erro: A LLM ainda não respondeu (último erro: HTTP 502). Se o container acabou de iniciar, aguarde 1 a 2 minutos e tente novamente.
```

## Erros tratados

Cada situação gera uma mensagem curta, sem traceback e sem expor a chave. O programa
encerra com código de saída 1 (e 2 para um erro inesperado).

| Situação | Mensagem ao usuário |
|---|---|
| Anotação vazia | A anotação está vazia. Escreva o relato da operação. |
| Credencial ausente (Gemini, ou servidor que exige chave) | Credencial ausente: defina LLM_API_KEY no arquivo .env (veja o .env.example). |
| Configuração inválida | Variáveis ausentes ou valores inválidos no .env, com o nome da variável |
| Modelo ou endereço não encontrado (404) | Modelo ou endereço não encontrado. Confira LLM_MODEL e LLM_BASE_URL no .env. |
| Credencial inválida | A API recusou a credencial (chave inválida ou sem permissão). Confira o valor de LLM_API_KEY. |
| Servidor não respondeu na espera de prontidão (Ollama) | A LLM ainda não respondeu (último erro: ...). Se o container acabou de iniciar, aguarde 1 a 2 minutos e tente novamente. |
| Serviço indisponível (500, 502, 503, 504) | O serviço do modelo está indisponível ou sobrecarregado. Tente novamente em alguns minutos. |
| Limite de uso atingido (429) | Limite de uso do serviço atingido. Aguarde um pouco e tente novamente. |
| Certificado HTTPS inválido | Não foi possível validar o certificado HTTPS do servidor da LLM. |
| Falha de comunicação | Não foi possível conectar ao serviço. Verifique sua conexão e o endereço do servidor. |
| Timeout | O modelo demorou demais para responder. Tente novamente ou aumente LLM_TIMEOUT_SEGUNDOS no .env. |
| Resposta bloqueada (Gemini) | O serviço bloqueou a resposta para esta entrada. |
| Resposta vazia, cortada ou fora do formato | O modelo devolveu uma resposta vazia ou em formato inesperado. Se foi cortada pelo limite de tokens, a mensagem sugere aumentar LLM_MAX_TOKENS. |
| Erro inesperado (código 2) | Erro: ocorreu um problema inesperado. Veja o registro de execução. |

## Registro de execução

O programa registra a execução no console (`stderr`), que aparece em **Logs** na
plataforma, e, se `LOG_ARQUIVO` estiver definida, também em arquivo.

Entram apenas metadados: tamanho da entrada, modelo, duração, quantidade de operações e o
**nome** do tipo de erro. Nunca entram: chave, relato do usuário, resposta do modelo nem
mensagens de erro de terceiros. Há testes automáticos que verificam isso.

```text
2026-11-26 20:18:57,072 INFO execucao_iniciada entrada_caracteres=69
2026-11-26 20:18:57,073 INFO config_carregada modelo=gemini-3.1-flash-lite
2026-11-26 20:18:58,784 INFO sucesso operacoes=1 duracao_s=1.7
```

## Testes

```bash
pip install -r requirements-dev.txt
pytest
```

São 70 testes, que rodam sem acesso à rede.

**Testes simulados (automáticos).** Todos os testes da pasta `tests/` usam respostas
simuladas e não chamam o LLM: configuração (provedor e opções de SSL), cliente HTTP dos dois
provedores (cada status de erro, timeout, sem rede, espera de prontidão), parser, entrada
vazia, CLI, erro inesperado e registro de execução. Eles também verificam que a chave e o
relato nunca aparecem nas mensagens de erro nem no registro. O arquivo
`tests/gabarito.jsonl` traz 10 relatos fictícios com o resultado esperado e tem a sua
estrutura verificada por teste.

**Testes reais (manuais).** Executados com o serviço de verdade, com as saídas registradas
em [`docs/evidences.md`](docs/evidences.md):

| Cenário | Provedor | Tipo |
|---|---|---|
| Fluxo normal com um relato de uma operação | Gemini | real |
| Anotação vazia | Gemini | real |
| Credencial inválida (chave falsa) | Gemini | real |
| Credencial ausente (sem `LLM_API_KEY`) | Gemini | real |
| Modelo inexistente (404) | Gemini | real |
| Fluxo normal na plataforma (13/11/2026, verificação do certificado desativada, versão anterior do código) | Ollama | real |
| Servidor subindo (502 e `ReadTimeout`) e espera de prontidão | Ollama | real (observado) |
| Certificado autoassinado do servidor | Ollama | real (observado) |
| LLM sem responder (falha de comunicação) | Ollama | real (observado) |
| Credencial inválida e ausente (também cobertas por testes simulados) | Ollama | simulado |
| Demais erros (429, 5xx, timeout, falha de rede, resposta vazia, cortada ou bloqueada, JSON inválido, erro inesperado) | ambos | simulado |

## Estrutura do projeto

```text
src/diario_rf/
  config.py      lê e valida as variáveis de ambiente
  prompts.py     prompt de sistema, exemplos e montagem da entrada
  llm_client.py  monta a requisição, espera o servidor (Ollama), chama o modelo e extrai o texto
  parser.py      valida o JSON e recalcula campos_ausentes
  erros.py       exceções com mensagens para o usuário
  registro.py    registro de execução, sem dados sensíveis
  cli.py         captura a entrada e apresenta o resultado
tests/           testes automáticos (unit, integration, helpers) e gabarito.jsonl
scripts/         obter_certificado.py (diagnóstico do certificado do servidor)
certs/           certificados (os .pem não são versionados)
Dockerfile       imagem para a plataforma (estágios diagnostico e app)
requirements.txt / requirements-dev.txt / .env.example
docs/decisions.md    decisões, resultados, limitações e uso de IA
docs/evidences.md    evidências dos testes reais
RELATORIO_EXECUCAO.md  relatório de execução
```

## Histórico e entregas

As entregas dos três níveis estão marcadas por tags: `p0-basico`, `p0-intermediario` e
`p0-avancado`. O histórico mostra a evolução por commits, e as branches de
desenvolvimento foram integradas à `main` por pull request.

## Limitações conhecidas

- O parser valida a **forma** do JSON, não o **conteúdo**. O modelo pode errar: por exemplo,
  em testes com o Gemini, numa anotação sem instituição citada ("no banco"), ele preencheu
  `emissor` com a palavra genérica "banco".
- O programa registra o que foi dito: não confere se valores e taxas existiram, nem avalia
  isenção de imposto ou risco.
- A resposta pode variar entre execuções, mesmo com temperatura baixa. O modelo do Ollama é
  pequeno (9B, quantizado em q4), então relatos longos ou ambíguos têm mais risco de erro.
- Quando o relato não traz data, `data_operacao` fica nula: o programa não assume a data
  do envio.
- O Gemini gratuito está sujeito a indisponibilidade (503) e a limites de uso (429).
- O servidor Ollama pode levar de 1 a 2 minutos para responder após iniciar. A primeira
  chamada ao modelo depois disso também pode demorar mais; se estourar o tempo, aumente
  `LLM_TIMEOUT_SEGUNDOS`.
- Com `LLM_VERIFICAR_SSL=false` a conexão não é autenticada (veja "Certificado HTTPS").
- O gabarito tem apenas 10 casos, em português do Brasil.

## Privacidade

Use apenas anotações **fictícias**. O texto é enviado ao servidor configurado em
`LLM_BASE_URL`, e este projeto não controla como ele armazena ou usa o conteúdo. O plano
gratuito do Google AI Studio pode usar o conteúdo enviado para melhorar produtos do Google.
Não coloque dados reais de investimentos seus ou de outras pessoas.

## Decisões e uso de IA

As decisões de projeto, os resultados dos testes e a declaração do uso de ferramentas
de IA estão em [`docs/decisions.md`](docs/decisions.md) e no
[`RELATORIO_EXECUCAO.md`](RELATORIO_EXECUCAO.md).