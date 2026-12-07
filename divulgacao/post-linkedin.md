# Post para o LinkedIn

> Texto pronto para publicação. Ajuste o tom e as menções conforme seu perfil.

---

## Versão principal

**Título sugerido:** O problema não era o banco de dados. Era o isolamento. 🧩

---

Terminei o **Checkpoint Nível 1 da Carreira de Arquitetura de Soluções** e quero compartilhar o case que mais mudou minha forma de pensar arquitetura.

A empresa fictícia: **Hermex Log**, logística de médio porte para e-commerces.

Os sintomas chegavam de todos os lados:

📉 Comercial perdendo contratos porque o rastreamento "trava".
🐢 Relatórios levando mais de 40 segundos.
💥 Sistema caindo no meio do dia.
📞 Atendimento vendo status defasado enquanto o cliente espera na linha.
📋 E, no fluxo ponta a ponta, uma conferência de volumes feita com prancheta e caneta — atrasando a saída da rota em até 2 horas.

A proposta interna era tentadora: **migrar tudo para MongoDB e adotar microsserviços imediatamente.**

Eu fiz a pergunta que todo arquiteto deveria fazer antes de escolher tecnologia:

👉 **Qual é a causa fundamental por trás desses sintomas?**

A resposta não era "trocar o banco". Era:
• um único MySQL atendendo operação em tempo real e relatórios pesados ao mesmo tempo;
• ingestão síncrona que enfileirava os eventos dos motoristas sob carga;
• um monólito sem fronteiras, onde a falha de um módulo derrubava todos;
• zero observabilidade sobre filas e atrasos.

Ou seja: **o problema não era o MySQL. Era a ausência de isolamento entre cargas com perfis opostos.**

A decisão que documentei nos ADRs:

✅ Manter o MySQL transacional e isolar os relatórios em réplica de leitura dedicada.
✅ Adotar fila/mensageria para os eventos de rastreamento, com idempotência, retry e DLQ.
✅ Modularizar o monólito Java em etapas, aproveitando a equipe atual.
✅ Tratar a conferência no CD na sequência, com uma frente leve de baixo custo.

O que aprendi nesse processo:

1. **Negócio antes de tecnologia.** A alternativa mais "moderna" não era a mais adequada ao momento.
2. **Trade-off explícito é maturidade.** Aceitei consistência eventual de segundos em troca de absorção de picos — conscientemente.
3. **Requisito sem número é intenção.** "Funcionar sob falha" virou 99,5% de disponibilidade + 99% de sucesso em um cenário definido.
4. **Complexidade essencial ≠ acidental.** Conferir volumes é essencial; prancheta é acidental.
5. **IA como copiloto crítico.** Usei IA para contrariar minhas hipóteses, não para confirmá-las. Ela apontou riscos ocultos que viraram requisitos obrigatórios.

No repositório estão o mapa de problemas, o diagnóstico As Is, a tabela de trade-offs, os ADRs, os requisitos não funcionais mensuráveis e os diagramas C4 no Draw.io.

A maior lição: **arquitetura é decidir o que não fazer agora — e documentar por quê.**

Se você trabalha com arquitetura, qual foi o maior trade-off que você já precisou defender? 👇

#Alura #ArquiteturaDeSolucoes #SolutionsArchitecture #ChatGPT #ADRs #DrawIO #CarreiraEmTecnologia

---

## Versão curta (para quem prefere posts enxutos)

**O rastreamento travava. Os relatórios levavam 40s. O sistema caía ao meio-dia.**

O diagnóstico inicial da equipe: migrar tudo para MongoDB e virar microsserviços.

O diagnóstico real: **um único MySQL fazendo OLTP e OLAP ao mesmo tempo + ingestão síncrona + monólito sem fronteiras.**

No Checkpoint Nível 1 da Carreira de Arquitetura de Soluções, documentei a decisão de:

✅ isolar relatórios em réplica de leitura;
✅ adotar fila assíncrona no rastreamento (com idempotência e DLQ);
✅ modularizar o monólito Java em etapas, com a equipe atual;
✅ atacar a conferência manual do CD em seguida — eram 2h de atraso na saída.

Tudo com ADRs, trade-offs explícitos, requisitos mensuráveis e diagramas C4.

A lição: **a tecnologia mais moderna não é a resposta quando o problema é de desenho.**

Arquitetura é decidir o que não fazer agora — e documentar por quê. 🧩

#Alura #ArquiteturaDeSolucoes #SolutionsArchitecture #ChatGPT #ADRs #DrawIO #CarreiraEmTecnologia

---

## Dicas de publicação

- **Formato:** prefira o post com quebras de linha curtas (como acima) — melhora a leitura no mobile.
- **Imagem:** anexe um print do diagrama **To Be (página 2 — Componentes)** ou do **As Is com os gargalos**. Diagramas coloridos aumentam o alcance.
- **Primeiro comentário:** deixe o link do repositório no primeiro comentário para não perder alcance.
- **Melhor horário:** terça a quinta, entre 8h e 10h.
- **Engajamento:** responda aos comentários nas primeiras 2 horas.
- **Hashtags:** mantenha as 7 sugeridas; não exagere para não parecer spam.
