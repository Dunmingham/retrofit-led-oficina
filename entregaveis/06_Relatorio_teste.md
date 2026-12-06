# 06 – Relatório de teste da solução

*Tarefa T6 · Responsável: Lucas Dunmingham · Revisor: João Vytor Santos Brito*

## Objetivo
Verificar se a solução proposta (retrofit para LED 24 W) atende aos requisitos técnicos e econômicos definidos na P1.

## Método
Teste por cálculo, já que o caso é simulado e o roteiro não exige instalação real. A aba `Verificacao` da planilha avalia cada critério automaticamente com fórmulas, a partir das premissas. Se qualquer premissa mudar, o teste é refeito sozinho.

## Resultados
| # | Critério de aceite | Obtido | Limite | Resultado |
|---|---|---|---|---|
| 1 | Iluminância com o LED especificado ≥ requerida | 518 lux | ≥ 500 lux | APROVADO |
| 2 | LED 18 W do escopo inicial reprovado (justifica P4) | 384 lux | < 500 lux | APROVADO |
| 3 | Iluminância com LED não inferior à atual | 518 lux | ≥ 518 lux | APROVADO |
| 4 | Redução da potência instalada | 45,5% | ≥ 30% | APROVADO |
| 5 | VPL no cenário base | R$ 12.715,50 | > 0 | APROVADO |
| 6 | VPL no cenário pessimista | R$ 4.668,36 | > 0 | APROVADO |
| 7 | TIR maior que a TMA | 106,9% | > 12% | APROVADO |
| 8 | Payback simples menor que o horizonte | 0,91 ano | < 5 anos | APROVADO |
| 9 | Consistência: VPL do fluxo = VPL dos cenários | R$ 0,00 | < R$ 1,00 | APROVADO |

**Resultado geral: SOLUÇÃO APROVADA**

## Teste de robustez
Alterar a potência do LED para 18 W e o fluxo para 2.000 lm na aba `Premissas`. Os critérios 1 e 3 passam a REPROVADO e o resultado geral muda para "SOLUÇÃO COM PENDÊNCIAS". Isso confirma que a verificação reage às premissas. Depois, voltar aos valores originais.

## Evidência
- Planilha: `04_Estudo_viabilidade_retrofit_LED.xlsx`, aba `Verificacao`
- [Revisão do João na Issue T6](https://github.com/Dunmingham/retrofit-led-oficina/issues/12#issuecomment-7449577340) e [histórico da tarefa](../historico/historico_T6.jpg).

## Limitações
- Fatores de utilização e manutenção estimados, não calculados por software (DIALux)
- Preços e tarifa estimados (ver 03_Orcamento.md)
- Recomenda-se medir com luxímetro (ou aplicativo de celular) em 9 pontos depois de uma implantação real
