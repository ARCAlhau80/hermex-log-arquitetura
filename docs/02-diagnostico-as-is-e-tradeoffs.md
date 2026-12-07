# 02 — Diagnóstico As Is e Trade-offs

> **Case:** Hermex Log — Arquitetura de Soluções (Checkpoint Nível 1)
> **Etapa:** Diagnóstico arquitetural e avaliação de alternativas
> **Objetivo da etapa:** descrever a arquitetura atual, explicitar seus gargalos, comparar alternativas com critérios de negócio e registrar a decisão recomendada com seus trade-offs.

---

## 1. Arquitetura atual (As Is)

O diagrama completo está em [`../diagramas/arquitetura-as-is.drawio`](../diagramas/arquitetura-as-is.drawio).

![Arquitetura As Is — monólito Java, MySQL único e gargalos G1 a G6](../diagramas/preview/arquitetura-as-is.png)

### 1.1 Descrição

A Hermex Log opera uma **aplicação monolítica em Java** que concentra quatro responsabilidades no mesmo processo e no mesmo artefato de deploy:

- Rastreamento de entregas;
- Gestão de rotas;
- Relatórios gerenciais;
- Atendimento ao cliente.

Todos os dados vivem em um **único banco MySQL**, compartilhado entre:

- **OLTP** — operações transacionais em tempo real (atualização de status, rotas, atendimento);
- **OLAP** — relatórios analíticos pesados, varreduras históricas e agregações.

A comunicação entre o **aplicativo dos motoristas** e o sistema central é **síncrona via API REST**: cada evento de rastreamento precisa ser recebido e processado para que a chamada seja concluída. Sob sobrecarga, as requisições entram em fila e atrasam.

Não há documentação das decisões arquiteturais anteriores, o que torna difícil saber **por que** o desenho chegou a esse ponto. A equipe técnica tem sólida experiência em **Java e MySQL**, mas pouca familiaridade com **MongoDB e microsserviços**.

### 1.2 Gargalos identificados

| # | Gargalo | Mecanismo | Efeito no negócio |
| --- | --- | --- | --- |
| G1 | **Ingestão síncrona REST** | Cada evento do motorista ocupa uma thread até ser gravado; picos enfileiram chamadas. | Status defasado no atendimento e sensação de travamento. |
| G2 | **OLTP e OLAP no mesmo banco** | Relatórios pesados disputam CPU, IOPS, buffer pool e conexões com as transações. | Relatórios > 40s e rastreamento lento em horário comercial. |
| G3 | **Queries sem índice/paginação/pré-agregação** | Varreduras históricas completas em tabelas grandes. | Consumo excessivo de recursos e degradação geral. |
| G4 | **Monólito único sem fronteiras internas** | Qualquer módulo pode consumir recursos de todos os outros; deploy e falha são compartilhados. | Quedas no meio do dia derrubam rastreamento, rotas e atendimento juntos. |
| G5 | **Ausência de observabilidade de filas e lag** | Não há medição do atraso entre envio, gravação e leitura. | Incidentes são descobertos pelo cliente, não pela operação. |
| G6 | **Conferência manual no CD (processo)** | Prancheta e caneta, conciliação posterior. | Até 2h de atraso na saída da rota, comprometendo o SLA total. |

> **Diagnóstico-síntese:** o problema não é "o banco ser MySQL" nem "o sistema ser monolítico" em si. O problema é a **ausência de isolamento entre cargas com perfis opostos** (transacional × analítica) e a **ausência de desacoplamento na ingestão de eventos**. A tecnologia atual é adequada; o desenho é que está sobrecarregado.

---

## 2. Alternativas avaliadas

### 2.1 Alternativa 1 — Incremental simples

**O que é:** otimização pontual no monólito (índices, paginação, cache, revisão de queries) + **réplica de leitura** ou estrutura simples de isolamento para relatórios. Sem mudança estrutural de comunicação.

| Dimensão | Avaliação |
| --- | --- |
| Custo | **Baixo** — usa infraestrutura e conhecimento existentes. |
| Prazo | **Curto** — semanas, com entregas incrementais. |
| Habilidades da equipe | **Alta aderência** — 100% Java/MySQL. |
| Risco de reversão | **Baixo** — mudanças localizadas e reversíveis. |
| Desempenho | **Bom no curto prazo**, mas com **teto** se não houver modularização. |
| Disponibilidade | **Melhora parcial** — separa leitura analítica, mas não desacopla a ingestão síncrona. |
| Manutenibilidade | **Média** — reduz dívida local, mantém acoplamento estrutural. |

**Quando faria sentido:** se o orçamento fosse mínimo e o objetivo fosse apenas "apagar o incêndio" por alguns meses.

**Risco principal:** aliviar o sintoma sem resolver a contenção de fundo; o teto arquitetural retorna no próximo crescimento.

### 2.2 Alternativa 2 — Evolução estruturada (RECOMENDADA)

**O que é:**

1. **Monólito modular em Java** — separar internamente rastreamento, rotas, relatórios e atendimento com fronteiras explícitas, sem quebrar o deploy em dezenas de serviços.
2. **Isolamento da carga analítica** — réplica de leitura / estrutura dedicada para relatórios, com pré-agregação e paginação.
3. **Mensageria/fila assíncrona** para ingestão de eventos de rastreamento, com idempotência, retry e DLQ.

| Dimensão | Avaliação |
| --- | --- |
| Custo | **Moderado** — réplica, broker e refatoração modular. |
| Prazo | **Médio/curto, incremental** — cada frente entrega valor isolado. |
| Habilidades da equipe | **Alta aderência** — mantém Java/MySQL; fila tem curva de aprendizado controlada. |
| Risco de reversão | **Baixo a moderado** — cada passo é reversível e independente. |
| Desempenho | **Alto** — picos absorvidos pela fila; relatórios fora do caminho transacional. |
| Disponibilidade | **Alta** — isolamento de falhas entre relatórios e operação; degradação controlada. |
| Manutenibilidade | **Alta** — fronteiras claras, evolução por módulo, ADRs documentando decisões. |

**Justificativa da recomendação:** ataca as causas fundamentais (G1–G5) **sem exigir uma reescrita total**, aproveita a competência existente da equipe e permite entregas graduais com risco controlado. É a opção com melhor relação **impacto × risco × prazo**.

### 2.3 Alternativa 3 — Proposta da equipe técnica: MongoDB + microsserviços

**O que é:** migrar todo o banco para MongoDB e decompor o monólito em microsserviços imediatamente.

| Dimensão | Avaliação |
| --- | --- |
| Custo | **Alto** — reescrita de persistência, nova plataforma, observabilidade distribuída, CI/CD. |
| Prazo | **Longo** — meses a mais, com risco de não entregar valor no curto prazo. |
| Habilidades da equipe | **Baixa aderência** — pouca experiência em MongoDB e microsserviços. |
| Risco de reversão | **Altíssimo** — migração de dados e contratos distribuídos são difíceis de desfazer. |
| Desempenho | **Incerto** — pode melhorar escritas, mas não resolve isolamento OLTP/OLAP por si só. |
| Disponibilidade | **Risco inicial alto** — mais pontos de falha e complexidade operacional antes da maturidade. |
| Manutenibilidade | **Baixa no curto prazo** — alto risco de **distributed monolith** e explosão de complexidade acidental. |

**Riscos explícitos:**

- Trocar um banco relacional consolidado por outro paradigma **sem diagnóstico** pode apenas mover o gargalo.
- Microsserviços aumentam a superfície de falha e exigem **observabilidade, contratos e automação** que a equipe ainda não domina.
- Alto risco de **distributed monolith**: muitos serviços acoplados, com o pior dos dois mundos.
- Prazo longo **sem alívio imediato** para a perda de contratos.

---

## 3. Tabela comparativa consolidada

| Critério | Alt. 1 — Incremental simples | **Alt. 2 — Evolução estruturada** | Alt. 3 — MongoDB + microsserviços |
| --- | --- | --- | --- |
| **Custo** | 🟢 Baixo | 🟡 Moderado | 🔴 Alto |
| **Prazo** | 🟢 Curto | 🟡 Médio/curto (incremental) | 🔴 Longo |
| **Habilidades da equipe** | 🟢 Alta (Java/MySQL) | 🟢 Alta (Java/MySQL + fila) | 🔴 Baixa (MongoDB/microsserviços) |
| **Risco de reversão** | 🟢 Baixo | 🟡 Baixo a moderado | 🔴 Altíssimo |
| **Desempenho** | 🟡 Bom, com teto | 🟢 Alto e sustentável | 🟡 Incerto |
| **Disponibilidade** | 🟡 Melhora parcial | 🟢 Alta (isolamento de falhas) | 🔴 Risco inicial alto |
| **Manutenibilidade** | 🟡 Média | 🟢 Alta (fronteiras claras) | 🔴 Baixa no curto prazo |
| **Ataca as causas-raiz** | 🟡 Parcialmente | 🟢 Sim | 🔴 Não comprovadamente |
| **Alívio no curto prazo** | 🟢 Sim | 🟢 Sim | 🔴 Não |
| **Veredito** | Insuficiente para o crescimento | ✅ **Recomendada** | ❌ Não recomendada agora |

### 3.1 Matriz de decisão ponderada

Pesos definidos pela liderança com base no momento do negócio (receita em risco + equipe pequena).

| Critério | Peso | Alt. 1 | Alt. 2 | Alt. 3 |
| --- | ---: | ---: | ---: | ---: |
| Impacto em receita/retensão no curto prazo | 30% | 3 | 4 | 1 |
| Estabilidade e disponibilidade | 25% | 2 | 4 | 2 |
| Aderência à equipe atual | 20% | 5 | 4 | 1 |
| Custo total | 15% | 5 | 3 | 1 |
| Risco de execução/reversão | 10% | 5 | 4 | 1 |
| **Score ponderado (0–5)** | **100%** | **3,55** | **3,90** | **1,20** |

> A Alt. 1 é segura, mas não sustenta o crescimento; a Alt. 2 equilibra impacto e risco; a Alt. 3 tem o pior score em todos os critérios de negócio no momento atual.

---

## 4. Uso de IA como Copiloto Crítico — 2ª etapa

### 4.1 Prompt crítico utilizado

```text
Atue como um arquiteto revisor cético. Tenho três alternativas para a Hermex Log:

Alt. 1: otimizações pontuais no monólito + réplica de leitura para relatórios.
Alt. 2: monólito modular Java + isolamento analítico + fila assíncrona para eventos de rastreamento.
Alt. 3: migração completa para MongoDB + microsserviços imediatamente.

Para cada alternativa, liste riscos ocultos que eu possa estar subestimando, incluindo
riscos operacionais, de dados, de time e de prazo. Depois diga qual decisão você tomaria
e quais salvaguardas exigiria antes de executar. Não seja diplomático.
```

### 4.2 Análise produzida e impacto na decisão

| Alternativa | Riscos ocultos apontados | Como influenciou a decisão |
| --- | --- | --- |
| **Alt. 1** | Acoplamento oculto permanece; otimização de query pode mascarar contenção estrutural e retornar no próximo pico; réplica sem monitoramento de lag gera leitura inconsistente. | Confirmou que a Alt. 1 é **paliativo**, não solução. Serve apenas como parte da Alt. 2. |
| **Alt. 2** | Necessidade de **monitorar lag de replicação**; **idempotência** obrigatória na fila; **retry/DLQ**; consistência eventual de segundos pode confundir o atendimento; curva de aprendizado em mensageria; risco de a fila virar "lixeira" sem observabilidade. | **Manteve a recomendação**, mas transformou esses riscos em **salvaguardas obrigatórias** nos ADRs e nos requisitos não funcionais. |
| **Alt. 3** | Curva de aprendizado simultânea em dois paradigmas; risco de **distributed monolith**; migração de dados irreversível; prazo longo sem alívio imediato; observabilidade distribuída inexistente; alto custo de oportunidade. | **Reforçou o descarte** da Alt. 3 neste momento e registrou a possibilidade de reavaliação futura, com critérios objetivos. |

### 4.3 O que mudou após a crítica

- A Alt. 2 passou a incluir **monitoramento de lag de replicação** e **observabilidade de fila** como partes da entrega, não como "depois".
- A Alt. 2 passou a exigir **idempotência, retry e DLQ** como critérios de aceite do rastreamento.
- A Alt. 3 foi mantida no documento como alternativa **avaliada e rejeitada**, com critérios de revisão — não como tabu.
- A comunicação executiva (doc 04) foi ajustada para **não prometer ganhos imediatos totais**.

---

## 5. Classificação de subdomínios (DDD) e foco de investimento

| Subdomínio | Classificação | Justificativa | Foco de investimento |
| --- | --- | --- | --- |
| **Rastreamento de entregas** | 🟣 **Core Domain** | É o diferencial competitivo percebido pelo cliente e o principal motivo de retenção/perda de contratos. | Maior investimento: disponibilidade, isolamento, desacoplamento assíncrono, observabilidade. |
| **Gestão de rotas** | 🟣 **Core Domain** | Determina eficiência logística, cumprimento de SLA e custo operacional. | Investimento alto: modelagem de domínio, integração com conferência no CD. |
| **Relatórios gerenciais** | 🔵 **Subdomínio de Suporte** | Necessário para gestão, mas não é diferencial; deve ser **isolado** para não afetar o Core. | Investimento moderado: réplica de leitura, pré-agregação, isolamento de recursos. |
| **Atendimento ao cliente** | ⚪ **Subdomínio Genérico / Suporte** | Consome dados confiáveis do Core; não exige complexidade própria excessiva. | Investimento baixo: consumir APIs/eventos do rastreamento com consistência adequada. |

### 5.1 Implicações arquiteturais

- O investimento deve **proteger o Core** (rastreamento e rotas) de cargas e falhas dos subdomínios de suporte.
- Relatórios **não podem** compartilhar o mesmo caminho crítico do rastreamento — daí a réplica de leitura.
- Atendimento deve **consumir** o estado do rastreamento, não recriá-lo.
- A conferência no CD é uma capacidade do domínio de rotas/operações e deve ser tratada como **evolução do Core**, com baixo custo inicial (app de conferência + leitura de código de barras).

---

## 6. Decisão recomendada

> **Adotar a Alternativa 2 — Evolução estruturada**, executada em frentes incrementais:
>
> 1. Isolar a carga analítica em réplica/estrutura dedicada (ADR-001).
> 2. Adotar fila/mensageria para ingestão de eventos de rastreamento (ADR-002).
> 3. Modularizar o monólito Java por fronteiras de domínio.
> 4. Tratar a conferência manual do CD na sequência, como frente leve de baixo custo.

**Trade-off central aceito:** trocar velocidade de "reescrita total" por **entregas graduais, reversíveis e alinhadas à competência da equipe**, aceitando consistência eventual de segundos no rastreamento em troca de absorção de picos e estabilidade.

**Próxima etapa:** [`03-requisitos-nao-funcionais.md`](./03-requisitos-nao-funcionais.md) — tradução das decisões em requisitos mensuráveis.
