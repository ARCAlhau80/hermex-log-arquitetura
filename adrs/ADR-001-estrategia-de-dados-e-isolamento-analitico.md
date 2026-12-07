# ADR-001 — Manter MySQL como base transacional e isolar consultas analíticas de relatórios

| Campo | Valor |
| --- | --- |
| **Estado** | ✅ Aceito |
| **Data** | 2026-12-07 |
| **Decisores** | Arquitetura de Soluções, Liderança Técnica, Operações |
| **Contexto do case** | Checkpoint Nível 1 — Hermex Log |

---

## 1. Contexto

A Hermex Log mantém um **único banco MySQL** que atende, ao mesmo tempo:

- as **operações transacionais em tempo real (OLTP)** — atualização de status de rastreamento, gestão de rotas e atendimento;
- os **relatórios analíticos pesados (OLAP)** — varreduras históricas, agregações de desempenho de entregas e indicadores gerenciais.

Essa convivência gera **contenção de recursos**: relatórios que levam **mais de 40 segundos** consomem CPU, IOPS, buffer pool e conexões que deveriam servir à operação. No horário de pico, a combinação de relatórios pesados com o volume de expedição **esgota conexões e memória e derruba a aplicação no meio do dia**. Como consequência, o rastreamento fica lento e o status percebido pelo cliente fica defasado.

A equipe técnica tem **sólida experiência em Java e MySQL** e **pouca familiaridade com MongoDB**. A proposta inicial de migrar todo o banco para MongoDB não é sustentada pela evidência: o problema não é o paradigma do banco, mas a **ausência de isolamento entre cargas com perfis opostos**.

---

## 2. Decisão

> **Vamos manter o MySQL como banco transacional principal e isolar a carga analítica e de relatórios pesados em uma estrutura/réplica de leitura dedicada, descartando a migração completa para MongoDB neste momento.**

Detalhamento:

1. O **MySQL principal** permanece como fonte da verdade transacional (OLTP).
2. Relatórios passam a consultar uma **réplica de leitura dedicada** (ou estrutura analítica equivalente), com **pré-agregação** e paginação.
3. Queries legadas pesadas passam por **revisão de índices e planos de execução**.
4. A migração para MongoDB **não é descartada para sempre**, mas é **removida do escopo atual** e condicionada a critérios objetivos de revisão.

---

## 3. Consequências

### 3.1 Positivas

- **Ganho de estabilidade:** relatórios deixam de competir diretamente com a operação transacional.
- **Aproveitamento do conhecimento existente:** a equipe continua produtiva em Java/MySQL, sem curva de aprendizado de um novo paradigma.
- **Menor custo e menor prazo** em comparação a uma migração completa.
- **Redução de risco de reversão:** a mudança é incremental e pode ser ajustada ou desfeita.
- **Base para o futuro:** o isolamento cria espaço para evoluir a análise sem tocar no caminho crítico.

### 3.2 Negativas

- **Lag de replicação:** a réplica pode ficar alguns segundos atrás do banco principal; relatórios muito sensíveis ao tempo precisam de tratamento adequado.
- **Manutenção adicional:** índices, sincronização e monitoramento da réplica exigem disciplina operacional.
- **Dívida em queries legadas:** relatórios antigos podem continuar pesados se não forem revisados.
- **Custo de infraestrutura** para a réplica/estrutura analítica.
- **Não resolve, sozinho, a ingestão síncrona** — por isso é complementado pelo ADR-002.

---

## 4. Trade-off aceito

Aceitamos **consistência eventual de relatórios** e **esforço contínuo de manutenção de índices/replicação** em troca de **estabilidade transacional, menor custo, menor prazo e aderência à competência da equipe**.

Em outras palavras: preferimos **um sistema estável e previsível hoje** a uma **migração longa e incerta** que não ataca a causa fundamental.

---

## 5. Gestão da dívida técnica

| Item de dívida | Ação | Cadência |
| --- | --- | --- |
| Queries legadas pesadas | Revisão periódica com `EXPLAIN`, índices e pré-agregação | Trimestral |
| Lag de replicação | Monitoramento com alerta e limiar definido; fallback de leitura quando necessário | Contínuo |
| Sincronização de esquema | Processo versionado de migração e validação da réplica | A cada release |
| Relatórios que ainda varrem histórico | Catálogo de relatórios com SLA e plano de otimização | Semestral |
| Capacidade da réplica | Revisão de dimensionamento conforme crescimento | Semestral |

**Critério de revisão desta decisão:** se, após a estabilização, os relatórios continuarem limitados por modelo relacional ou se surgir necessidade analítica que justifique um paradigma dedicado, a migração será **reavaliada com dados**, não por preferência tecnológica.

---

## 6. Alternativas consideradas

| Alternativa | Motivo do descarte |
| --- | --- |
| **Migrar tudo para MongoDB imediatamente** | Alto custo, prazo longo, baixa aderência da equipe, altíssimo risco de reversão e sem evidência de que resolveria o isolamento OLTP/OLAP. |
| **Manter tudo no MySQL sem isolamento** | Mantém a contenção e as quedas; não ataca a causa fundamental. |
| **Réplica de leitura + revisão de queries (escolhida)** | Melhor relação impacto × risco × custo, com aproveitamento da equipe. |

---

## 7. Referências

- [`../docs/02-diagnostico-as-is-e-tradeoffs.md`](../docs/02-diagnostico-as-is-e-tradeoffs.md) — comparação das alternativas.
- [`../docs/03-requisitos-nao-funcionais.md`](../docs/03-requisitos-nao-funcionais.md) — RNF-01 e RNF-03.
- [`../diagramas/arquitetura-to-be.drawio`](../diagramas/arquitetura-to-be.drawio) — página de componentes com a réplica de leitura.
- [`ADR-002-comunicacao-assincrona-rastreamento.md`](./ADR-002-comunicacao-assincrona-rastreamento.md) — decisão complementar de ingestão assíncrona.
