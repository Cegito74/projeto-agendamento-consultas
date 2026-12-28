# Etapa 2 — Análise qualitativa dos riscos

Probabilidade e impacto utilizam as categorias baixa, média e alta. A priorização é preliminar, baseada nas evidências narrativas do estudo de caso; não representa frequências medidas ou estimativas numéricas.

| ID | Probabilidade | Impacto | Consequências potenciais | Fatores condicionantes e justificativa |
|---|---|---|---|---|
| R01 | Alta | Alto | Bloqueio de funcionalidades críticas e atraso da entrega. | A instabilidade foi relatada e a integração é crítica. Suporte do fornecedor e testes em ambiente integrado podem reduzir a exposição. |
| R02 | Alta | Médio | Correções de código, maior esforço e revisão de testes. | A documentação incompleta já é uma condição presente; esclarecimentos do fornecedor podem reduzir o retrabalho. |
| R03 | Média | Alto | Mudanças de escopo, aumento de esforço e necessidade de replanejamento. | As solicitações já existem, mas sua incorporação sem controle é incerta. Priorização e aprovação formal reduzem o risco. |
| R04 | Alta | Alto | Descumprimento de prazos, pressão sobre a equipe e entregas incompletas. | Sobrecarga relatada, equipe limitada e dependência de integração. A capacidade real e o esforço restante exigem validação. |
| R05 | Média | Alto | Regressões, falhas funcionais e perda de qualidade. | Um tester e alterações de requisitos podem pressionar a cobertura de testes. Automação e apoio dos desenvolvedores podem reduzir o risco. |

## Matriz qualitativa

| Probabilidade / Impacto | Baixo | Médio | Alto |
|---|---|---|---|
| Alta | — | R02 | R01, R04 |
| Média | — | — | R03, R05 |
| Baixa | — | — | — |

R01 e R04 merecem atenção imediata por combinarem alta probabilidade e alto impacto. R02, R03 e R05 também demandam tratamento por suas interdependências e possíveis efeitos na entrega.

A equipe deve validar as classificações, especialmente a capacidade de trabalho, a estabilidade da API, o esforço das novas regras e a cobertura de testes. Nenhum prazo ou custo adicional foi estimado sem dados suficientes.
