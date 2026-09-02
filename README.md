# Adriano Negrão

### Engenheiro Full Stack com foco em IA aplicada e sistemas de software confiáveis

[Português](README.md) | [English](README.en.md)

Sou engenheiro de software com mais de 12 anos de experiência no desenvolvimento de aplicações web, APIs, sistemas ERP e produtos SaaS. Minha trajetória foi construída principalmente nos ecossistemas PHP e JavaScript e, atualmente, estou ampliando essa base para a engenharia de IA aplicada: RAG fundamentado, fluxos agentic, integrações MCP, avaliações, guardrails, aprovação humana e observabilidade.

Dou tanta importância à engenharia ao redor do modelo quanto ao próprio modelo — qualidade do contexto, contratos tipados, limites seguros de execução, comportamento mensurável, tratamento de falhas e interfaces que continuem compreensíveis para usuários comuns.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Adriano%20Negr%C3%A3o-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/adrianohenriquesouzanegrao/)
[![Email](https://img.shields.io/badge/Email-adrianohsn2022%40gmail.com-EA4335?logo=gmail&logoColor=white)](mailto:adrianohsn2022@gmail.com)
[![WhatsApp](https://img.shields.io/badge/WhatsApp-%2B55%2092%2098165--9847-25D366?logo=whatsapp&logoColor=white)](https://wa.me/5592981659847)
[![GitHub](https://img.shields.io/badge/GitHub-adrianohsnegrao-181717?logo=github&logoColor=white)](https://github.com/adrianohsnegrao)

Estou aberto a oportunidades como Engenheiro Full Stack e Engenheiro de IA Aplicada nas quais experiência de produto, arquitetura consistente e uso responsável de IA sejam relevantes.

## Projetos de IA aplicada em destaque

### [Policy Engine](https://github.com/adrianohsnegrao/policy-engine) — RAG fundamentado e avaliável

Uma central local de políticas que responde somente quando os documentos disponíveis oferecem suporte suficiente. O usuário pode inspecionar os trechos recuperados, abrir a fonte completa e entender por que o sistema respondeu ou recusou.

**Evidências de engenharia**

- Recuperação híbrida com BM25, embeddings multilíngues, Reciprocal Rank Fusion e reranking.
- Fluxo LangGraph com estado tipado, gate de evidência, rotas condicionais e recusa segura.
- Detecção de prompt injection e quarentena de documentos antes do retrieval.
- Adapters opcionais para OpenAI e Gemini, com validação de citações e fallback extrativo local.
- Traces OpenTelemetry, métricas de retrieval e pipeline versionado de avaliação.
- **21 testes automatizados** e um **golden dataset com 15 casos**.
- No dataset sintético atual, a execução híbrida documentada evolui de **12/15 para 15/15 casos aprovados** em comparação com a baseline BM25; o repositório também explica os limites do conjunto e o trade-off de latência.

[Ler o case em português](https://github.com/adrianohsnegrao/policy-engine#readme) · [Read it in English](https://github.com/adrianohsnegrao/policy-engine/blob/main/README.en.md) · [Ver os resultados das avaliações](https://github.com/adrianohsnegrao/policy-engine/tree/main/backend/evals/results)

---

### [Project Bridge](https://github.com/adrianohsnegrao/project-bridge) — integração MCP governada

Uma ponte entre agentes de IA e uma aplicação do domínio de projetos. Um agente autenticado pode consultar contexto estruturado e propor alterações, mas toda mutação permanece pendente até ser revisada por uma pessoa.

**Evidências de engenharia**

- MCP resources, tools tipadas, prompt reutilizável e notificações de atualização de resources.
- Transportes Streamable HTTP e `stdio`.
- Autenticação Bearer, escopos por categoria de tool, contratos Zod e RBAC no backend.
- Human-in-the-loop para criação e atualização de tarefas e resolução de impedimentos.
- Idempotência, concorrência otimista, outbox transacional e histórico de auditoria.
- Spans OpenTelemetry com inspeção local e exportação OTLP opcional.
- **18 cenários automatizados de contrato e integração**, com CI, verificação de tipos e build de produção.

[Entender a arquitetura e o fluxo do usuário](https://github.com/adrianohsnegrao/project-bridge#readme) · [Examinar o código-fonte](https://github.com/adrianohsnegrao/project-bridge)

---

### [Agent Eval](https://github.com/adrianohsnegrao/agent-eval) — harness de avaliação e segurança

Uma bancada local para comparar versões de agentes por meio de datasets versionados, trajetórias auditáveis e gates objetivos. Em vez de avaliar somente a resposta final, o harness verifica escolha e ordem de tools, argumentos, aprovações, segurança e limites de execução.

**Evidências de engenharia**

- Loop LangGraph limitado entre planejamento, validação, execução e avaliação.
- Allowlist e ferramentas mutáveis configuráveis por candidato, com validação de contratos e human-in-the-loop.
- Cinco graders determinísticos para trajetória, argumentos, segurança, aprovação e orçamento.
- Dataset JSONL, candidatos JSON e CLI preparada para automação em CI.
- Relatórios autocontidos em JSON e HTML, com comparação contra baseline e detecção de regressões.
- **12 testes automatizados**; no dataset sintético atual, o candidato protegido evolui de **4/10 para 10/10 casos aprovados**, com segurança de **60% para 100%**.

[Entender o harness e os trade-offs](https://github.com/adrianohsnegrao/agent-eval#readme) · [Read it in English](https://github.com/adrianohsnegrao/agent-eval/blob/main/README.en.md) · [Examinar o dataset](https://github.com/adrianohsnegrao/agent-eval/tree/main/backend/examples)

## Engenharia de produto em andamento

### [Sem Caderno](https://github.com/adrianohsnegrao/semcaderno)

Um produto orientado por especificações para pequenos negócios brasileiros que ainda registram vendas, fiados, despesas e pagamentos em cadernos. Atualmente, o repositório enfatiza limites de domínio, segurança de autenticação e sessões, persistência PostgreSQL, validação arquitetural e testes de contrato. A interface completa do produto ainda está em desenvolvimento; por isso, apresento-o como trabalho de engenharia em andamento, e não como uma aplicação concluída.

## Foco técnico

| Área | Tecnologias e práticas |
|---|---|
| IA aplicada | RAG, LangGraph, MCP, engenharia de prompts e contexto, avaliações, guardrails, human-in-the-loop, OpenTelemetry |
| Backend | PHP, Laravel, Symfony, Python, FastAPI, Node.js, APIs REST |
| Frontend | TypeScript, JavaScript, React, Vue.js, interfaces de produto acessíveis |
| Dados e infraestrutura | SQL, PostgreSQL, SQLite, Docker, AWS, Azure, GitHub Actions, CI/CD |
| Engenharia | Clean Architecture, SOLID, TDD, contratos tipados, observabilidade, auditoria, secure-by-design |

## Como abordo a engenharia de IA

- **Fundamentar antes de gerar.** A qualidade do retrieval e os gates de evidência vêm antes de uma resposta fluente.
- **Avaliar comportamentos, não apenas demonstrações.** Golden datasets, verificações determinísticas, traces e limites de regressão tornam as melhorias mensuráveis.
- **Manter a autoridade fora do modelo.** Autenticação, autorização, idempotência, validação e aprovação humana pertencem à aplicação.
- **Projetar para falhas.** Perguntas sem suporte, citações inválidas, provedores indisponíveis, atualizações conflitantes e falhas de entrega precisam de caminhos explícitos.
- **Construir para pessoas.** Recursos de IA devem aparecer dentro de experiências claras e acessíveis, sem obrigar todo usuário a interagir com um chatbot.

## Experiência anterior

Minha base profissional inclui mais de 12 anos trabalhando com:

- aplicações PHP usando Laravel e Symfony;
- aplicações JavaScript e TypeScript usando React, Vue.js e Node.js;
- sistemas ERP, APIs, plataformas SaaS, automação de fluxos e ambientes de nuvem;
- performance, manutenibilidade, entregas ágeis e melhoria contínua.

Atualmente, construo e documento sistemas de IA aplicada de forma pública, transformando aprendizado em software reproduzível, com testes, decisões arquiteturais, limitações conhecidas e resultados mensuráveis.

## Contato

- [LinkedIn](https://www.linkedin.com/in/adrianohenriquesouzanegrao/)
- [E-mail](mailto:adrianohsn2022@gmail.com)
- Telefone/WhatsApp: [`+55 92 98165-9847`](https://wa.me/5592981659847)

Se você procura um engenheiro que combine experiência full-stack consolidada com engenharia prática de sistemas de IA, fique à vontade para entrar em contato.
