# Relatório de execução

**Vídeo** (não listado, com legendas em português; ative em CC): https://www.youtube.com/watch?v=p_xIPmpylTU
**Transcrição:** [`docs/transcricao_video.md`](docs/transcricao_video.md)

## Evolução por nível

- **Básico:** CLI em Python que recebe uma anotação livre de renda fixa, chama um LLM
  (Gemini, via REST) e imprime um JSON estruturado. Prompt com regras e exemplos,
  parser que valida o JSON, e gabarito de 10 relatos fictícios.
- **Intermediário:** código separado em módulos (entrada, configuração, prompt,
  cliente, parser, erros), entrada vazia bloqueada, erros previstos com mensagem
  compreensível, testes simulados e `.env.example`. A chamada passou para o Ollama
  interno da plataforma (container Docker), com espera pela inicialização da LLM.
- **Avançado:** parâmetros do modelo por variável de ambiente, registro de execução
  sem dados sensíveis, versões documentadas, teste da lógica local sem chamada real,
  validação em ambiente limpo e vídeo.

## Decisões principais

| Decisão | Alternativa considerada | Justificativa |
|---|---|---|
| `campos_ausentes` calculado pelo código | Pedir ao modelo | É uma derivação determinística; evita erro do modelo e reduz tokens |
| O parser valida a forma do JSON, não o conteúdo | Validar também o conteúdo (emissor, taxas) | Escopo do projeto; a limitação está assumida e documentada |
| Verificação do certificado desativada por opção explícita (padrão: verificar), usada só contra o servidor interno e com dados fictícios | Validar com o certificado oficial (`LLM_CA_BUNDLE`) | O servidor apresenta o certificado de reserva do ingress (`ingress.local`), sem CA oficial disponível; ticket aberto em 11/11/2026, sem resposta até 26/11/2026 |
| Provedor selecionável por `LLM_PROVEDOR` (Gemini e Ollama), com Ollama como padrão | Manter só o Ollama interno | O servidor institucional só é alcançável de dentro da plataforma, e a demonstração deve rodar na máquina do estudante (orientação da mentora). Com o Gemini, credencial ausente e inválida voltam a ser testadas de verdade |

## Testes e resultados

| Teste | Entrada ou situação | Resultado esperado | Resultado obtido |
|---|---|---|---|
| Fluxo normal (real, Gemini) | "Tirei 1500 do CDB de liquidez diária do Nubank, ficaram uns 6 mil lá." | `resgate_parcial`, CDB, Nubank, 1500.0, saldo em `observacoes` | Conforme esperado (26/11/2026) |
| Fluxo normal (real, plataforma/Ollama) | "Tirei 1500 do CDB de liquidez diaria do Nubank" | `resgate`, CDB, Nubank, 1500.0, liquidez diária | Conforme esperado (13/11/2026; verificação do certificado desativada) |
| Entrada vazia (real) | `""` | "A anotação está vazia", sem chamar o modelo | Conforme esperado (26/11/2026) |
| Credencial inválida (real, Gemini) | `LLM_API_KEY=chave-falsa` | Mensagem de credencial inválida, sem expor a chave | Conforme esperado (26/11/2026) |
| Credencial ausente (real, Gemini) | `LLM_API_KEY` vazia | Mensagem de credencial ausente, sem chamada de rede | Conforme esperado (26/11/2026) |
| Modelo inexistente (real, Gemini) | `LLM_MODEL=modelo-inexistente` | "Modelo ou endereço não encontrado" | Conforme esperado (26/11/2026) |
| Servidor subindo (real, observado, Ollama) | Container recém-iniciado | Espera de prontidão e depois resposta | 502 e `ReadTimeout` por ~1 min 30 s, depois resposta (13/11/2026) |
| Certificado inválido (real, observado, Ollama) | Servidor com certificado autoassinado | Mensagem compreensível, sem traceback | "Não foi possível validar o certificado HTTPS do servidor da LLM." (11/11/2026) |
| Credencial ausente e inválida (simulados, Ollama) | 401 sem e com `LLM_API_KEY` | Mensagem de cada caso, sem expor a chave | Conforme esperado |
| Timeout, resposta vazia, cortada e JSON inválido (simulados) | Respostas falsas | Mensagem específica de cada caso | Conforme esperado |
| Erro inesperado (simulado) | `RuntimeError` dentro do cliente | Mensagem genérica, código 2, sem traceback | Conforme esperado |
| Registro sem dados sensíveis (simulado) | Relato com marcador fictício | Log só com metadados | Conforme esperado |
| Suíte completa | `pytest` | Todos passam | 70 passaram na data de 26/11/2026 |

Reais: Gemini (fluxo normal, entrada vazia, credencial inválida e ausente, modelo inexistente) e plataforma com Ollama (execução, servidor subindo, certificado). Simulados: os demais, nos 70 testes automáticos.

## Falhas e limitações

**Certificado do servidor da LLM.**
- *O que aconteceu:* na primeira execução real, a conexão falhou com `self-signed certificate`.
- *Como foi identificado:* logs da plataforma e o detalhe do erro de SSL; o certificado obtido do servidor era o de reserva do controlador de ingress (SAN `ingress.local`, que não cobre `llm-internal.softex`).
- *Como foi tratado:* o programa encerra com mensagem compreensível; o manual (seção 4) orienta confiar na CA oficial, que não foi fornecida. Abri ticket no Help Center em 11/11/2026, sem resposta até 26/11/2026. Para seguir, desativei a verificação de forma explícita e documentada.
- *Por que permanece:* O manual pede reativar a validação antes de construir e enviar a imagem, o que não foi possível porque o servidor não tem certificado válido; por isso o padrão do código continua sendo verificar, e o contorno é uma opção explícita e registrada em log. E 
                      o LLM_CA_BUNDLE não resolve porque o nome do certificado (ingress.local) não bate com o host. A demonstração com o Gemini não é afetada, porque ele usa certificado público.

**Qualidade do modelo.** No Básico, com o Gemini, numa anotação sem instituição citada ("no banco"), o modelo
preencheu `emissor` com a palavra genérica "banco". O parser não detecta isso, porque valida
a forma e não o conteúdo. Nos casos simples testados depois (Gemini e Ollama) o resultado
saiu correto, mas o gabarito de 10 casos não foi executado contra o modelo de 9B do Ollama,
então não há medição de sua qualidade em relatos difíceis (gíria, vários eventos).

## Uso de IA no desenvolvimento

| Ferramenta | Tarefa delegada | Aproveitado | Correções feitas por mim | Verificação |
|---|---|---|---|---|
| Claude (Anthropic) | Escopo, schema de saída e gabarito | Delimitação do projeto e revisão do schema | Revisão do escopo e schema, averiguação do gabarito usando conhecimento tácito e registros baseados em relatos reais, porém fictícios | Leitura e testes do gabarito |
| Claude (Anthropic) | Esqueleto de `config.py`, `llm_client.py` e `cli.py` | Estrutura inicial | Organização das funções e suas delimitações, tratamento de erros e exceções, criação do fluxo do sistema | `pytest` e execuções reais |
| Claude (Anthropic) | Migração para o Ollama, espera de prontidão e Dockerfile | Estrutura do cliente e do container | Nome de variável diferente entre código e teste e bloco de erro duplicado que fazia o laço repetir] | Testes simulados e logs reais da plataforma |
| Claude (Anthropic) | Diagnóstico do certificado HTTPS | Roteiro de diagnóstico | A hipótese de usar o certificado do servidor como CA não se confirmou (nome `ingress.local`) | Fingerprint conferido com `openssl` e logs |
| Claude (Anthropic) | Testes, registro de execução e provedor Gemini | Esqueleto dos testes e do cliente | Organização em diretórios, delimitação do escopo em unitários e integração | `pytest` (70 testes) e rodada real |
| Claude (Anthropic) | README, evidências, relatório e roteiro do vídeo | Rascunhos | Reescrevi todos os arquivos com edições próprias e de conhecimento tácito | Revisão contra as execuções reais |

## Reflexão final

- **Principal aprendizado:** documentar (README, decisões, evidências e relatório) foi tão
  importante quanto programar. Percebi que escrever código ficou fácil com a ajuda da IA, mas
  as decisões técnicas, a arquitetura de um sistema robusto e a escolha de usar IA ou não
  ainda exigem raciocínio humano. Isso apareceu quando os testes e os logs reais mostraram
  erros no código gerado e uma hipótese que não se confirmou (a do certificado).
- **Competência mais desenvolvida:** C04, verificar o funcionamento do sistema em ambientes
  diferentes (minha máquina, com o Gemini, e o container da plataforma da capacitação, com o
  Ollama) e torná-lo mais robusto: compatível com mais de um provedor e modelo, com mensagens
  de erro claras e sem expor informação sensível.
- **O que ainda preciso melhorar:** o ritmo e o planejamento da entrega. Troquei de provedor 
  mais de uma vez e deixei a documentação para o fim, o que gerou retrabalho. Quero dividir o
  trabalho em etapas menores, com prazos, e documentar enquanto desenvolvo.