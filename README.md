# API Inteligente de Orçamento Financeiro (Spring Boot + Spring AI)

Projeto desenvolvido para o desafio da DIO com o objetivo de integrar **Inteligência Artificial Generativa** a uma API REST em Java com **Spring Boot** e **Spring AI**, permitindo registrar e consultar transações financeiras por texto ou comandos de voz.

## Funcionalidades e Fluxo Principal
1. **Recebimento de comando:** A API aceita comandos em texto (`POST /api/budget/chat`) ou arquivos de áudio (`POST /api/budget/voice/text` e `POST /api/budget/voice/audio`).
2. **Transcrição (Speech-to-Text):** Converte o áudio enviado em texto utilizando a Transcription API (`whisper-1`).
3. **Interpretação e Tool Calling:** O `ChatClient` interpreta a intenção do usuário e executa funções Java reais (`@Tool`) conectadas ao banco de dados.
4. **Persistência:** As transações (receitas e despesas) são salvas e consultadas via Spring Data JPA no banco H2.
5. **Síntese de Voz (Text-to-Speech):** No endpoint de voz para voz, a resposta da IA é convertida em áudio MP3 (`tts-1`).

## Melhorias Implementadas
* **Validação de transações na Tool:** Impede o registro de valores nulos, zerados ou negativos antes de persistir no banco, retornando uma mensagem clara para o assistente.
* **Nova ferramenta de consulta por categoria:** Adicionada a `@Tool` `consultarPorCategoria` para somar e listar a quantidade de movimentações em uma categoria específica (ex: *Alimentação*, *Transporte*).
* **Endpoint de texto (`/api/budget/chat`):** Facilita testes rápidos do assistente e do *Tool Calling* via JSON sem depender exclusivamente de upload de áudio.

## Tecnologias Utilizadas
* Java 21
* Spring Boot
* Spring AI (OpenAI: `ChatClient`, `Tool Calling`, `Transcription API`, `Speech API`)
* Spring Data JPA
* H2 Database
* Maven

## Estrutura do Projeto
* `model`: Entidade `Transaction` e enum `TransactionType`.
* `repository`: `TransactionRepository` com consulta derivada por categoria.
* `tools`: `TransactionTools` contendo as ferramentas expostas para a IA.
* `service`: `BudgetAssistantService` orquestrando chat, transcrição e síntese de voz.
* `controller`: `TransactionController` expondo os endpoints REST.

## Como Executar
1. Configure a variável de ambiente `OPENAI_API_KEY` (ou informe sua chave no `src/main/resources/application.properties`).
2. Execute a classe `BudgetApplication`.
3. A aplicação estará disponível em `http://localhost:8081`.

## Exemplos de Testes (PowerShell)

**Listar transações cadastradas:**
```powershell
Invoke-RestMethod -Uri "http://localhost:8081/api/budget/transactions" -Method Get