# 01 — Investigação e Mapa de Problemas

> **Case:** Hermex Log — Arquitetura de Soluções (Checkpoint Nível 1)
> **Etapa:** Investigação e descoberta
> **Objetivo da etapa:** separar **sintomas** de **possíveis causas fundamentais**, formular hipóteses verificáveis e priorizar os problemas pelo impacto real no negócio.

---

## 1. Contexto da investigação

A Hermex Log é uma empresa de logística de médio porte especializada em entregas de encomendas para e-commerces. Três áreas relataram dores diferentes, mas com um ponto em comum: **a plataforma atual não separa o que é operação em tempo real do que é processamento pesado**.

| Área | Relato recebido |
| --- | --- |
| Comercial | Perda de contratos porque clientes corporativos dizem que o rastreamento é lento e trava. |
| Operações | Relatórios de desempenho levam mais de 40 segundos e o sistema cai no meio do dia. |
| Atendimento | O status de entrega mostrado ao cliente está defasado quando ele liga. |
| Descoberta adicional (fluxo ponta a ponta) | A conferência de volumes no centro de distribuição é manual, com prancheta e caneta, atrasando a saída da rota em até 2 horas. |

**Regra de ouro desta etapa:** um sintoma é o que o negócio sente; uma causa fundamental é o que, se corrigido, faz o sintoma desaparecer de forma sustentável. A investigação abaixo evita a armadilha de tratar o sintoma com tecnologia nova sem entender o mecanismo que o produz.

---

## 2. Sintomas × possíveis causas fundamentais

### 2.1 Comercial — "o rastreamento é lento e trava"

| | Descrição |
| --- | --- |
| **Sintoma observado** | Perda de contratos e reclamações de clientes corporativos sobre lentidão e travamento no rastreamento. |
| **Possíveis causas fundamentais** | 1. **Contenção de recursos** no servidor e no banco durante picos de acesso. <br>2. **Ausência de isolamento** entre consultas de rastreamento (leves, em tempo real) e cargas pesadas (relatórios, jobs). <br>3. **Bloqueios e gargalos de rede/API**, incluindo polling excessivo do front-end ou chamadas em lote sem paginação. |
| **Evidência necessária para confirmar** | Curvas de latência por endpoint e horário; contagem de conexões/threads no pico; correlação temporal entre geração de relatórios e lentidão; volume de requisições por cliente/tela. |

### 2.2 Operações — "relatórios > 40s e quedas no meio do dia"

| | Descrição |
| --- | --- |
| **Sintoma observado** | Relatórios gerenciais muito lentos e indisponibilidade da plataforma em pleno horário comercial. |
| **Possíveis causas fundamentais** | 1. **Queries analíticas pesadas** rodando diretamente sobre o MySQL transacional, sem isolamento. <br>2. **Falta de índices, paginação e pré-agregação**, forçando varreduras históricas completas. <br>3. **Esgotamento de conexões, memória e threads** nos horários de pico, levando o processo à queda. |
| **Evidência necessária para confirmar** | Plano de execução (EXPLAIN) das queries dos relatórios; horário exato das quedas; correlação com jobs agendados, pico de expedição e geração manual de relatórios; métricas de pool de conexões e heap da JVM. |

### 2.3 Atendimento — "status defasado quando o cliente liga"

| | Descrição |
| --- | --- |
| **Sintoma observado** | O atendente vê uma informação diferente da que o motorista acabou de registrar. |
| **Possíveis causas fundamentais** | 1. **Acoplamento síncrono** na ingestão de eventos dos motoristas, que enfileira e atrasa sob carga. <br>2. **Falta de observabilidade** sobre o atraso entre envio, gravação e leitura do status. <br>3. **Camadas intermediárias não mapeadas** (cache, rotina batch, integração) que defasam a leitura. |
| **Evidência necessária para confirmar** | Timestamp de envio no app × timestamp de gravação no banco × timestamp de leitura na tela; tamanho de filas/backlog; existência de cache com TTL alto; logs de sincronização. |

> **Conclusão parcial:** os três relatos apontam para a mesma raiz estrutural — **um único monólito Java e um único MySQL compartilhando cargas transacionais e analíticas, com ingestão síncrona**. A conferência manual no CD é um problema de processo separado, porém no mesmo fluxo de valor.

---

## 3. Perguntas "Por quê" para investigação

Perguntas formuladas para furar a camada do sintoma. Cada uma tem uma hipótese e um meio de validação.

### Comercial

1. **Por que os clientes dizem que o rastreamento "trava"?**
   - *Onde travá?* Tela inicial, atualização de status ou chamada de API em lote? Em qual horário?
   - *Hipótese:* a tela dispara polling excessivo e/ou consultas sem paginação, competindo com relatórios no mesmo banco.
   - *Validação:* instrumentar o front-end e a API por endpoint, medindo latência p95 e volume de requisições por minuto.
2. **Por que os contratos são cancelados especificamente por isso?**
   - *É indisponibilidade pontual ou atraso recorrente percebido pelo consumidor final?*
   - *Hipótese:* o cliente corporativo mede o SLA de visibilidade da entrega; falhas recorrentes viram risco reputacional para o e-commerce dele.
   - *Validação:* entrevistar 2–3 clientes perdidos e cruzar com o histórico de incidentes do período.

### Operações

1. **Por que os relatórios levam mais de 40s?**
   - *Varredura histórica em tempo real no banco transacional ou falta de índice/agregação?*
   - *Hipótese:* queries sem filtro seletivo e sem pré-agregação varrem tabelas de eventos de rastreamento no MySQL principal.
   - *Validação:* `EXPLAIN` das top 5 queries mais lentas + medir IOPS e CPU do banco durante a execução.
2. **Por que o sistema cai no meio do dia?**
   - *Coincide com geração manual de relatórios, pico de expedição ou job agendado?*
   - *Hipótese:* a combinação de relatório pesado + pico de expedição esgota o pool de conexões/heap e derruba a aplicação.
   - *Validação:* correlacionar logs de queda com agenda de jobs e curva de pedidos; monitorar pool e GC.

### Atendimento

1. **Por que o status exibido está defasado?**
   - *O atraso está entre o envio do motorista, a gravação no servidor ou a leitura na tela?*
   - *Hipótese:* a chamada REST síncrona entra em fila quando o servidor está sobrecarregado, e a gravação só ocorre ao final do processamento.
   - *Validação:* comparar os três timestamps em uma amostra de eventos.
2. **Por que o atendente não vê o status atualizado?**
   - *Fila, cache, timeout ou falha de sincronização?*
   - *Hipótese:* cache/TTL ou timeout na leitura mascaram a atualização já gravada.
   - *Validação:* inspecionar a camada de leitura e reproduzir o cenário com um evento controlado.

---

## 4. Uso de IA como Copiloto Crítico — 1ª etapa

### 4.1 Prompt crítico utilizado

```text
Atue como um arquiteto de soluções cético e experiente. Abaixo está o cenário da Hermex Log:
monólito Java, MySQL único para OLTP e OLAP, ingestão síncrona REST dos motoristas,
relatórios acima de 40s, quedas ao meio-dia, status defasado no atendimento e conferência
manual com prancheta no CD (até 2h de atraso). A equipe domina Java/MySQL, mas tem pouca
experiência com MongoDB e microsserviços. A proposta interna é migrar tudo para MongoDB e
adotar microsserviços imediatamente.

1) Questione as hipóteses causa-raiz que eu listei e aponte o que pode estar sendo ignorado.
2) Separe o que é sintoma do que é causa fundamental.
3) Indique quais evidências eu deveria coletar antes de decidir qualquer tecnologia.
4) Aponte riscos da proposta da equipe técnica.
Seja direto e não valide minhas conclusões sem justificativa.
```

### 4.2 Pontos levantados pela IA e minha avaliação

| Ponto levantado pela IA | Minha avaliação | Ação de investigação |
| --- | --- | --- |
| **Polling excessivo e falta de paginação no front-end** podem gerar carga artificial no rastreamento. | **Concordo** — precisa ser investigado. É uma causa plausível e barata de corrigir. | Medir requisições por tela/cliente e revisar paginação da API. |
| Pode existir **componente intermediário ou rotina batch não mapeada** causando a queda do meio-dia. | **Concordo** — precisa investigar mais. A queda tem horário, o que sugere gatilho agendado. | Levantar agenda de jobs, cache e integrações; correlacionar logs. |
| **Migrar para MongoDB + microsserviços sem diagnóstico** pode piorar o cenário. | **Concordo.** A proposta ataca sintomas e adiciona complexidade operacional sem resolver o isolamento OLTP/OLAP. | Registrar como alternativa de alto risco no diagnóstico (doc 02). |
| As **"entregas que somem"** podem ser **filtro/regra de estado**, não perda de dados. | **Precisa investigar mais.** É uma hipótese forte e muda completamente a prioridade. | Auditar regras de filtro/estado do rastreamento antes de tratar como bug de persistência. |

### 4.3 O que a IA ajudou a mudar no raciocínio

- Reforçou que **a decisão de tecnologia deve vir depois da evidência**, não antes.
- Introduziu a suspeita de **carga gerada pelo próprio cliente do sistema** (polling/paginação), que não estava no relato original.
- Sugeriu investigar **gatilhos agendados** para as quedas do meio-dia.
- Levantou a hipótese de **regra de estado** para "entregas que somem", evitando um diagnóstico falso de perda de dados.

> **Uso crítico, não automático:** todas as sugestões foram tratadas como hipóteses a validar, não como conclusões. Nenhuma foi aceita sem evidência.

---

## 5. Mapa de problemas e priorização

### 5.1 Mapa consolidado

| # | Problema | Sintoma percebido | Causa provável | Área impactada |
| --- | --- | --- | --- | --- |
| P1 | Rastreamento lento/travando | Clientes reclamam, contratos em risco | Contenção de recursos + falta de isolamento + polling/paginação | Comercial / Cliente final |
| P2 | Status de entrega defasado | Atendente vê dado antigo | Ingestão síncrona + cache/fila não observada | Atendimento / Cliente final |
| P3 | Relatórios > 40s | Operação sem visibilidade rápida | Queries analíticas no MySQL transacional sem índice/pré-agregação | Operações |
| P4 | Quedas ao meio-dia | Plataforma indisponível no pico | Esgotamento de conexões/memória por carga concorrente | Operações / Toda a empresa |
| P5 | Conferência manual no CD | Até 2h de atraso na saída da rota | Processo em papel e conciliação tardia | Operações / SLA de entrega |
| P6 | "Entregas que somem" | Percepção de perda de dados | Possível regra/filtro de estado (a validar) | Imagem / Confiança |

### 5.2 Critérios de priorização (fundamentados no negócio)

Critérios usados, nesta ordem:

1. **Impacto em receita e retenção** (contratos em risco).
2. **Impacto em estabilidade operacional** (paradas e degradação do ambiente compartilhado).
3. **Impacto em imagem/confiança** (percepção do cliente final).
4. **Esforço e risco de execução** (como desempate, não como critério principal).

### 5.3 Priorização final

| Prioridade | Problemas | Justificativa de negócio |
| --- | --- | --- |
| 🥇 **1ª** | **P1 + P2** — rastreamento lento/travando e status defasado | Impacto **direto em receita e retenção de contratos**: o rastreamento é o que o cliente corporativo compra e percebe. Corrigir aqui estanca a perda comercial e restaura a confiança. |
| 🥈 **2ª** | **P3 + P4** — relatórios > 40s e quedas ao meio-dia | Impacto **crítico na estabilidade operacional**: a degradação do ambiente compartilhado derruba a operação inteira e é a causa técnica por trás dos sintomas da 1ª prioridade. |
| 🥉 **3ª** | **P5** — conferência manual com prancheta | Impacto operacional alto (até 2h de atraso), porém **tratável em frente paralela de baixo custo** após estabilizar os gargalos críticos; compromete o SLA se ignorado. |
| 4ª | **P6** — "entregas que somem" | Impacto em **imagem/confiança**, mitigado ao estabilizar a atualização (P2) e ao auditar regras de filtro/estado. |

> **Nota de coerência:** a 2ª prioridade não é "menos importante" que a 1ª — ela é a **causa estrutural** que amplifica a 1ª. Priorizamos a experiência de receita primeiro, mas o plano técnico ataca P3/P4 em paralelo porque sem isolamento o rastreamento continuará sofrendo.

---

## 6. Conclusões da etapa

- Os três relatos são **manifestações de uma mesma raiz estrutural**: monólito único + MySQL único (OLTP e OLAP juntos) + ingestão síncrona.
- A conferência com prancheta é um **problema de processo** no mesmo fluxo de valor, com impacto direto no SLA.
- A proposta de "MongoDB + microsserviços imediatamente" **não é sustentada pela evidência** e será avaliada criticamente na etapa de diagnóstico.
- A priorização é guiada por **receita e estabilidade**, não por preferência tecnológica.

**Próxima etapa:** [`02-diagnostico-as-is-e-tradeoffs.md`](./02-diagnostico-as-is-e-tradeoffs.md) — desenho do As Is, comparação de alternativas e classificação de subdomínios.
