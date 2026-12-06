## Fluxo de trabalho
```
T1 Levantamento ──► T2 Luminotécnico ──► T3 Orçamento ──► T4 Viabilidade ──► T6 Teste ──► T7 Revisão/README
                                    └──────────────► T5 Plano de execução ──┘
```
- **Caminho crítico:** T1 → T2 → T3 → T4 → T6 → T7
- T5 corre em paralelo a T3/T4 e só depende da especificação (T2)
- Quadro: Todo → In progress (ao iniciar) → Done (após a revisão do colega)

## Registro de riscos
| # | Risco | Prob. | Impacto | Resposta | Responsável |
|---|---|---|---|---|---|
| R1 | O LED especificado não atingir 500 lux | Média | Alto | Verificar pelo método dos lúmens antes de orçar (T2) | Lucas Dunmingham |
| R2 | Preços acima do estimado | Média | Médio | Contingência de 10% e cenário pessimista com +20% no investimento | João Vytor |
| R3 | Horas de uso menores que as previstas | Média | Médio | Cenário pessimista com 8 h/dia e cálculo do ponto de equilíbrio | Lucas Dunmingham |
| R4 | Tubo LED incompatível com o bypass do reator | Baixa | Médio | Especificar tubo para alimentação direta 127/220 V (bivolt) | Lucas Dunmingham |
| R5 | Choque elétrico na execução | Baixa | Alto | Eletricista habilitado, desenergização e bloqueio (NR-10), APR | João Vytor |
| R6 | Descarte irregular de lâmpadas com mercúrio | Baixa | Médio | Logística reversa (PNRS – Lei 12.305/2010), com comprovante | João Vytor |
| R7 | Integrante indisponível perto do prazo | Média | Médio | Revisão cruzada e tarefas registradas nas Issues | Ambos |

## Gatilhos de mudança
Qualquer alteração de escopo, prazo, custo ou responsável deve ser registrada na P4 antes de mudar os campos das Issues.
