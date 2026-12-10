# Waca | Gestão de fundos coletivos

Aplicação web para organizar arrecadações, dividir despesas e acompanhar valores a pagar e a receber. **Guilherme Furlaneti** idealizou o Waca e desenvolveu o backend original em C#/.NET. **Leandro Sampaio** deu continuidade ao produto num beta fechado com frontend React/TypeScript, uma API ampliada e novos fluxos financeiros.

[Ler o case técnico em PDF](docs/Waca_Case_Tecnico_Publico.pdf) · [Assistir à demonstração no portfólio](https://guifurlaneti.github.io/portfolio/#waca-titulo)

![Waca apresentado em notebook e celular, com a visão de grupos e o resumo de uma vaquinha](screenshots/waca-capa.webp)

*Capa do portfólio. A demonstração usa dados fictícios e representa uma versão anterior do beta.*

## O problema

Em uma viagem ou compra coletiva, conversas e planilhas podem guardar versões diferentes de quem participou, quanto ficou combinado e o que já foi pago. O Waca reúne esses registros para que cada grupo consiga consultar cotas, despesas e saldos no mesmo lugar.

## O que o beta oferece

| Modo | Fluxo |
|---|---|
| **Vaquinha** | Definir meta e cota, convidar participantes e acompanhar contribuições e histórico da arrecadação. |
| **Rateio** | Lançar uma despesa, selecionar quem participa da divisão e consultar quanto cada pessoa tem a pagar ou receber. |
| **Acertos** | Registrar compromissos a pagar ou receber, com parcelas, entrada, pagamentos parciais e reversão da quitação. |

O Waca registra pagamentos e compromissos. A movimentação do dinheiro acontece fora da aplicação.

## Galeria e demonstração

![Visão inicial do Waca com atalhos para os três modos, grupos e próximos vencimentos](screenshots/inicio.webp)

| Tela | O que observar |
|---|---|
| [Vaquinha](screenshots/vaquinha.webp) | Progresso da meta, cota e contribuições por participante. |
| [Rateio](screenshots/rateio.webp) | Total das despesas, parte individual e saldos do grupo. |
| [Acertos](screenshots/acertos.webp) | Compromissos em aberto e acompanhamento das parcelas. |
| [Experiência móvel](screenshots/mobile.webp) | Início e detalhe de uma Vaquinha em duas telas de celular. |

As telas vieram do material já exibido no portfólio. Alguns rótulos antigos, como “Rats” e “Waquinha”, permanecem nas imagens. A interface do beta auditado usa **Vaquinha**, **Rateio** e **Acertos**. O vídeo de 23 segundos, montado a partir das capturas, fica no modal de demonstração do Waca no portfólio.

## Arquitetura e tecnologias

O frontend usa **React 19, TypeScript e Vite**. A API usa **C#/.NET 10 e ASP.NET Core**. O backend mantém a separação entre domínio, aplicação, infraestrutura e API, com **Entity Framework Core e PostgreSQL** para persistência.

O domínio concentra regras como representação monetária e limites da participação. A aplicação coordena os casos de uso, a API aplica o contexto de acesso, e a infraestrutura registra as operações. O acesso ao beta usa contas provisionadas e sessões persistidas. [Arquitetura e decisões](docs/arquitetura.md)

## Evolução e contribuições

- **Guilherme Furlaneti** idealizou o produto e desenvolveu a arquitetura e o backend original em C#/.NET. Modelou valores monetários e participações, implementou os casos iniciais de criação e listagem de vaquinhas, a persistência em EF Core e PostgreSQL, a autenticação por código temporário, a persistência e revogação de sessões, testes e CI.
- **Leandro Sampaio** deu continuidade ao beta fechado com frontend React/TypeScript, ampliação da API e persistência dos fluxos de Vaquinha, Rateio e Acertos. Evoluiu o acesso, o acompanhamento de convites e a administração de contas com auditoria.

[Evolução e créditos por etapa](docs/evolucao-e-creditos.md) · [Repositório público da base original](https://github.com/GuiFurlaneti/Waca)

## Evidências e limites

A revisão de dezembro de 2026 conferiu o código do beta, compilou backend e frontend e avaliou os resultados da suíte de backend. As evidências registram o escopo da execução local, da CI e das capturas. [Evidências técnicas](docs/evidencias-tecnicas.md)

O showcase reúne documentação e mídia demonstrativa. O código do beta permanece em repositório privado. O escopo da revisão cobre os fluxos demonstrados e os testes registrados, com disponibilidade do serviço hospedado e uso comercial fora da validação. [Privacidade e limitações](docs/privacidade-e-limitacoes.md)

[Manifesto dos arquivos e da validação](docs/manifesto.json)

## Contato

[Portfólio de Guilherme Furlaneti](https://guifurlaneti.github.io/portfolio/) · [Perfil no GitHub](https://github.com/GuiFurlaneti)
