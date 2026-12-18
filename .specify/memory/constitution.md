# Constituição do Projeto: Inventory API

## Princípios Fundamentais

### I. Simplicidade Primeiro (MVP)

- Implementar apenas o que a especificação atual exige (YAGNI).
- Manter um monolito modular em um único binário. O MVP exclui microsserviços, filas,
  cache distribuído e barramento de eventos (event bus).
- Preferir a biblioteca padrão do Go. Justificar no plano cada nova dependência externa.
- Excluir do MVP lotes e validade, números de série, múltiplos depósitos com transferências,
  custo médio e FIFO, kits, integração com marketplaces e relatórios avançados.

### II. Estoque é um Ledger (Movimentações Imutáveis)

- Nunca editar o saldo diretamente. Toda alteração gera uma movimentação de entrada, saída,
  ajuste, devolução, perda, reserva ou liberação.
- O histórico aceita apenas acréscimos (append-only). Para preservar a rastreabilidade,
  corrigir erros com movimentações compensatórias. É proibido editar ou apagar movimentações.
- Registrar em cada movimentação o SKU/variante, o local, o tipo, a quantidade, a data e hora
  em UTC, o motivo, a referência ao pedido ou à compra e o usuário responsável.
- Calcular o saldo disponível subtraindo a quantidade reservada da quantidade em mãos.

### III. Integridade e Concorrência

- O saldo disponível nunca pode ficar negativo.
- Executar reservas e baixas em transação de banco com bloqueio de linha
  (`SELECT ... FOR UPDATE`) ou verificação atômica no `UPDATE`.
- Garantir a idempotência das escritas acionadas por pedidos com chave de idempotência
  ou referência única, para que retentativas não dupliquem movimentações.
- Manter as regras de negócio na camada de serviço. Handlers HTTP não podem implementá-las.

### IV. Test-First Pragmático

- Escrever testes unitários antes ou junto com a implementação das regras de domínio,
  incluindo reserva, baixa, cancelamento, ajuste e estoque mínimo.
- Cobrir cada endpoint com ao menos um teste de integração contra PostgreSQL real,
  usando Testcontainers ou Docker Compose. Não usar mocks de banco nos fluxos críticos.
- Criar testes dedicados para casos de concorrência, incluindo reservas simultâneas do mesmo SKU.
- Exigir que `go test ./...` e `go vet ./...` passem antes de qualquer merge.

### V. API Clara e Consistente

- Usar REST sobre JSON, com versão em `/v1`. Manter o contrato OpenAPI junto ao código.
- Padronizar os erros conforme a RFC 7807 (`application/problem+json`) e usar o código HTTP
  adequado ao caso, incluindo 400, 404, 409 e 422.
- Paginar todas as listagens por `limit` e `offset` ou por cursor. Proibir respostas ilimitadas.
- Representar valores monetários em centavos inteiros com o código da moeda. Nunca usar `float`.
- Representar datas e horários em ISO 8601 e UTC.
- Usar o SKU como chave de negócio única e imutável e um ID interno (UUID ou `bigserial`)
  como chave primária.

### VI. Observabilidade e Operação Mínimas

- Emitir logs estruturados com `log/slog` e incluir um request ID por requisição.
- Disponibilizar os endpoints `/healthz` e `/readyz`.
- Configurar a aplicação por variáveis de ambiente (12-factor). Nunca incluir segredos no repositório.
- Implementar desligamento gracioso e configurar timeouts no servidor HTTP e no banco de dados.

### VII. Segurança Básica

- Autenticar com API key ou JWT no MVP e adotar dois perfis, `admin` e `operator`.
- Validar toda entrada na borda da aplicação e usar sempre consultas parametrizadas.
- Registrar o usuário responsável em cada operação de escrita.

## Restrições Técnicas

- **Linguagem** — Usar a versão estável mais recente do Go, fixada no `go.mod`.
- **HTTP** — Usar `net/http` com `ServeMux` do Go 1.22 ou superior. Adotar `chi` apenas
  se o plano demonstrar a necessidade.
- **Banco de dados** — Usar PostgreSQL.
- **Acesso a dados** — Usar `pgx` com SQL explícito ou `sqlc`. Não usar ORM pesado.
- **Migrações** — Usar `golang-migrate` ou `goose`. Manter todas as migrações reversíveis
  e versionadas no repositório.
- **Estrutura** — Organizar o código em `cmd/api` e `internal/{domain,service,repository,http}`.
  As dependências apontam para dentro. O handler chama o serviço, que acessa o repositório
  por meio de interfaces.
- **Qualidade** — Executar `gofmt`, `go vet` e `golangci-lint` no CI.
- **Execução local** — O comando `docker compose up` deve iniciar a API e o PostgreSQL.

## Fluxo de Desenvolvimento

- Todo trabalho segue o ciclo do Spec Kit `specify → plan → tasks → implement`.
- Cada feature exige uma especificação própria com histórias de usuário e critérios de aceite
  testáveis.
- O plano deve verificar explicitamente a conformidade com esta constituição e registrar a
  justificativa de cada desvio.
- Manter uma feature por branch e usar commits pequenos e atômicos seguindo Conventional Commits.
- Concluir uma feature somente com os testes passando e o contrato OpenAPI atualizado.

## Governança

Esta constituição prevalece sobre preferências pontuais e decisões de implementação.
Toda complexidade adicional, incluindo nova dependência, camada ou serviço, exige
justificativa escrita no plano. Antes do merge, a revisão deve verificar a conformidade
da implementação com esta constituição e conferir as justificativas registradas no plano.

Cada emenda deve registrar o motivo da mudança, atualizar a versão e a data da última
emenda e preservar a data de ratificação original. Aplicar o versionamento semântico
conforme o impacto da mudança.

- **MAJOR** — Remoção ou redefinição incompatível de princípios ou regras de governança.
- **MINOR** — Adição de princípio ou seção, ou ampliação substancial das orientações.
- **PATCH** — Esclarecimento ou correção de redação sem mudança de significado.

**Versão:** 1.0.0 | **Ratificada:** 2026-12-18 | **Última emenda:** 2026-12-18
