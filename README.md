# PlannerIA

![.NET 9](https://img.shields.io/badge/.NET-9-512bd4?logo=dotnet&logoColor=white)
![WPF](https://img.shields.io/badge/WPF-Windows-0078d4)
![SQLite](https://img.shields.io/badge/SQLite-003b57?logo=sqlite&logoColor=white)
![Status](https://img.shields.io/badge/status-MVP_pronto-2e7d32)
[![Licença MIT](https://img.shields.io/badge/licença-MIT-blue)](LICENSE)

> Uma agenda open-source para Windows que funciona offline e transforma um pedido em texto livre em um plano de tarefas.

![Visão da semana, com o objetivo, os dias e as tarefas divididas em subtarefas](docs/images/semana.png)

## Sumário

- [Sobre o projeto](#sobre-o-projeto)
- [Como a IA funciona](#como-a-ia-funciona)
- [Capturas de tela](#capturas-de-tela)
- [Como executar](#como-executar)
- [Como foi o projeto](#como-foi-o-projeto)
- [Tecnologias](#tecnologias)
- [Arquitetura](#arquitetura)
- [Testes](#testes)
- [Próximos passos](#próximos-passos)
- [Licença](#licença)
- [Autor](#autor)

## Sobre o projeto

Eu queria criar tarefas de um jeito simples, com uma interface moderna e IA incluída. Até existem opções no mercado, mas as que encontrei eram limitadas, caras ou as duas coisas. Então criei a minha, que também substituiu a planilha em que eu organizava meus objetivos da semana.

- Visões de **Hoje**, **Semana**, **Mês** e **Visão geral**
- Tarefas com subtarefas, notas, dia e progresso automático
- **Geração de planos com IA**, pelo Claude CLI ou pela API do Claude
- Importação de planilha `.xlsx`
- Temas claro e escuro, e atalhos de teclado
- Dados salvos só no seu computador

A IA é opcional. Sem internet ou sem um provedor configurado, todo o resto continua funcionando.

## Como a IA funciona

1. Você escreve o que precisa, como "Preciso fazer uma lista de compras para fazer um bolo para amanhã".
2. O Claude recebe o pedido, a data de hoje e as semanas já cadastradas, para não duplicar tarefas.
3. O app valida a resposta e mostra uma prévia. Você pode editar, desmarcar itens, gerar de novo ou descartar.
4. **Nada é salvo sem a sua confirmação.**

Há duas formas de conectar:

| Opção | Cobrança | O que precisa |
| --- | --- | --- |
| **Claude CLI** | Usa o limite da sua assinatura do Claude | Claude Code instalado e com login |
| **Claude API** | Por uso, na conta da API | Chave em `ANTHROPIC_API_KEY`, que pode ser salva nas Configurações |

No modo automático, que é o padrão, o app usa o CLI se estiver pronto e, se não, a API.

## Capturas de tela

| Pedido para a IA | Prévia do plano |
| --- | --- |
| ![Janela Gerar plano com IA, com um pedido de lista de compras para um bolo](docs/images/ia-pedido.png) | ![Prévia com as tarefas sugeridas, que podem ser desmarcadas antes de aplicar](docs/images/ia-previa.png) |

![Tela Hoje sem tarefas, com os botões Gerar com IA e Nova tarefa](docs/images/hoje.png)

## Como executar

**Pré-requisitos:** Windows 10 ou 11 e [.NET 9 SDK](https://dotnet.microsoft.com/download/dotnet/9.0).

```bash
git clone https://github.com/CarlosEM007/PlannerIA.git
cd PlannerIA
dotnet run --project PlannerIA
```

O banco é criado sozinho na primeira execução, em `%LOCALAPPDATA%\PlannerIA\planner.db`.

Para conhecer a tela de IA sem conta, internet ou custo, defina a variável de ambiente `PLANNERIA_IA_DEMO=1`. O app passa a usar um plano fixo de exemplo.

| Atalho | Ação |
| --- | --- |
| `Ctrl+1` a `Ctrl+5` | Hoje, Semana, Mês, Visão geral e Configurações |
| `Ctrl+N` | Nova tarefa |
| `Ctrl+Shift+N` | Nova semana |
| `Ctrl+G` | Gerar plano com IA |
| `Ctrl+T` | Alternar tema |

## Como foi o projeto

Este projeto foi **desenvolvido com IA**: eu defini o produto, as regras e as decisões, e a IA escreveu o código.

**Principais decisões**

- **Prévia obrigatória:** a IA pode errar uma data ou inventar uma tarefa, então a decisão final é sempre de quem usa.
- **Dados locais:** tudo fica em um banco SQLite. Ao gerar um plano, só o pedido e um resumo das semanas são enviados ao Claude.
- **Claude CLI além da API:** quem já assina o Claude não precisa pagar a API à parte.
- **Arquitetura proporcional:** três projetos bastam para separar interface, regras e infraestrutura em um app desse tamanho.

## Tecnologias

- **C#** e **.NET 9**
- **WPF**, com MVVM (CommunityToolkit.Mvvm)
- **Entity Framework Core** e **SQLite**
- **Claude CLI** e **SDK da Anthropic para C#**
- **ClosedXML**, para importar planilhas
- **xUnit**

## Arquitetura

```text
PlannerIA.sln
├── PlannerIA                 # Telas WPF, ViewModels, temas e controles
├── PlannerIA.Core            # Entidades, regras, serviços e interfaces
├── PlannerIA.Infrastructure  # SQLite, importação de planilha e Claude
└── PlannerIA.Tests           # Testes
```

O `Core` não depende da interface, do banco nem da IA. Alguns pontos do código:

- **`IClienteIa` e `ClienteIaRoteador`:** CLI e API seguem a mesma interface, e o roteador escolhe qual usar.
- **`GeradorDePlano` e `LeitorPlanoIa`:** montam o pedido e validam a resposta, como datas fora da semana e títulos vazios.
- **`ClienteClaudeCli`:** executa o Claude sem acesso a ferramentas, então ele não lê nem altera arquivos.

O modelo de domínio, o formato da planilha, as configurações e os detalhes da integração estão na [documentação técnica](docs/documentacao-tecnica.md).

## Testes

```bash
dotnet test
```

São 54 testes de regras de domínio, serviços, importação, banco e IA. Por padrão, nenhum deles chama o Claude de verdade.

## Próximos passos

- Pedir à IA para reorganizar a semana com o que ficou pendente
- Rotina fixa por dia da semana
- Exportar a semana em Markdown
- Lembretes com notificação do Windows

## Licença

Projeto open-source sob a [licença MIT](LICENSE): você pode usar, modificar e distribuir, desde que mantenha o aviso de copyright e a licença.

## Autor

**Carlos Eduardo Menegassi**

[GitHub](https://github.com/CarlosEM007) · [LinkedIn](https://www.linkedin.com/in/carlosemenegassi/)
