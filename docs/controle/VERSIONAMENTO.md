# Controle documental — kafka

## MSG-KAFKA 2.0.1 — confirmação após escrever na saída (11/12/2026)

- O comando `consumir` esvazia a saída padrão antes de confirmar cada offset. Falha de escrita preserva o offset da mensagem para o mesmo grupo.
- KFK-21 e KFK-22 verificam a ordem e o fluxo de falha. A confirmação do Kafka continua independente do processamento que outra aplicação fizer com a linha recebida.
- Um teste local com Apache Kafka 3.9.1 verificou publicação, leitura com saída redirecionada, offset 1 confirmado e ausência de offset para outro grupo quando o pipe foi fechado.

Versão inicial: **1.0.0**, em 11/11/2026. Código auditado: `754092c70eeb10efb241d1e072cc05ab94931392`.

| ID | Arquivo | Versão | Motivo |
|---|---|---|---|
| MSG-KAFKA-PROJ | [Projeto](../projeto/ESPECIFICACAO.md) | 1.0.0 | Análise do domínio e código |
| MSG-KAFKA-UML | [Arquitetura/UML](../uml/README.md) | 1.0.0 | Componentes, dados, fluxos |
| MSG-KAFKA-TST | [Plano de testes](../testes/PLANO_DE_TESTES.md) | 1.0.0 | Casos existentes e lacunas |

## MSG-KAFKA 1.1.0 — 14/11/2026

- Bind de broker externo e Control Center restringido a `127.0.0.1`.
- Listener interno `kafka:9092` preservado somente na rede Docker; externo `localhost:9094`, sem `host.docker.internal` forçado.
- CI declarativa Docker Compose e testes de portas/anúncios/tópicos em `infra-tests/`.
- Mantidos Kafka Confluent 7.3.0, ZooKeeper, PLAINTEXT e replicação 1 apenas para laboratório.
- Pendência de homologação E2E, TLS/SASL, monitoramento e isolamento de rede antes de implantação.

### Regras
Versão **MAJOR** quando o contrato mudar; **MINOR** para casos/fluxos novos; **PATCH** para correções editoriais. Cada PR que alterar comportamento deve atualizar os documentos afetados e registrar o SHA testado e evidências, nunca substituir execução por proposta.

## MSG-KAFKA 1.2.0 — publicador nativo de rastreamento (14/11/2026)

- Preservado o envelope Python genérico para aprendizado isolado.
- Adicionado publicador nativo `RouteCreated`/`DeliveryStarted` alinhado ao contrato do Go Simulator.
- Validada estrutura e limites compartilhados (600 coordenadas, 256 KiB), sem alterações de tópicos ou volumes.
- CLI `publicar-rastreamento` aguarda confirmação do broker e retorna falhas sem anunciar sucesso.
- Suíte de testes de contrato/CLI e documentação específica do uso conjunto.
- **Pendente:** broker real, deduplicação, tratamento de poison messages, DLQ, TLS/SASL e homologação E2E.

## MSG-KAFKA 2.0.0 — separar envelope genérico dos tópicos nativos (14/11/2026)

- Mudança de contrato intencional: `criar_evento` e CLI `publicar` **não** enviam mais envelopes genéricos a `route`, `freight` ou `simulation`, evitando parar consumidor Go por poison message.
- Novo tópico `laboratorio` gerado por Docker Compose recebe somente mensagens didáticas; CLI `consumir` continua capaz de inspecionar todos os quatro tópicos.
- O publicador `publicar-rastreamento` continua enviando JSON nativo de `RouteCreated` e `DeliveryStarted` a `route` sem modificação de wire format.
- Testes unitários provam recusa de mistura antes de conectar e a configuração do Compose valida presença do tópico. **Não** substitui DLQ/retries nem E2E com broker.

Compatibilidade: scripts antigos que usavam `publicar --topico route` devem mudar para `publicar-rastreamento` ou usar `laboratorio` em exercícios isolados. Nenhum broker remoto foi alterado.
