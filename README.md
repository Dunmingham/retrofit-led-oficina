# Retrofit de iluminação para LED em oficina – estudo de viabilidade e plano de execução

**Disciplina:** Viabilidade Econômica e Gerenciamento de Projetos de Engenharia — Prof. Eng. Me. Rafael Bispo
**Tipo de solução:** melhoria de processo / manutenção simulada (caso simulado, sem instalação real — permitido pelo roteiro)

## Equipe

| Integrante | Usuário GitHub | Papel principal |
|---|---|---|
| João Vytor | @Joao-vytor2110 | Levantamento, orçamento, plano de execução, README |
| Lucas Dunmingham | @Dunmingham | Cálculo luminotécnico, viabilidade econômica, teste |

## Problema e solução

**Problema.** Uma oficina de 200 m² (20 m × 10 m) usa 40 luminárias com 2 lâmpadas fluorescentes T8 de 40 W e reator eletromagnético, 12 h/dia. O sistema consome 3,52 kW, tem trocas frequentes de lâmpadas e reatores e gera resíduo com mercúrio.

**Solução.** Substituir as 80 lâmpadas por tubos LED T8 de 24 W (2.700 lm), com remoção do reator (bypass), mantendo as luminárias. Inclui especificação técnica, orçamento, plano de execução com segurança (NR-10) e descarte por logística reversa, além do estudo de viabilidade econômica com cenários.

**Resultado (cenário base):** investimento de R$ 4.301,00; benefício de R$ 4.720,54/ano; **VPL de R$ 12.715,51** (TMA 12% a.a., 5 anos); TIR de 106,9% a.a.; payback simples de 0,91 ano. A potência instalada cai 45,5% e a iluminância é mantida em 518 lux (requisito: 500 lux). O projeto continua viável no cenário pessimista (VPL de R$ 4.668,36).

## Links de acompanhamento

- **Quadro Projects:** [Abrir o quadro no GitHub Projects](https://github.com/users/Dunmingham/projects/3)
- **Entregas:**


| Entrega | Conteúdo no repositório | Issue |
|---|---|---|
| [P1] Visão e valor | [P1_Visao_e_valor.md](issues/entregas/P1_Visao_e_valor.md) | [#1](https://github.com/Dunmingham/retrofit-led-oficina/issues/1) |
| [P2] Escopo e entrega mínima | [P2_Escopo_e_entrega_minima.md](issues/entregas/P2_Escopo_e_entrega_minima.md) | [#2](https://github.com/Dunmingham/retrofit-led-oficina/issues/2) |
| [P3] Fluxo e riscos | [P3_Fluxo_e_riscos.md](issues/entregas/P3_Fluxo_e_riscos.md) | [#3](https://github.com/Dunmingham/retrofit-led-oficina/issues/3) |
| [P4] Mudança controlada | [P4_Mudanca_controlada.md](issues/entregas/P4_Mudanca_controlada.md) | [#4](https://github.com/Dunmingham/retrofit-led-oficina/issues/4) |
| [P5] Viabilidade e cenários | [P5_Viabilidade_e_cenarios.md](issues/entregas/P5_Viabilidade_e_cenarios.md) | [#5](https://github.com/Dunmingham/retrofit-led-oficina/issues/5) |
| [P6] Evidência, teste e parecer | [P6_Evidencia_teste_e_parecer.md](issues/entregas/P6_Evidencia_teste_e_parecer.md) | [#6](https://github.com/Dunmingham/retrofit-led-oficina/issues/6) |

## Arquivos finais (pasta `entregaveis`)

| Arquivo | Conteúdo |
|---|---|
| [01_Levantamento_instalacao_atual.md](entregaveis/01_Levantamento_instalacao_atual.md) | Inventário, potência e horas de uso da instalação atual |
| [02_Especificacao_tecnica_LED.md](entregaveis/02_Especificacao_tecnica_LED.md) | Cálculo luminotécnico e especificação do tubo LED |
| [03_Orcamento.md](entregaveis/03_Orcamento.md) | Orçamento do investimento e estimativas de referência |
| [04_Estudo_viabilidade_retrofit_LED.xlsx](entregaveis/04_Estudo_viabilidade_retrofit_LED.xlsx) | Planilha com premissas, cálculos, fluxo de caixa, cenários e verificação |
| [05_Plano_execucao_e_descarte.md](entregaveis/05_Plano_execucao_e_descarte.md) | Cronograma de execução, segurança (NR-10) e logística reversa |
| [06_Relatorio_teste.md](entregaveis/06_Relatorio_teste.md) | **Teste da solução**: critérios, resultados e evidência |
| [07_Parecer_final.md](entregaveis/07_Parecer_final.md) | Parecer técnico-econômico e recomendação |

**Teste:** a verificação está na aba `Verificacao` da planilha e no [relatório de teste](entregaveis/06_Relatorio_teste.md). São 9 critérios, todos aprovados no cenário base.

## Tarefas do grupo

| # | Tarefa | Responsável | Evidência | Situação | Issue |
|---|---|---|---|---|---|
| T1 | [Levantamento da instalação atual](issues/tarefas/T1_Levantamento.md) | João Vytor | [01_Levantamento](entregaveis/01_Levantamento_instalacao_atual.md) | Evidência local disponível | [#7](https://github.com/Dunmingham/retrofit-led-oficina/issues/7) |
| T2 | [Cálculo luminotécnico e especificação do LED](issues/tarefas/T2_Luminotecnico.md) | Lucas Dunmingham | [02_Especificacao](entregaveis/02_Especificacao_tecnica_LED.md) | Evidência local disponível | [#8](https://github.com/Dunmingham/retrofit-led-oficina/issues/8) |
| T3 | [Orçamento e pesquisa de preços](issues/tarefas/T3_Orcamento.md) | João Vytor | [03_Orcamento](entregaveis/03_Orcamento.md) | Evidência local disponível | [#9](https://github.com/Dunmingham/retrofit-led-oficina/issues/9) |
| T4 | [Planilha de viabilidade e cenários](issues/tarefas/T4_Viabilidade.md) | Lucas Dunmingham | [04_Estudo_viabilidade](entregaveis/04_Estudo_viabilidade_retrofit_LED.xlsx) | Evidência local disponível | [#10](https://github.com/Dunmingham/retrofit-led-oficina/issues/10) |
| T5 | [Plano de execução, segurança e descarte](issues/tarefas/T5_Plano_execucao.md) | João Vytor | [05_Plano_execucao](entregaveis/05_Plano_execucao_e_descarte.md) | Evidência local disponível | [#11](https://github.com/Dunmingham/retrofit-led-oficina/issues/11) |
| T6 | [Teste/verificação da solução](issues/tarefas/T6_Teste.md) | Lucas Dunmingham | [06_Relatorio_teste](entregaveis/06_Relatorio_teste.md) + aba Verificacao | Evidência local disponível | [#12](https://github.com/Dunmingham/retrofit-led-oficina/issues/12) |
| T7 | [Revisão cruzada, histórico e README final](issues/tarefas/T7_Revisao_README.md) | João Vytor | [historico](historico/) + README | Revisão e histórico pendentes | [#13](https://github.com/Dunmingham/retrofit-led-oficina/issues/13) |

## Situação final

- **Estudo simulado:** textos de P1 a P6 e evidências técnicas disponíveis. A simulação atendeu aos 9 critérios de teste ([relatório](entregaveis/06_Relatorio_teste.md)).
- **Mudança aprovada:** SM-01, troca do tubo LED de 18 W por 24 W, porque a opção inicial dava 384 lux, abaixo do requisito de 500 lux ([P4](issues/entregas/P4_Mudanca_controlada.md)).
- **Cancelado:** SM-02, inclusão de sensores de presença no depósito. Ficou fora do escopo por falta de dados de ocupação e virou recomendação futura.
- **Pendente (fora do escopo acadêmico):** trocar os preços de referência por cotações formais e medir a iluminância com luxímetro, caso o retrofit seja implantado de fato.

## Histórico visual pendente (pasta `historico`)

- `quadro_final.png` — quadro Projects ao final
- `historico_T2.png` — Issue T2 da atribuição ao encerramento
- `historico_T6.png` — Issue T6 da atribuição ao encerramento

As capturas não substituem as Issues originais; acompanhe os registros nas Issues vinculadas acima.
