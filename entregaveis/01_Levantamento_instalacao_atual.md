# 01 – Levantamento da instalação atual

*Tarefa T1 · Responsável: João Vytor Santos Brito · Caso simulado*

## Ambiente
| Item | Valor |
|---|---|
| Uso | Oficina de manutenção (trabalho de bancada) |
| Dimensões | 20,0 m × 10,0 m = 200 m² |
| Pé-direito | 3,5 m |
| Plano de trabalho | 0,8 m |
| Altura útil (h) | 2,7 m |
| Índice do local K = C·L / [h·(C+L)] | 200 / (2,7 × 30) = **2,47** |

## Inventário de iluminação
| Item | Qtd. | Potência unit. | Total |
|---|---|---|---|
| Luminária de sobrepor 2×T8 | 40 | — | — |
| Lâmpada fluorescente T8 40 W (2.700 lm) | 80 | 40 W | 3.200 W |
| Reator eletromagnético 2×40 W (perdas) | 40 | 8 W | 320 W |
| **Potência instalada** | | | **3,52 kW** |

## Regime de uso
12 h/dia × 22 dias/mês × 12 meses = **3.168 h/ano**

## Consumo e custo atuais
- Energia: 3,52 kW × 3.168 h = **11.151 kWh/ano**
- Custo (R$ 0,85/kWh): **≈ R$ 9.479/ano**

## Manutenção atual (estimada)
| Item | Cálculo | R$/ano |
|---|---|---|
| Troca de lâmpadas | 80 × 3.168/10.000 = 25,3 trocas × (R$ 12 + R$ 10) | 557,57 |
| Falhas de reator | 4 × R$ 65 | 260,00 |
| **Total** | | **817,57** |

## Observações
- Por ser um caso simulado, os valores representam uma oficina típica. Se o grupo quiser usar um ambiente real (laboratório da faculdade, por exemplo), basta trocar as entradas da aba `Premissas`.
- Foram observadas cintilação e escurecimento nas pontas de algumas lâmpadas, sinais de fim de vida útil.
