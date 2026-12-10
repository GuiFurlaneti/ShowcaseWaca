# Evidências técnicas

Revisão de 10/12/2026. Os resultados do backend, do build web e da execução de navegador têm escopos distintos.

| Verificação | Evidência registrada |
|---|---|
| Backend original | 611 testes aprovados em uma execução anterior de CI, registrada na auditoria histórica. [Execução pública do Waca original](https://github.com/GuiFurlaneti/Waca/actions/runs/46488859837) |
| Backend do beta revisado | 1.016 testes aprovados no GitHub Actions em 09/12/2026 para o snapshot revisado. São 223 de domínio, 198 de aplicação, 386 de infraestrutura e 209 de API. |
| Build local do snapshot | Backend .NET 10 e frontend React/TypeScript compilados. O build local do backend registrou alertas de dependência do NuGet. |
| Suíte local de backend | 617 aprovados. A execução terminou com 399 testes de integração bloqueados pela ausência de Docker/Testcontainers no ambiente local. A execução correspondente da CI cobre essa suíte. |
| Execução isolada | PostgreSQL descartável e navegador local com dados fictícios. Foram verificados acesso ao beta, papéis administrativos, cotas e contribuições, divisão de despesas, pagamento parcial de Acertos, entrada, quitação e reversão. |
| Interface web | Início e páginas dos três modos renderizados em 390 e 1280 px, sem rolagem horizontal geral nos cenários verificados. A CI auditada executa a solução .NET. |

Os números são resultados de execuções específicas. Servem para documentar o recorte de evidência, sem inferir cobertura percentual, qualidade de produção ou certificação da interface.

As capturas e o vídeo do portfólio são materiais demonstrativos de uma versão anterior. As funcionalidades mais recentes descritas no case se apoiam no código auditado e nas verificações acima. [Demonstração no portfólio](https://guifurlaneti.github.io/portfolio/#waca-titulo)
