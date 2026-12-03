# Relatório de testes — 03/12/2026

Evidências: saídas do PowerShell e capturas do Trello fornecidas pelo responsável durante o desenvolvimento. Dados pessoais e IDs dos cartões não são reproduzidos. Este relatório é uma consolidação, não uma nova execução.

| Teste | Resultado observado | Status |
|---|---|---|
| Contexto temporal | 03/12/2026, quinta-feira, fuso America/Sao_Paulo | PASS_RELATADO_LOCAL |
| Conexão | Quadro Agentes da DIO e três listas identificadas | PASS_RELATADO_LOCAL |
| Criação | TESTE DIO M08-01, descrição registrada e vencimento em 03/12 | PASS_RELATADO_LOCAL + VISUAL |
| Listagem | 5 cartões retornados | PASS_RELATADO_LOCAL |
| Movimentação | A fazer → Em andamento; mesma operação repetida sem nova mudança | PASS_RELATADO_LOCAL + VISUAL |
| Conclusão | Em andamento → Concluído; mesma operação repetida sem nova mudança | PASS_RELATADO_LOCAL + VISUAL |
| Filtros | A fazer: 3; Em andamento: 1; Concluído: 1; todas: 5 | PASS_RELATADO_LOCAL |
| Status inválido | Rejeitado com mensagem apropriada | PASS_RELATADO_LOCAL |
| Tarefa inexistente | Tarefa não encontrada | PASS_RELATADO_LOCAL |
| Data inválida | 2026-02-30 rejeitada | PASS_RELATADO_LOCAL |
| Nome vazio | Solicitação do nome da tarefa | PASS_RELATADO_LOCAL |
| Status sem acento | `concluido` retornou True e 1 cartão | PASS_RELATADO_LOCAL |
| Conversa com Gemini | ADK Web retorna HTTP 503 UNAVAILABLE; nova captura em 03/12/2026 | BLOCKED_503 |

**Consolidado:** 12/13 verificações com evidências de aprovação (92,31%); 7/7 capacidades principais independentes do Gemini. Não equivale à homologação integral. Testes repetidos não foram contabilizados novamente.

A data consultada do cartão de teste foi `2026-12-03T23:59:00-03:00`. A falha inicial de movimentação decorrente do nome da lista foi corrigida e retestada com sucesso. A captura anexa foi recortada e os nomes das tarefas pessoais foram ocultados; não se trata de uma captura de conversa funcional no ADK.

## Conferência final do código e dependências

Em 03/12/2026, o responsável apresentou a compilação e importação locais, modelo `gemini-3.8-flash`, cinco dependências com versões fixadas e `pip check` sem dependências quebradas. O arquivo recebido tem SHA256 `e57599ab2940c91ce857f6db9b91d3e8caa692b1f91c71bdfbd835338ee70fcf`, idêntico ao hash do Windows. A comparação com o candidato anterior confirmou equivalência byte a byte após normalizar apenas CRLF para LF. O código original foi preservado sem alterações. Esta conferência estática não representa novo teste funcional; o consolidado permanece 12/13. A instalação em ambiente limpo e a conversa funcional ADK/Gemini ainda não foram comprovadas.

## Encerramento da rodada de homologação — ressalva externa

- Listagem de modelos Gemini com a chave atual: PASS (consulta de metadados, não geração).
- Geração direta com `gemini-2.5-flash`: HTTP 404, modelo indisponível para novos usuários conforme mensagem da API.
- ADK Web: nova captura em 03/12/2026, 18h11 (horário local), HTTP 503 UNAVAILABLE, com indicação de alta demanda do modelo. A captura não comprova qual modelo foi efetivamente chamado na última tentativa.
- A declaração anterior de resolução não é suficiente diante da evidência mais recente de falha. Não há teste conversacional aprovado.
- Evidência: [captura recortada do erro](adk-gemini-503.png), sem endereço da sessão, perfil ou abas do navegador.
- Decisão do responsável: interromper tentativas adicionais e prosseguir com a entrega acadêmica, documentando a limitação externa observada. Não houve novo teste funcional aprovado nem alteração no código.
- Resultado consolidado: 12/13 verificações aprovadas (92,31%); F03 permanece BLOCKED_503. Aceite acadêmico a critério da DIO.
