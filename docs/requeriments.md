# Especificação de Requisitos

## 1. Visão Geral

Este documento detalha os Requisitos Funcionais (RF), Requisitos Não Funcionais (RNF) e Restrições (RES) para a automação local de classificação de e-mails.

## 2. Requisitos Funcionais

### RF-001 — Leitura e Extração de E-mails
- **Descrição:** O sistema deve conectar-se à caixa de e-mail e extrair mensagens da caixa de entrada e de subpastas, abrangendo e-mails retroativos e novas mensagens recebidas.
- **Prioridade:** Alta
- **Critérios de Aceitação:**
  - Extrair remetente, domínio de origem, assunto, data/hora e corpo do e-mail.
  - Suportar a leitura em lote para mensagens históricas sem duplicação de processamento.

### RF-002 — Análise e Classificação por IA
- **Descrição:** O sistema deve enviar os dados da mensagem extraída para um serviço de IA para determinar a categoria correspondente.
- **Prioridade:** Alta
- **Categorias Elegíveis:** Promoções, Plataforma de Cursos, Plataforma de Empregos, Spam, Possível Fraude.
- **Critérios de Aceitação:**
  - Retornar a categoria identificada acompanhada de um nível de confiança ou justificativa sucinta.

### RF-003 — Geração de Relatório de Recomendações de Filtros
- **Descrição:** O sistema deve consolidar as análises efetuadas e gerar um relatório recomendando a criação de regras de filtro e bloqueio de domínios.
- **Prioridade:** Média
- **Critérios de Aceitação:**
  - Listar domínios recorrentes classificados como Spam ou Possível Fraude.
  - Formatar a saída de modo a facilitar a criação manual ou automatizada das regras na plataforma de e-mail.

### RF-004 — Armazenamento do Histórico de Classificação
- **Descrição:** O sistema deve registrar os e-mails já analisados para evitar reprocessamento.
- **Prioridade:** Média
- **Critérios de Aceitação:**
  - Armazenar o identificador único da mensagem (`Message-ID`) e o resultado da classificação.

## 3. Requisitos Não Funcionais

### RNF-001 — Privacidade e Execução Local
- **Categoria:** Segurança / Privacidade
- **Descrição:** O processamento e a orquestração dos dados de e-mail devem ocorrer em ambiente local.
- **Métrica:** 100% dos fluxos executados na instância local do n8n.

### RNF-002 — Desempenho e Processamento em Lote
- **Categoria:** Desempenho
- **Descrição:** A automação deve realizar a varredura retroativa em lotes ajustáveis para evitar estourar o limite de taxa (rate limit) dos provedores de e-mail e de IA.
- **Valor Esperado:** Tamanho de lote configurável [A DEFINIR].

## 4. Restrições

### RES-001 — Plataforma de Automação
- **Descrição:** O fluxo deve ser desenvolvido obrigatoriamente utilizando a ferramenta n8n.

### RES-002 — Escopo de Projeto
- **Descrição:** Projeto estritamente local voltado para fins de estudo e uso pessoal.