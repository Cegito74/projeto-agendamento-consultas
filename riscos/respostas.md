# Etapa 3 — Estratégias de resposta

As respostas abaixo são propostas para discussão e aprovação. Os responsáveis indicados representam funções sugeridas, não designações confirmadas.

| ID | Estratégia | Justificativa | Ações propostas | Responsável sugerido |
|---|---|---|---|---|
| R01 | Mitigar | A integração é crítica e não pode ser simplesmente excluída. | Solicitar documentação atualizada e suporte; validar contratos da API em ambiente de testes; executar testes de integração e prever tratamento de indisponibilidade. | Liderança técnica, com apoio do gerente |
| R02 | Mitigar | Melhorar a compreensão da interface reduz retrabalho. | Registrar dúvidas técnicas, esclarecer exemplos de chamadas e respostas com o fornecedor e documentar comportamentos validados. | Equipe de desenvolvimento |
| R03 | Evitar | Evitar a incorporação de mudanças não aprovadas protege o escopo sem impedir mudanças legítimas. | Registrar solicitações, avaliar impactos, negociar prioridades e incorporar apenas alterações aprovadas. | Gerente de projetos e stakeholders |
| R04 | Mitigar | A redução da sobrecarga e o ajuste das prioridades diminuem a exposição a atrasos. | Revisar capacidade real, dependências e esforço restante; replanejar com a equipe e negociar prioridades ou prazos. | Gerente de projetos e equipe |
| R05 | Mitigar | A qualidade é essencial e a pressão sobre os testes pode ser reduzida. | Priorizar testes do fluxo de agendamento e integração; automatizar testes de regressão quando viável e distribuir responsabilidades de qualidade. | Tester e desenvolvedores |

## Resposta prioritária

A mitigação de R01 é particularmente importante porque a integração com o prontuário é uma dependência crítica. A validação dos contratos da API e a execução de testes de integração, com apoio do fornecedor, podem revelar incompatibilidades antes da entrega e orientar o replanejamento. Um mecanismo de tratamento de indisponibilidade pode reduzir impactos, mas não elimina a necessidade de integração funcional.

A transferência de parte do risco ao fornecedor dependeria de garantias contratuais e responsabilidades previamente acordadas, que não foram informadas no cenário. Aceitar a exposição à falha crítica sem tratamento não é recomendado nesta proposta. Qualquer aceitação residual deve considerar o apetite ao risco da organização.

## Monitoramento

Revisar o registro de riscos nas reuniões de acompanhamento, observando falhas de integração, alterações de escopo, capacidade disponível e resultados dos testes. Atualizar as classificações e respostas quando surgirem dados novos. A aprovação das ações cabe ao gerente de projetos e às partes competentes.
