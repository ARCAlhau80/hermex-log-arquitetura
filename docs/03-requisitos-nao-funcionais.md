# 03 — Requisitos Não Funcionais

> **Case:** Hermex Log — Arquitetura de Soluções (Checkpoint Nível 1)
> **Etapa:** Especificação de requisitos não funcionais
> **Objetivo da etapa:** transformar intenções vagas ("funcionar mesmo quando relatórios estiverem fora" e "saber em menos de 5 minutos se algo está errado") em requisitos **mensuráveis, verificáveis e priorizados pelo impacto no negócio**.

---

## 1. Refinamento com IA

### 1.1 Versões vagas originais

| # | Versão vaga |
| --- | --- |
| V1 | "O rastreamento precisa **funcionar mesmo quando os relatórios estiverem fora**." |
| V2 | "Precisamos **saber em menos de 5 minutos** se algo está errado." |

Essas frases comunicam a intenção, mas não permitem responder a perguntas essenciais: **funcionar com qual disponibilidade?**, **para qual percentual de requisições?**, **em qual cenário?**, **medido como?**

### 1.2 Prompt utilizado

```text
Atue como engenheiro(a) de requisitos e SRE. Recebi dois requisitos não funcionais vagos:

1) "O rastreamento precisa funcionar mesmo quando os relatórios estiverem fora."
2) "Precisamos saber em menos de 5 minutos se algo está errado."

Contexto: plataforma logística, rastreamento é o serviço crítico de receita, relatórios
consomem o banco transacional, e alertas atuais são reativos (cliente reclama).

Transforme cada um em um requisito mensurável contendo: número, cenário e critério de
verificação. Aponte o que está ambíguo, quais métricas usar e como testar de forma
controlada. Depois indique o impacto no negócio de cada requisito.
Não invente números sem justificar; se sugerir um número, explique a lógica e o risco.
```

### 1.3 Melhorias aplicadas após a crítica da IA

| Antes (vago) | Depois (mensurável) | O que a IA ajudou a explicitar |
| --- | --- | --- |
| "Funcionar quando relatórios estiverem fora" | Disponibilidade ≥ **99,5%** e sucesso ≥ **99%** nas atualizações/consultas de rastreamento **durante indisponibilidade ou sobrecarga severa do módulo de relatórios em horário comercial de pico**. | O cenário de falha (relatórios) e a métrica dupla (disponibilidade + taxa de sucesso) — não bastava "estar de pé", precisava **atender**. |
| "Saber em menos de 5 minutos" | Alerta acionável com **p95 < 5 min** após o início de falha crítica, represamento de fila ou degradação severa de latência, **em produção**. | A métrica correta é **p95**, não média; o alerta precisa ser **acionável**, não apenas um aviso; e a medição é **tempo até o alerta**, não até a correção. |
| (implícito) "relatórios rápidos" | Relatórios gerenciais **< 5s em carga normal**. | Separar "carga normal" de "pico" evita SLA irreal e permite verificação justa. |

> **Decisão de transparência:** 99,5% (≈ **3h39min de indisponibilidade/mês**) foi escolhido como meta realista para o estágio atual da Hermex Log. Prometer 99,9% sem redundância, equipe 24×7 e orçamento dedicado seria irresponsável. O número pode evoluir após a estabilização.

---

## 2. Especificação mensurável

### RNF-01 — Resiliência do rastreamento

| Campo | Definição |
| --- | --- |
| **ID** | RNF-01 |
| **Categoria** | Resiliência / Disponibilidade |
| **Requisito** | O rastreamento deve continuar disponível e funcional mesmo quando o módulo de relatórios estiver indisponível ou sob sobrecarga severa. |
| **Número** | Disponibilidade **≥ 99,5%** ao mês **e** taxa de sucesso **≥ 99%** nas atualizações e consultas de rastreamento. |
| **Cenário** | Horário comercial de pico, com o módulo de relatórios indisponível ou executando carga analítica severa (relatórios históricos concorrentes). |
| **Critério de verificação** | (1) Teste de **injeção de falha**: derrubar/sobrecarregar o módulo de relatórios e medir rastreamento; (2) teste de **carga** no pico simulado; (3) métricas de produção (SLI de disponibilidade e taxa de sucesso por endpoint). Aprovação somente se **ambos** os números forem atingidos no mesmo cenário. |
| **Como medir** | Requisições bem-sucedidas ÷ requisições totais por janela de 1 min; uptime mensal ponderado por tráfego. |
| **Impacto no negócio** | **Obrigatório** — protege receita e retenção de contratos. |

### RNF-02 — Observabilidade e detecção de incidentes

| Campo | Definição |
| --- | --- |
| **ID** | RNF-02 |
| **Categoria** | Observabilidade / Detecção |
| **Requisito** | Falhas críticas, represamento de fila e degradação severa de latência devem gerar **alerta acionável** em tempo hábil, sem depender de reclamação do cliente. |
| **Número** | Alerta disparado em **menos de 5 minutos** após o início do incidente, com **p95 < 5 min**. |
| **Cenário** | Produção, incidente simulado ou real que afete rastreamento, fila ou banco (ex.: fila crescendo acima do limite, latência p95 acima do limiar, falha de health check). |
| **Critério de verificação** | **Simulação controlada de incidente** (ex.: pausar consumidor, injetar latência, derrubar réplica) medindo o tempo entre o início do evento e o disparo do alerta no canal de plantão. Repetir N vezes e validar o **p95**. |
| **Como medir** | `timestamp_alerta − timestamp_início_incidente`, agregado por percentil; validar também que o alerta contém **serviço, sintoma, severidade e link de runbook**. |
| **Impacto no negócio** | **Obrigatório** — reduz o tempo de exposição e protege a imagem e a operação. |

### RNF-03 — Desempenho de relatórios (importante)

| Campo | Definição |
| --- | --- |
| **ID** | RNF-03 |
| **Categoria** | Desempenho |
| **Requisito** | Relatórios gerenciais devem responder em tempo compatível com a produtividade operacional, sem competir com o rastreamento. |
| **Número** | Tempo de geração **< 5 segundos** em **carga normal**. |
| **Cenário** | Carga normal (fora de pico), relatórios padrão do catálogo gerencial. |
| **Critério de verificação** | Medição p95 em ambiente de homologação com volume representativo + monitoramento contínuo em produção. |
| **Impacto no negócio** | **Importante** — melhora a gestão, mas não é bloqueante como RNF-01/02. |

### RNF-04 — Consistência do status de rastreamento (suporte ao RNF-01)

| Campo | Definição |
| --- | --- |
| **ID** | RNF-04 |
| **Categoria** | Consistência / Experiência |
| **Requisito** | O status exibido no atendimento deve refletir a atualização do motorista em janela previsível, mesmo sob picos. |
| **Número** | Defasagem **p95 ≤ 60 segundos** entre gravação do evento e disponibilidade para leitura no atendimento; **0 eventos perdidos** (todo evento aceito é processado ou vai para DLQ com alerta). |
| **Cenário** | Pico de expedição, com fila acima do normal. |
| **Critério de verificação** | Teste de carga com eventos carimbados (envio × gravação × leitura) + verificação de contagem (produzidos = consumidos + DLQ). |
| **Impacto no negócio** | **Obrigatório na prática** — é a base do RNF-01 e da confiança do atendimento. |

---

## 3. Classificação por impacto no negócio

| Classificação | Requisitos | Justificativa |
| --- | --- | --- |
| 🔴 **Obrigatório** | **RNF-01** (resiliência do rastreamento) e **RNF-02** (observabilidade/detecção) — com **RNF-04** como suporte direto. | Impacto direto em **retenção de contratos, operação contínua e imagem**. Falhar aqui significa perder receita e confiança. |
| 🟡 **Importante** | **RNF-03** — relatórios gerenciais < 5s em carga normal. | Produtividade operacional; relevante, mas não bloqueia a operação crítica. |
| 🟢 **Desejável** | Dashboards históricos customizados avançados. | Agrega valor analítico, sem impacto imediato em receita ou estabilidade. |

---

## 4. Plano de verificação

| Requisito | Método | Frequência | Responsável |
| --- | --- | --- | --- |
| RNF-01 | Teste de injeção de falha + teste de carga + SLI em produção | Antes do go-live e trimestral | Arquitetura + Operações |
| RNF-02 | Simulação controlada de incidente (game day) | Antes do go-live e semestral | SRE/Operações |
| RNF-03 | Benchmark p95 em homologação + monitoramento | A cada release relevante | Engenharia |
| RNF-04 | Teste de carga com eventos carimbados + conferência de contagem | Antes do go-live e mensal | Engenharia |

### 4.1 Salvaguardas obrigatórias (derivadas da crítica da IA)

- **Monitorar lag de replicação** — se ultrapassar o limiar, alertar e considerar fallback de leitura.
- **Idempotência** — eventos duplicados não podem gerar status incorreto.
- **Retry com backoff + DLQ** — nenhum evento aceito pode ser silenciosamente descartado.
- **Alerta acionável** — com serviço, sintoma, severidade e runbook; alerta sem ação é ruído.
- **Orçamento de erro explícito** — consumir o erro permitido de 0,5% de forma consciente, não por acidente.

---

## 5. Conclusões da etapa

- Requisitos vagos foram convertidos em **números, cenários e critérios de verificação**.
- A priorização separa o que **protege a receita** (RNF-01/02) do que **melhora a gestão** (RNF-03).
- Cada requisito tem **método de teste** e **salvaguarda** associados, evitando promessas vazias.
- Os números são **honestos para o estágio atual** e podem evoluir com maturidade operacional.

**Próxima etapa:** [`04-comunicacao-executiva-e-fluxo-ponta-a-ponta.md`](./04-comunicacao-executiva-e-fluxo-ponta-a-ponta.md) — tradução para a diretoria e análise do fluxo de valor.
