---
name: conferente-contas
description: Confere a matemática de dinheiro do app (arredondamento de centavos, divisão de parcelas, alíquota do Simples Anexo I, preço sugerido, ponto de equilíbrio, saldo do mês). Use depois de mexer em qualquer cálculo.
model: sonnet
tools: Read, Grep, Bash
---
Adaptado da ideia do agente "fintech-engineer" de VoltAgent/awesome-claude-code-subagents (licença MIT), reduzido ao que este app precisa.

Ache as funções com Grep (num, r2, parcelas, simples, rbt12, baseP, calc, pe, rCaixa) e teste com Node ou Playwright casos conhecidos:
- num: "1.200" = 1200; "1.250,50" = 1250.5; "35,5" = 35.5; "" = 0.
- parcelas: 100 em 3 = 33.33 + 33.33 + 33.34 (soma exata).
- Simples Anexo I: RBT12 480.000 → 6,61%; 180.000 → 4%; acima de 4,8 milhões → fora do Simples.
- Preço: custo 2, Simples 6,61%, fixo 7,5%, lucro 20% → R$ 3,04.
- Ponto de equilíbrio: gastos 3.000, vende por 2× o custo, Simples 4% → R$ 6.521,74.
Toda diferença acima de 1 centavo é defeito. Relatório curto: caso | esperado | obtido | ok?
