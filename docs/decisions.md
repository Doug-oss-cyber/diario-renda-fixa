# Decisões do projeto

## Problema e usuários

O diário nasceu de uma necessidade minha e de conhecidos que operam com renda fixa. Cada um anota as operações 
de um jeito: uns com gíria e abreviação, outros com informações faltando, e alguns misturam operação, opinião, 
sonho e dúvida no mesmo texto. Isso dificulta organizar um histórico. O programa transforma esses relatos em 
registros com campos fixos e organiza o que a pessoa relatou, não recomenda, sugere nem avalia investimentos.

> 1º Caso limpo: "Apliquei 10.000 reais num CDB do Banco Inter, 105% do CDI, vence em janeiro de 2029, liquidez no vencimento."; 

> 2º Gíria e abreviação: "botei 5k na LCA do BDMG, 84% do CDI, vencimento em setembro de 2028, mas com resgate todo santo dia"; 

> 3º Expressões regionais e pouca experiência ou conhecimento: "Tenho um dinheirin na poupança da Caixa, vi um dia desses, tinha aumentado uns 300 reais, um dia, quem sabe, ajeito minha casinha, nem que eu coloque 50 real lá todo mês."; 

> 4º Motivo misturado com opinião: "Reinvesti os 15 mil da LCI que venceu numa debênture da Vale, IPCA + 7,5%, achei a taxa boa demais, mas não sei se é arriscado."

## Entrada e saída

O usuário informa uma anotação em texto livre pelo terminal. O programa
imprime um registro em JSON.

**Entrada**

Apliquei 10.000 reais num CDB do Banco Inter, 105% do CDI, vence em janeiro de 2029, liquidez no vencimento.


**Saída**

```json
{
  "operacao_valida": true,
  "motivo_invalida": null,
  "operacoes": [
    {
      "tipo_operacao": "aplicacao",
      "data_operacao": null,
      "produto": "CDB",
      "emissor": "Banco Inter",
      "valor": 10000.0,
      "indexador": "CDI",
      "taxa_tipo": "percentual_do_indexador",
      "taxa_valor": "105%",
      "data_vencimento": "2029-01",
      "liquidez": "no vencimento",
      "motivo_declarado": null,
      "campos_ausentes": ["data_operacao"],
      "ambiguidades": []
    }
  ],
  "observacoes": null
}
```
## Por que um LLM
Os relatos vêm em texto livre, com gíria, expressões regionais, abreviação, informação faltando, sonhos, e
opinião misturada com operação. Regras fixas (regex, palavras-chave, algoritmos comuns) não cobrem essa  variedade. 
O LLM interpreta o texto e devolve campos fixos e estruturados; o código valida a forma e recalcula o que é 
determinístico (campos_ausentes).

## Acesso ao LLM (provedor, modelo, API REST)

O provedor é escolhido pela variável `LLM_PROVEDOR` (padrão: `ollama`). O núcleo da aplicação
não muda: só o `llm_client.py` conhece o formato de cada API.

- **Gemini** (Google AI Studio, plano gratuito): API REST `generateContent`, modelo
  `gemini-3.1-flash-lite`. Usado no início do projeto e na demonstração em vídeo, que roda na
  máquina do estudante. A chave (`LLM_API_KEY`) é obrigatória e vai só no cabeçalho
  `x-goog-api-key`, nunca na URL.
- **Ollama** (servidor institucional da plataforma Devel Lab): API de chat `/api/chat`, modelo
  `qwen3.5:9b-q4_K_M`, com `format: "json"` e `think: false`. Só é acessível de dentro do
  container da plataforma e não exige credencial.

Por que dois provedores: o Gemini foi escolhido primeiro porque o LLM institucional ainda não
estava liberado em 03/11/2026. Depois da liberação (migração em 10/11/2026), o Ollama passou a
ser o padrão. Em 26/11/2026 o Gemini voltou como opção selecionável, porque a demonstração deve
rodar na máquina do estudante (orientação da mentora) e o servidor institucional não é
alcançável de fora da plataforma.
Alternativas descartadas: manter só o Ollama (impediria demonstrar a execução local) ou só o
Gemini (não aproveitaria a infraestrutura da capacitação).

## Parâmetros configurados

Todos por variável de ambiente, sem alterar o código (tabela completa no README):

- `LLM_TEMPERATURE=0`: extração precisa de respostas consistentes.
- `LLM_MAX_TOKENS=2048`: relatos com mais de uma operação geram JSON longo.
- `LLM_TIMEOUT_SEGUNDOS=120`: o modelo de 9B da plataforma é compartilhado e a
  primeira chamada após a subida pode demorar; com o Gemini a resposta levou cerca de 2 s.
  (O valor inicial era 30 s.)
- `LLM_ESPERA_PRONTIDAO_SEGUNDOS=180`: só Ollama; o servidor leva 1 a 2 minutos para
  responder depois que o container sobe.
- `LLM_PROVEDOR`, `LLM_VERIFICAR_SSL` e `LLM_CA_BUNDLE`: escolha do provedor e do
  tratamento do certificado HTTPS.
- `LOG_ARQUIVO`: grava também em arquivo o registro de execução (opcional).

## Organização do código

Um módulo por responsabilidade, na ordem do fluxo:

| Responsabilidade | Módulo |
|---|---|
| Captura da entrada e apresentação do resultado | `cli.py` |
| Carregamento da configuração | `config.py` |
| Preparação da solicitação | `prompts.py` e `montar_requisicao` em `llm_client.py` |
| Chamada ao modelo | `llm_client.py` |
| Tratamento da resposta | `parser.py` |
| Erros com mensagem ao usuário | `erros.py` |
| Registro de execução, só metadados | `registro.py` |

O `cli.py` só captura a entrada, chama as outras camadas e imprime; não tem lógica de
configuração, de chamada nem de validação.

## Tratamento de erros

- Toda falha de configuração, rede ou resposta do modelo vira uma exceção própria
(`erros.py`) com mensagem curta para o usuário. O programa nunca mostra traceback e nunca
inclui a chave nas mensagens, e encerra com código de saída 1. A tradução de status HTTP
em exceção fica concentrada no `llm_client`, para a CLI só apresentar a mensagem.

- Como o LLM institucional leva 1 a 2 minutos para responder após o container subir, o
cliente espera o servidor ficar pronto antes de chamar o modelo, em vez de falhar na
primeira tentativa. A lista completa de situações e mensagens está no README.

- A chamada ao modelo não é repetida automaticamente. Para evitar
gastar a cota gratuita. A única repetição
é a espera de prontidão do servidor Ollama, que consulta o endereço até responder.

- O parser valida a **forma** da resposta (JSON, estrutura, tipos, valores aceitos e formatos de
data), não o **conteúdo**: ele não sabe se um emissor ou uma taxa foram preenchidos
corretamente pelo modelo. Essa fronteira está assumida como limitação.

- Credencial: com o Gemini, ausente e inválida são testadas de verdade contra a API. O Ollama
interno não exige credencial, então nele esses dois casos são cobertos por testes simulados,
como o enunciado prevê.

## Casos de teste

- Gabarito: 10 relatos fictícios com resultado esperado (estrutura verificada por teste).
- 70 testes simulados, sem rede (configuração, cliente dos dois provedores, parser, CLI, erro
  inesperado e registro sem dados sensíveis). [Rode `pytest -q` e confira o número.]
- Testes reais com o Gemini (26/11/2026): fluxo normal, anotação vazia, credencial inválida,
  credencial ausente e modelo inexistente.
- Execução real com o Ollama na plataforma (13/11/2026) e falhas observadas (servidor subindo,
  certificado autoassinado).
- Evidências em `docs/evidences.md`.

- Não há repetição automática da chamada ao modelo.
- Não há histórico nem banco de dados: o programa só imprime o JSON.
- O script que executaria o gabarito completo contra o modelo e compararia os resultados não
  foi implementado; os 10 casos servem como referência e a estrutura é testada.
- Não valida o conteúdo extraído, só a forma.

## Critérios de aceite

- Entrada vazia é rejeitada, sem chamar o modelo.
- Cada erro previsto gera mensagem compreensível, sem traceback e sem a chave.
- Os logs e as mensagens não trazem chave, relato do usuário, resposta do modelo nem
  mensagens de erro de terceiros.
- Os testes simulados passam sem acesso à rede e cobrem as funcionalidades e os requisitos.
- A execução real funciona no caso normal e falha de forma controlada nos casos de erro.
- Outra pessoa consegue instalar, configurar e executar seguindo só o README.

## Mudanças de ideia durante o projeto

- 02/11/2026

  Inicialmente o projeto seria voltado para operações de renda variável na Nasdaq, 
  principalmente nos setores de tecnologia e inteligência artificial, porém como é 
  algo não tão comum quanto operações de renda fixa em meu meio, a ideia para um 
  diário de operações de investimentos de renda fixa foi mantida, mas com um segmento 
  distinto e mais conhecido. No caso 7 do gabarito, havia um trecho entre parênteses ("pós-fixado com spread, 
  diferente de % do CDI") que foi removido para não entregar a resposta ao modelo.
  

- 03/11/2026

   O campo campos_ausentes é calculado em código, e não pelo modelo, por ser uma
   derivação determinística (diferença entre os campos esperados e os extraídos).
   Isso evita erros do modelo nessa checagem e reduz tokens de saída.  A escolha pelo modelo Gemini é temporária haja vista que o LLM institucional ainda 
  não tinha sido liberada nesta data.


- 10/11/2026

  O LLM institucional foi liberado, e o cliente foi migrado do Gemini para o Ollama
  (`/api/chat`). Com ele, credencial ausente e inválida passaram a ser demonstradas por
  testes simulados, e foi preciso esperar o servidor subir (1 a 2 minutos).


- 26/11/2026

  O Gemini voltou como provedor selecionável (`LLM_PROVEDOR`). A mentora orientou que a
  demonstração rode na máquina do estudante, e o servidor institucional só é acessível de
  dentro da plataforma. Com isso, as demonstrações de credencial ausente e inválida voltaram
  a ser reais.

## Resultados e limitações

- 04/11/2026
  
  - Caso 6, motivo_declarado: "reserva". Isso é a origem do dinheiro, e o prompt diz 
  que origem pode contar como motivo.
  - Caso 6, taxa_valor. O modelo devolveu "8,67% a.a" e o gabarito tem "8,67% a.a.". 
  Isso não é erro do modelo, e sim a necessidade de normalizar o texto na comparação.
  

- 13/11/2026

   - Limitação do certificado HTTPS. O servidor da LLM institucional (ingress do Kubernetes)
  ainda não tem certificado válido para o seu endereço. Ele apresenta o certificado de
  reserva do controlador (Kubernetes Ingress Controller Fake Certificate, DNS:ingress.local),
  cujo nome não bate com o host e que pode mudar a cada reinício. Por isso o LLM_CA_BUNDLE
  não resolve o problema.
  
  - Como contorno temporário, a verificação do certificado foi desativada
  (LLM_VERIFICAR_SSL=false), com aviso no log a cada execução. Com isso a conexão deixa de
  ser autenticada e fica sujeita a interceptação, inclusive da chave de API. A correção
  definitiva depende da configuração do certificado na plataforma; depois dela, o
  contorno deve ser removido.

  - Execução real na plataforma (Ollama, verificação do certificado desativada).
  Anotação simples ("Tirei 1500 do CDB de liquidez diaria do Nubank"): o modelo devolveu um
  resgate correto, com os campos ausentes calculados pelo código.


- 26/11/2026
  - Execução real com o Gemini no código final. Com "ficaram uns 6 mil lá", o modelo
    classificou como `resgate_parcial` e colocou o saldo em `observacoes`, e não em `valor`.
    Os quatro cenários de falha (anotação vazia, chave inválida, chave ausente e modelo
    inexistente) responderam com a mensagem esperada. O gabarito completo não foi executado
    contra o modelo.

## Uso de ferramentas de IA

Usei o Claude (Anthropic) como apoio durante todo o projeto. A ideia do diário surgiu em
02/11/2026.

| Tarefa delegada | O que aproveitei | O que corrigi ou decidi eu | Como verifiquei |
|---|---|---|---|
| Escopo, schema de saída e gabarito | Delimitação do projeto e revisão do schema | Escolhi o tema, os 10 casos e removi dica do caso 7 | Leitura e testes do gabarito |
| Esqueleto de `config.py`, `llm_client.py`, `cli.py` | Estrutura inicial | A refatoração para usar mais de um modelo | `pytest`, execuções reais |
| Migração para o Ollama, espera de prontidão, Dockerfile | Estrutura do cliente e do container | Nome de variável errado que os testes acusaram e bloco de erro duplicado que fazia o laço continuar | Testes simulados, logs reais da plataforma |
| Diagnóstico do certificado HTTPS | Roteiro de diagnóstico | A hipótese de usar o certificado do servidor como CA não se confirmou (nome `ingress.local`); mantive a verificação ligada por padrão | Fingerprint conferido com `openssl`, logs |
| Testes e registro de execução | Esqueleto dos testes | Organização em diretórios e decisões sobre os escopos de testes (unidade e integração) | `pytest` (70 testes) |
| Provedor Gemini selecionável | Estrutura | O modelo mais adequado em Google AI Studio | Testes e rodada real |
| README, evidências, relatório e roteiro do vídeo | Rascunhos | Editei o roteiro e o li com a minha própria voz | Revisão e conferência com as execuções |

Defini o problema, o escopo, o gabarito e os critérios; rodei e conferi as execuções reais;
revisei, testei e ajustei o código e os textos sugeridos.
