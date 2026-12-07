# Hermex Log — Arquitetura de Soluções

> **Case de estudo — Checkpoint Nível 1 · Carreira de Arquitetura de Soluções**
>
> Da dor de negócio à decisão arquitetural documentada: investigação, diagnóstico, trade-offs, requisitos não funcionais, comunicação executiva e diagramas C4 no Draw.io.

---

## 📌 O cenário de negócio

A **Hermex Log** é uma empresa de logística de médio porte especializada em entregas de encomendas para e-commerces. O negócio cresceu, mas a plataforma não acompanhou, e três áreas começaram a relatar dores que pareciam independentes:

| Área | Dor relatada |
| --- | --- |
| **Comercial** | Perda de contratos porque clientes corporativos dizem que o **rastreamento é lento e trava**. |
| **Operações** | **Relatórios acima de 40 segundos** e **quedas no meio do dia**. |
| **Atendimento** | **Status de entrega defasado** quando o cliente liga. |
| **Descoberta no fluxo ponta a ponta** | **Conferência de volumes manual** com prancheta e caneta, atrasando a saída da rota em **até 2 horas**. |

A arquitetura atual é um **monólito Java único** com **um único MySQL** compartilhado entre cargas transacionais (OLTP) e analíticas (OLAP), além de **ingestão síncrona via REST** dos eventos dos motoristas. A equipe domina **Java e MySQL**, mas tem pouca experiência com **MongoDB e microsserviços** — e a proposta inicial era justamente migrar tudo para MongoDB e adotar microsserviços imediatamente.

**A pergunta que guiou o case:** esse é o remédio certo, ou estamos tratando o sintoma com uma tecnologia nova sem entender a causa?

---

## 🧭 Metodologia — as 4 etapas

### 1. Investigação e mapa de problemas
Separar **sintomas** de **causas fundamentais**, formular perguntas "por quê" por área e priorizar pelo **impacto no negócio** (receita, estabilidade, imagem) — não por preferência tecnológica.
→ [`docs/01-investigacao-e-mapa-de-problemas.md`](./docs/01-investigacao-e-mapa-de-problemas.md)

### 2. Diagnóstico As Is e trade-offs
Descrever a arquitetura atual e seus gargalos, comparar **3 alternativas** em custo, prazo, habilidades, risco de reversão, desempenho, disponibilidade e manutenibilidade, e classificar os **subdomínios (DDD)** para direcionar investimento.
→ [`docs/02-diagnostico-as-is-e-tradeoffs.md`](./docs/02-diagnostico-as-is-e-tradeoffs.md)

### 3. Requisitos não funcionais
Transformar frases vagas ("funcionar quando relatórios estiverem fora", "saber em menos de 5 minutos") em requisitos **mensuráveis**, com **número, cenário e critério de verificação**.
→ [`docs/03-requisitos-nao-funcionais.md`](./docs/03-requisitos-nao-funcionais.md)

### 4. Comunicação executiva e fluxo ponta a ponta
Traduzir as decisões para a diretoria **sem jargão** e analisar o **fluxo de valor completo**, distinguindo **complexidade essencial** de **complexidade acidental**.
→ [`docs/04-comunicacao-executiva-e-fluxo-ponta-a-ponta.md`](./docs/04-comunicacao-executiva-e-fluxo-ponta-a-ponta.md)

---

## 🏛️ Decisões arquiteturais (ADRs)

| ADR | Decisão | Estado |
| --- | --- | --- |
| [ADR-001](./adrs/ADR-001-estrategia-de-dados-e-isolamento-analitico.md) | **Manter MySQL como base transacional e isolar consultas analíticas** em réplica de leitura dedicada, descartando a migração completa para MongoDB neste momento. | ✅ Aceito |
| [ADR-002](./adrs/ADR-002-comunicacao-assincrona-rastreamento.md) | **Adotar comunicação assíncrona por fila/mensageria** para ingestão de eventos de rastreamento, mantendo síncronas apenas as consultas que exigem resposta imediata. | ✅ Aceito |

### Alternativa escolhida: Evolução estruturada

1. **Monólito modular em Java**, com fronteiras de domínio explícitas.
2. **Isolamento da carga analítica** em réplica de leitura / estrutura dedicada.
3. **Fila assíncrona** para eventos de rastreamento, com idempotência, retry e DLQ.
4. **Conferência no CD** tratada na sequência, como frente leve de baixo custo.

**Por quê?** Ataca as causas fundamentais (contenção OLTP/OLAP + acoplamento síncrono) aproveitando a competência da equipe, com entregas graduais e risco de reversão baixo a moderado. A migração para MongoDB + microsserviços foi **avaliada e rejeitada neste momento** por custo, prazo, baixa aderência da equipe e alto risco de *distributed monolith*.

---

## 🗺️ Diagramas

| Diagrama | Conteúdo |
| --- | --- |
| [`diagramas/arquitetura-as-is.drawio`](./diagramas/arquitetura-as-is.drawio) | Atores, monólito Java, MySQL único e os **6 gargalos (G1–G6)** destacados. |
| [`diagramas/arquitetura-to-be.drawio`](./diagramas/arquitetura-to-be.drawio) | **Página 1:** visão de contexto (C4 N1). **Página 2:** componentes, fluxos síncronos × assíncronos, broker, MySQL transacional e réplica de leitura. |

**Como abrir:** use o [draw.io](https://app.diagrams.net/) (web) ou a extensão Draw.io no VS Code. Os arquivos são XML `<mxfile>` válidos com múltiplas páginas no to-be.

### Preview — As Is

![Arquitetura As Is — monólito Java, MySQL único e gargalos G1 a G6](./diagramas/preview/arquitetura-as-is.png)

### Preview — To Be (Contexto — C4 Nível 1)

![Arquitetura To Be — visão de contexto](./diagramas/preview/arquitetura-to-be-contexto.png)

### Preview — To Be (Componentes e Fluxos)

![Arquitetura To Be — componentes, fila assíncrona e réplica de leitura](./diagramas/preview/arquitetura-to-be-componentes.png)

> Os PNGs em [`diagramas/preview/`](./diagramas/preview/) são exportações dos arquivos `.drawio` (escala 2×) para visualização rápida no GitHub.

---

## 🗂️ Índice de navegação

```text
hermex-log-arquitetura/
├── README.md                                    ← este arquivo
├── docs/
│   ├── 01-investigacao-e-mapa-de-problemas.md   ← sintomas × causas, perguntas, IA copiloto, priorização
│   ├── 02-diagnostico-as-is-e-tradeoffs.md      ← As Is, 3 alternativas, matriz de decisão, DDD
│   ├── 03-requisitos-nao-funcionais.md          ← RNF-01 a RNF-04 mensuráveis e verificáveis
│   └── 04-comunicacao-executiva-e-fluxo-ponta-a-ponta.md ← diretoria, fluxo de valor, prancheta
├── adrs/
│   ├── ADR-001-estrategia-de-dados-e-isolamento-analitico.md
│   └── ADR-002-comunicacao-assincrona-rastreamento.md
├── diagramas/
│   ├── arquitetura-as-is.drawio
│   ├── arquitetura-to-be.drawio
│   └── preview/
│       ├── arquitetura-as-is.png
│       ├── arquitetura-to-be-contexto.png
│       └── arquitetura-to-be-componentes.png
└── divulgacao/
    └── post-linkedin.md                          ← texto pronto para publicação
```

---

## 🧠 Uso de IA como copiloto crítico

A IA foi usada em **todas as etapas**, mas sempre como **copiloto crítico** — nunca como fonte automática de verdade:

| Etapa | Como a IA foi usada | O que foi rejeitado/ajustado |
| --- | --- | --- |
| Investigação | Questionar hipóteses, sugerir polling excessivo, jobs agendados e regras de estado para "entregas que somem". | Nada foi aceito sem evidência; hipóteses viraram itens de investigação. |
| Diagnóstico | Listar riscos ocultos das 3 alternativas e salvaguardas necessárias. | Riscos viraram requisitos obrigatórios (lag, idempotência, DLQ). |
| Requisitos | Transformar frases vagas em métricas (99,5%, p95 < 5 min). | Números foram justificados e calibrados para a realidade da empresa. |
| Comunicação | Traduzir decisões técnicas para a diretoria. | Promessas irreais e jargões foram removidos; ganhos graduais explicitados. |

**Princípio:** a IA acelera o raciocínio e expõe pontos cegos; a **responsabilidade pela decisão é humana**.

---

## 🛠️ Ferramentas utilizadas

- **Markdown** — toda a documentação (docs, ADRs, README, divulgação).
- **Draw.io / diagrams.net** — diagramas As Is e To Be em XML versionável.
- **ADRs (Architecture Decision Records)** — registro estruturado de decisões, consequências e dívida técnica.
- **IA como copiloto crítico** — questionamento de hipóteses, riscos e narrativa executiva.

---

## 📈 Principais lições aprendidas

1. **Negócio antes de tecnologia.** O problema não era "MySQL ser relacional", mas a falta de isolamento entre cargas com perfis opostos.
2. **Sintoma não é causa.** "Rastreamento lento" e "relatórios lentos" tinham a mesma raiz; tratar cada um isoladamente não resolveria.
3. **A melhor arquitetura é a que a equipe consegue operar.** Aderência a Java/MySQL reduziu risco e prazo.
4. **Trade-offs precisam ser explícitos.** Consistência eventual de segundos foi aceita conscientemente em troca de absorção de picos.
5. **Requisito sem número não é requisito.** "Funcionar sob falha" virou 99,5% + 99% em cenário definido.
6. **Complexidade essencial × acidental.** Conferir volumes é essencial; prancheta é acidental.
7. **IA sem ceticismo vira eco.** O valor esteve em usar a IA para **contrariar** hipóteses, não para confirmá-las.

---

## 🚀 Próximos passos

- [ ] Detalhar o plano de execução incremental (frentes de réplica, fila e modularização).
- [ ] Definir catálogo de relatórios e SLAs por relatório.
- [ ] Especificar o app de conferência no CD (leitura de código de barras).
- [ ] Criar os dashboards de observabilidade (fila, lag, latência p95).
- [ ] Reavaliar a decisão de banco com dados após a estabilização.
- [ ] Publicar o case no LinkedIn e no portfólio.

---

## 👤 Autor

Case desenvolvido como parte do **Checkpoint Nível 1 da Carreira de Arquitetura de Soluções**, com foco em raciocínio de negócio, trade-offs conscientes e documentação clara de decisões.

> *"Arquitetura é a arte de decidir o que não fazer agora — e documentar por quê."*
