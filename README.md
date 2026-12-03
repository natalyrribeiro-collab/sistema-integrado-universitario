
# Sistema Integrado Universitário

Trabalho acadêmico de Git Flow e Gerência de Configuração.

## Objetivo

Demonstrar a utilização do Git e GitHub no desenvolvimento e gerenciamento de um projeto de sistema universitário.

## Funcionalidades documentadas

- Matrícula online.
- Consulta de disciplinas disponíveis.
- Definição de regras de negócio.
- Organização das funcionalidades do sistema.

## Estrutura do repositório

- `README.md`: apresentação e documentação geral.
- `matricula-online.md`: documentação das regras de matrícula.
- `consulta-disciplinas.md`: documentação da consulta de disciplinas.
- `.github/workflows/`: arquivos de automação do GitHub Actions.

## Estratégia de branches

- `main`: versão principal e estável.
- `develop`: integração das funcionalidades.
- `feature/*`: desenvolvimento de novas funcionalidades.

As funcionalidades são desenvolvidas em branches próprias e integradas à `develop` por meio de Pull Requests.

## Integração contínua

O projeto utiliza GitHub Actions para executar validações automáticas dos arquivos principais em eventos de push e Pull Request.

## Colaboração e rastreabilidade

O projeto utiliza:

- Commits com mensagens descritivas.
- Issues para organizar atividades.
- Pull Requests para integrar alterações.
- Histórico de alterações para rastreabilidade.

## Tecnologias e ferramentas

- Git
- GitHub
- GitHub Actions
- Markdown

## Teste de fluxo de trabalho

Alteração realizada na branch feature/teste-workflow para testar o fluxo de branches, commits e Pull Requests do GitHub.

## Preparação da versão 2.3.0

Versão em fase de finalização.

Nesta etapa são realizados os ajustes finais,
a conferência da documentação e a preparação
para integração com a versão principal.

## Hotfix 2.3.1 — Correção urgente

Correção de um problema identificado após a publicação da versão 2.3.0.
