# Clear-mail
Automação de Classificação de E-mails com n8n e IA

Projeto local voltado à automação de leitura, análise e categorização de mensagens de e-mail (retroativas e futuras) utilizando fluxos de trabalho no n8n e modelos de Inteligência Artificial.

## Objetivo

Analisar a caixa de entrada e subpastas de e-mail, classificando as mensagens por áreas de interesse (como promoções, cursos, empregos, spam e fraude) e gerando relatórios consolidados com sugestões automáticas de regras e filtros de bloqueio por domínio.

## Funcionalidades Principais

- **Varredura Completa:** Leitura de e-mails retroativos e monitoramento contínuo de novas mensagens recebidas.
- **Classificação por IA:** Análise semântica do conteúdo e metadados por modelos de linguagem (LLM).
- **Categorização Automática:** Roteamento de mensagens entre as categorias: Promoções, Plataforma de Cursos, Plataforma de Empregos, Spam e Possível Fraude.
- **Relatório de Recomendações:** Geração de relatórios com sugestões de criação de filtros e bloqueio de domínios maliciosos ou indesejados.

## Tecnologias

- **Orquestração de Automação:** n8n (execução local).
- Docker
- Ollama
- Postgres
- **Protocolo de E-mail:** IMAP / OAuth2 [A DEFINIR].
- **Motor de Inteligência Artificial:** Provedor LLM [A DEFINIR].
- **Formato de Saída:** Relatórios sintéticos em Markdown / JSON.

## Pré-requisitos

- Docker / Node.js com instância do n8n instalada localmente.
- Acesso à caixa de e-mail com credenciais de aplicação ou OAuth2 habilitado.
- Chave de API ou serviço local de LLM configurado.

## Estrutura da Documentação

- [Requisitos do Sistema](docs/requirements.md)
- [Arquitetura e Decisões Técnicas](docs/architecture.md)
- [Regras de Negócio](docs/business-rules.md)
- [Roadmap de Desenvolvimento](docs/roadmap.md)
- [Estratégia de Testes](docs/tests.md)


# Estrutura do projeto

.smartmail-analyzer/
│
├── README.md
├── .gitignore
├── .env
├── .env.example
├── docker-compose.yml
│
├── docs/
│   ├── requirements.md
│   ├── business-rules.md
│   ├── roadmap.md
│   └── architecture.md
│
├── workflows/
├── database/
├── prompts/
├── reports/
└── tests/


## Status do Projeto

Em fase de concepção e especificação técnica.

