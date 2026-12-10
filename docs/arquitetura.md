# Arquitetura do Waca

O Waca separa regras financeiras, casos de uso, infraestrutura e transporte HTTP. A interface em React e TypeScript consome a API em C#/.NET na mesma origem e usa sessões autenticadas.

| Parte | Responsabilidade |
|---|---|
| Interface | Navegação, formulários, carregamento, feedback de erro e apresentação dos totais retornados pela API. Usa React, TypeScript e Vite. |
| API | Contratos HTTP, composição dos componentes e verificação de sessão e do contexto de acesso. Usa ASP.NET Core em .NET 10. |
| Aplicação | Orquestra os casos de uso, aplica regras de acesso ao recurso e chama contratos de persistência. |
| Domínio | Valida valores monetários e regras de participação, cota, pagamento e divisão de despesas. |
| Infraestrutura | Implementa persistência e identidade. EF Core e PostgreSQL guardam os registros de negócio e de sessão. |

A API compõe Aplicação e Infraestrutura. Aplicação referencia Domínio e define os contratos de persistência. Infraestrutura referencia Aplicação e Domínio para implementar os contratos. Em execução, a Aplicação usa os repositórios registrados pela API.

## Decisões com exemplos

- **Valores monetários e divisão.** A representação em centavos permite validar cotas e distribuir uma despesa preservando o total. O saldo de Rateio considera quanto a pessoa adiantou e quanto lhe cabe na divisão.
- **Histórico de movimentos.** Alterações e reversões são tratadas como operações do produto. Em Acertos, desfazer a quitação reabre o valor afetado pela quitação revertida e preserva o histórico. A mesma ideia permite distinguir um registro vigente de um pagamento cancelado.
- **Contexto de acesso.** O beta usa contas provisionadas, senha e sessão persistida. A API diferencia o titular de um compromisso pessoal, o membro de um grupo e quem pode administrá-lo. Os testes exercitam cenários de acesso conforme o recurso.
- **Idempotência e transações.** Fluxos financeiros com chave de idempotência tratam tentativas repetidas. Operações que mudam múltiplos registros são persistidas de forma transacional quando a regra exige.

[Decisões de produto](evolucao-e-creditos.md) · [Evidências e escopo verificado](evidencias-tecnicas.md) · [Case técnico em PDF](Waca_Case_Tecnico_Publico.pdf)
