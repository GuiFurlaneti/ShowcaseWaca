# Evidências técnicas

Verificações de 09 e 10/12/2026. Cada resultado se refere ao código e ao ambiente daquela execução. A CI auditada executa a solução .NET. O build web e os testes selecionados de navegador foram feitos localmente.

| Verificação | Evidência registrada |
|---|---|
| CI histórica | 611 testes de backend aprovados no recorte público de código testado em 30/11/2026, conforme a auditoria de 08/12/2026. [Execução pública da suíte .NET](https://github.com/GuiFurlaneti/Waca/actions/runs/46488859837) |
| CI do beta auditado | 1.016 testes aprovados em 09/12/2026 para o snapshot auditado. São 223 de domínio, 198 de aplicação, 386 de infraestrutura e 209 de API. |
| Build local do snapshot | Backend .NET 10 e frontend React/TypeScript compilados. O build local do backend registrou alertas de dependência do NuGet. |
| Suíte local de backend | 617 aprovados. A execução terminou com 399 testes de integração bloqueados pela ausência de Docker/Testcontainers no ambiente local. A execução correspondente da CI cobre essa suíte. |
| Execução isolada | PostgreSQL descartável e navegador local com dados fictícios. Foram verificados acesso ao beta, papéis administrativos, cotas e contribuições, divisão de despesas, pagamento parcial de Acertos, entrada, quitação e reversão. |
| Interface web | Início e páginas dos três modos renderizados em 390 e 1280 px, sem rolagem horizontal geral nos cenários verificados. |

Os números são resultados de execuções específicas. Servem para documentar o recorte de evidência, sem inferir cobertura percentual, qualidade de produção ou certificação da interface.

O case descreve as funcionalidades verificadas no snapshot auditado. A galeria e o vídeo ilustram jornadas selecionadas com dados fictícios. [Demonstração no portfólio](https://guifurlaneti.github.io/portfolio/#waca-titulo)
