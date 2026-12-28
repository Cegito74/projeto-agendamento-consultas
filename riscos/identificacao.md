# Etapa 1 — Identificação dos riscos

Os riscos a seguir foram levantados a partir do cenário do curso. Diferenciam as condições já relatadas dos eventos futuros incertos que podem decorrer delas.

| ID | Risco | Descrição e contexto de ocorrência |
|---|---|---|
| R01 | Falha na integração com o prontuário | Mudanças no sistema externo e instabilidade da API podem impedir a troca de informações necessária à entrega. |
| R02 | Retrabalho na integração | Documentação incompleta ou desatualizada pode gerar interpretações incorretas dos contratos da API e exigir revisões do código. |
| R03 | Expansão não controlada do escopo | Novas validações e regras de agendamento podem ser incorporadas sem análise de impacto ou negociação de prioridades. |
| R04 | Atraso nas entregas | A sobrecarga dos quatro desenvolvedores e a dependência da integração crítica podem comprometer os prazos inicialmente estimados. |
| R05 | Defeitos não detectados | A disponibilidade de apenas um tester, combinada às alterações de requisitos e ao possível retrabalho, pode dificultar testes e gerar regressões. |

Os riscos R01 e R02 são relacionados, mas não equivalentes: o primeiro diz respeito ao funcionamento da integração; o segundo, ao esforço adicional de desenvolvimento. Os riscos R03, R04 e R05 podem agravar-se mutuamente. A identificação não é exaustiva e deve ser revisada com a equipe e as partes interessadas.
