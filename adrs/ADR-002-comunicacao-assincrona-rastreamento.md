# ADR-002 — Adotar comunicação assíncrona baseada em eventos/filas para ingestão de atualizações de rastreamento

| Campo | Valor |
| --- | --- |
| **Estado** | ✅ Aceito |
| **Data** | 2026-12-07 |
| **Decisores** | Arquitetura de Soluções, Liderança Técnica, Operações |
| **Contexto do case** | Checkpoint Nível 1 — Hermex Log |

---

## 1. Contexto

O **aplicativo dos motoristas** envia atualizações de rastreamento para o sistema central por meio de **chamadas síncronas via API REST**. Cada requisição precisa ser recebida e processada para ser concluída.

Sob sobrecarga, esse modelo apresenta três efeitos:

1. **Enfileiramento de chamadas:** os eventos dos motoristas esperam vez, e o status chega atrasado ao sistema.
2. **Acoplamento de disponibilidade:** se o servidor central está lento ou indisponível, o envio do motorista falha ou fica pendente.
3. **Status defasado no atendimento:** como a gravação depende do processamento síncrono, o atendente vê uma informação diferente da que o motorista acabou de registrar.

A investigação (doc 01) mostrou que o problema não é o volume de eventos em si, mas a **forma síncrona de ingestão**, que transforma picos naturais de expedição em filas e atrasos percebidos pelo cliente.

---

## 2. Decisão

> **Vamos adotar comunicação assíncrona por meio de fila/mensageria para ingerir e processar os eventos de atualização de rastreamento enviados pelos motoristas, mantendo síncronas apenas as consultas que exigem resposta imediata.**

Detalhamento:

1. O app do motorista **publica o evento** em uma fila/broker e recebe confirmação de aceite.
2. Um **consumidor idempotente** processa o evento e grava o status no MySQL transacional.
3. **Consultas de rastreamento** (tela do cliente, atendimento) permanecem **síncronas** para resposta imediata.
4. A fila deve ter **retry com backoff**, **DLQ** e **observabilidade** (profundidade, idade da mensagem, taxa de falha).
5. A **ordenação por entrega** deve ser preservada (particionamento por identificador de entrega, quando aplicável).

---

## 3. Consequências

### 3.1 Positivas

- **Absorção de picos:** a fila funciona como amortecedor entre o app do motorista e o banco.
- **Desacoplamento de disponibilidade:** o motorista não depende da resposta imediata do servidor central para registrar o evento.
- **Melhor experiência no atendimento:** o status é processado de forma contínua e previsível.
- **Escalabilidade do consumo:** é possível aumentar consumidores sem reescrever o produtor.
- **Base para evolução:** o mesmo barramento pode alimentar notificações e integrações futuras.

### 3.2 Negativas

- **Consistência eventual de segundos:** o status pode levar alguns segundos para aparecer; é preciso comunicar e aceitar esse comportamento.
- **Necessidade de idempotência:** eventos duplicados (reenvio do app) não podem gerar status incorreto.
- **Complexidade operacional:** broker precisa de monitoramento, alertas, DLQ e procedimentos de reprocessamento.
- **Curva de aprendizado** da equipe em mensageria.
- **Risco de "fila lixeira":** sem observabilidade, mensagens podem se acumular silenciosamente.
- **Ordenação:** eventos fora de ordem podem gerar status inconsistente se não houver cuidado no particionamento.

---

## 4. Trade-off aceito

Aceitamos **consistência eventual de segundos** e **maior complexidade operacional** em troca de **absorção de picos, desacoplamento e disponibilidade do rastreamento**.

Em outras palavras: preferimos **um status que chega alguns segundos depois, mas sempre chega**, a **um status que tenta ser instantâneo e trava sob carga**.

---

## 5. Gestão da dívida técnica e critérios de aceite obrigatórios

| Item | Critério obrigatório | Cadência |
| --- | --- | --- |
| **Idempotência** | Evento duplicado não altera o resultado; chave de idempotência documentada | Obrigatório no go-live |
| **Retry + backoff** | Falhas temporárias são reprocessadas sem sobrecarregar o banco | Obrigatório no go-live |
| **DLQ** | Todo evento que falha persistentemente vai para DLQ **com alerta**; nenhum descarte silencioso | Obrigatório no go-live |
| **Observabilidade de fila** | Profundidade, idade da mensagem mais antiga, taxa de falha e throughput monitorados | Contínuo |
| **Monitoramento de lag** | Alerta quando a idade da mensagem ultrapassa o limiar (p95 ≤ 60s conforme RNF-04) | Contínuo |
| **Ordenação por entrega** | Particionamento e regra de versão/sequência para evitar regressão de status | A cada evolução do esquema |
| **Runbook de reprocessamento** | Procedimento documentado para reprocessar DLQ | Semestral (teste) |

**Evolução da dívida:** avaliar a substituição do broker por solução gerenciada ou por streaming quando o volume e a necessidade de retenção crescerem — decisão a ser tomada com dados de operação.

---

## 6. Alternativas consideradas

| Alternativa | Motivo do descarte |
| --- | --- |
| **Manter ingestão 100% síncrona** | Mantém filas e atrasos sob pico; não resolve o sintoma central do atendimento. |
| **Aumentar apenas a capacidade do servidor** | Adia o problema e aumenta custo sem desacoplar; picos continuam derrubando a operação. |
| **Migrar para microsserviços com comunicação assíncrona imediatamente** | Complexidade e risco desproporcionais ao estágio atual; a fila entrega o benefício principal com muito menos custo. |
| **Fila/mensageria com consumidor idempotente (escolhida)** | Entrega desacoplamento e absorção de picos com risco controlado e aderência à equipe. |

---

## 7. Referências

- [`../docs/01-investigacao-e-mapa-de-problemas.md`](../docs/01-investigacao-e-mapa-de-problemas.md) — sintomas e causas da ingestão síncrona.
- [`../docs/03-requisitos-nao-funcionais.md`](../docs/03-requisitos-nao-funcionais.md) — RNF-02 e RNF-04.
- [`../diagramas/arquitetura-to-be.drawio`](../diagramas/arquitetura-to-be.drawio) — fluxo assíncrono na página de componentes.
- [`ADR-001-estrategia-de-dados-e-isolamento-analitico.md`](./ADR-001-estrategia-de-dados-e-isolamento-analitico.md) — decisão complementar de isolamento analítico.
