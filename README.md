# Agente organizador de tarefas — DIO

Projeto do desafio **Criando um Agente para Automatizar um Fluxo de Trabalho em Python**, do bootcamp CI&T — Do Prompt ao Agente. O agente utiliza Google ADK, Gemini e a API do Trello para organizar tarefas diárias por meio de uma conversa.

## Funcionalidades

| Ferramenta | O que faz |
|---|---|
| `get_temporal_context()` | Consulta data, horário, dia da semana e fuso de Brasília. |
| `adicionar_tarefa(nome, descricao, data)` | Cria um cartão na lista A fazer, com vencimento às 23h59 no horário de Brasília. |
| `listar_tarefas(status)` | Lista todas as tarefas ou filtra por status. |
| `mudar_status_tarefa(nome_ou_id, novo_status)` | Move um cartão para A fazer, Em andamento ou Concluído e verifica sua posição. |

O agente é instruído a iniciar a conversa informando a data e perguntando pelas tarefas do dia. A criação exige data no formato AAAA-MM-DD. Concluir significa mover o cartão à lista Concluído, sem alterar o indicador de vencimento. A remoção de cartões não está implementada.

## Configuração no Windows (PowerShell)

Ambiente utilizado nos testes: Python 3.15.2, Google ADK 2.15.1 e as demais versões registradas em `requirements.txt`. Use uma versão de Python compatível com as dependências. A instalação em ambiente limpo não foi verificada neste pacote.

Na raiz do repositório:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m pip check
```

1. Crie um quadro Trello com as listas `A fazer`, `Em andamento` e `Concluído`, sem nomes duplicados.
2. Registre um aplicativo no [portal Power-Ups](https://trello.com/power-ups/admin/) e obtenha API key, secret e token com as permissões de leitura e escrita necessárias. Consulte o [guia do desafio](https://github.com/digitalinnovationone/agent-carbon-footprint/blob/main/agents/agent04/readme.md).
3. Obtenha uma chave no [Google AI Studio](https://aistudio.google.com/), respeitando a cota e os modelos disponíveis no seu projeto.
4. Copie o modelo de configuração:

```powershell
Copy-Item .\agentetaskmanager\.env.exemplo .\agentetaskmanager\.env
```

Preencha localmente as variáveis do Google e Trello e ajuste `TRELLO_BOARD_NAME` para o nome exato do seu quadro. Nunca publique `.env`, chaves ou tokens. O modelo de configuração público não contém credenciais reais.

5. Confirme no `agentetaskmanager/agent.py` o modelo Gemini disponível e autorizado para sua conta. O código local auditado neste pacote utiliza `gemini-3.8-flash`. A importação do agente foi confirmada no Windows; a comunicação ponta a ponta com o modelo permanece pendente de evidência.

6. Inicie o servidor:

```powershell
adk web
```

Abra http://127.0.0.1:8000 e selecione `agentetaskmanager`. Exemplos de mensagens para validação: “Que dia é hoje?”, “Liste todas as tarefas”, “Crie uma tarefa de teste para hoje”, “Mova a tarefa de teste para Em andamento” e “Conclua a tarefa de teste”. As duas últimas operações alteram o quadro real; utilize somente cartões de teste.

## Melhorias em relação ao projeto-base

A melhoria principal é a centralização da conexão Trello em `conectar_trello()`, compartilhada pelas funções de criação, consulta e movimentação. O nome do quadro vem do `.env` e a conexão rejeita quadros inexistentes ou duplicados.

Também foram implementados: normalização de acentos e variações de status; tratamento de datas com `America/Sao_Paulo`; validação de nome e data; tratamento de erros nas operações Trello; busca por nome ou ID com proteção contra nomes duplicados; e alinhamento das instruções às ferramentas existentes.

## Testes e evidências

Em 03/12/2026, foram apresentados resultados de testes diretos pelo Python com o Trello real: 7/7 capacidades principais independentes do Gemini e 5/5 testes de exceções/normalização. Confira [resultados dos testes](evidencias/resultados-testes.md) e a [captura anonimizada do cartão concluído](evidencias/trello-concluido.png).

### Limitação externa observada — entrega com ressalva

Em 03/12/2026, o ADK Web carregou o agente e suas quatro ferramentas, mas a solicitação ao Gemini retornou HTTP `503 UNAVAILABLE`, com mensagem do provedor indicando alta demanda do modelo. A [captura do erro](evidencias/adk-gemini-503.png) documenta o bloqueio. A consulta de modelos com a chave atual funcionou; uma tentativa direta de geração com `gemini-2.5-flash` retornou `404 NOT_FOUND`, indicando indisponibilidade para novos usuários e recomendando `gemini-3.5-flash-lite`. A última captura confirma novo 503 no ADK, mas não identifica qual modelo atendeu a solicitação. O código publicado permanece configurado para `gemini-3.8-flash`, sem alterações na lógica.

O retorno do serviço bloqueou a comprovação conversacional nesta rodada; não é uma confirmação de indisponibilidade generalizada nem de aprovação ponta a ponta. Os 12 testes diretos aprovados permanecem válidos. O projeto é apresentado para avaliação acadêmica com essa ressalva explícita; a validação conversacional fica pendente até que um modelo autorizado responda com sucesso. Não há necessidade de recriar chaves nem ativar faturamento para esta entrega.

Exemplo de consulta direta, somente leitura:

```powershell
python -c "from agentetaskmanager.agent import listar_tarefas; r=listar_tarefas('Concluído'); print(r['sucesso'],r.get('quantidade'))"
```

## Referência

[Repositório-base da DIO — agents/agent04](https://github.com/digitalinnovationone/agent-carbon-footprint/tree/main/agents/agent04). Projeto acadêmico adaptado para um quadro próprio, com melhorias de validação, segurança e reutilização de código.
