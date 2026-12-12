# AGENTS.md — CEP (Conecta Educação e Professores)

Plataforma educacional angolana que liga alunos a professores (aulas presenciais e online). Este ficheiro é a fonte de verdade para agentes de IA. Referência funcional: `docs/estrutura-website.pdf`. Estamos no **MVP**.

## Stack
- Frontend: Angular (standalone components, signals), Tailwind CSS, TypeScript estrito.
- Backend: Node.js + Express, TypeScript, Mongoose.
- Base de dados: MongoDB Atlas.
- Validação: Zod. Autenticação: JWT (armazenado no localstorage), senhas com bcrypt.
- Testes: Vitest/Jest + Supertest (backend), Jasmine/Karma ou Jest (frontend).

## Estrutura
- `frontend/src/app/core/`: auth, guards, interceptors, services, models.
- `frontend/src/app/shared/`: componentes reutilizáveis (navbar, footer, teacher-card, rating-stars, subject-chip).
- `frontend/src/app/layout/`: public-layout e dashboard-layout.
- `frontend/src/app/features/<funcionalidade>/`: home, find-teacher, teacher-profile, become-teacher, diagnostic, auth, student-area, teacher-area, about, contact, legal.
- `backend/src/config/`: env, ligação ao Atlas, logger.
- `backend/src/middleware/`: auth, roles, validate, errorHandler.
- `backend/src/modules/<modulo>/`: auth, users, teachers, subjects, lessons, reviews, favorites, payments, diagnostics, contact. Cada módulo tem `.routes.ts`, `.controller.ts`, `.service.ts`, `.model.ts`, `.schema.ts`.
- `backend/tests/`: testes da API.

Antes de criar algo novo, procure um módulo ou componente parecido e copie o padrão.

## Comandos
- Instalar: `npm install` (na raiz, usa workspaces).
- Backend em dev: `npm run dev -w backend`. Frontend em dev: `npm start -w frontend`.
- Verificação completa: `npm run check` (typecheck + lint + testes). **Rode sempre antes de dar uma tarefa por concluída.**
- Lint/format: `npm run lint`, `npm run format`.

## Regras do backend
- Camadas: routes → controller → service → model. O controller só trata HTTP; a lógica fica no service; só o service acede ao model.
- Valide toda entrada com Zod (middleware `validate`). Nunca confie no cliente.
- Respostas de sucesso: `{ data, meta? }`. Erros: `{ error: { code, message, details? } }` com o status HTTP correto.
- Erros passam pelo `errorHandler` central. Não use `console.log`; use o logger.
- Perfis (roles): `student`, `teacher`, `admin`. Proteja rotas com os middlewares `auth` e `roles`. Um utilizador só acede aos seus próprios dados, salvo admin.
- Nunca devolva `passwordHash` nem tokens em respostas.
- Toda a configuração vem de variáveis de ambiente (`config/env.ts`, validado com Zod). Atualize `.env.example` ao criar variáveis novas.
- Crie índices no Mongoose para campos pesquisados (disciplina, nível, cidade, preço, avaliação).

## Modelos principais (MongoDB)
- `User`: name, email (único), passwordHash, role, phone, avatarUrl, createdAt.
- `TeacherProfile`: user, bio, subjects[], levels[], modalities (`online`/`presencial`), city, pricePerHour, availability[], verificationStatus (`pending`/`verified`/`rejected`), ratingAverage, ratingCount.
- `Subject`: name, slug, category.
- `LessonRequest`: student, teacher, subject, modality, scheduledAt, status (`requested`/`accepted`/`declined`/`completed`/`cancelled`), notes.
- `Review`: lesson, student, teacher, rating (1–5), comment. Só pode avaliar quem teve a aula `completed`; uma avaliação por aula.
- `Favorite`: student, teacher.
- `Payment`: lesson, student, teacher, amount, currency (`AOA`), method (`multicaixa_express`/`unitel_money`/`afrimoney`), status (`pending`/`paid`/`failed`/`refunded`), simulated (sempre `true`), reference, createdAt.
- `DiagnosticSession`: student, level, difficultSubjects[], goal, availability[], recommendedTeachers[].

## Pagamentos (SIMULADOS)
- **Não existe integração real** com Multicaixa Express, Unitel Money nem Afrimoney. Não instale SDKs de pagamento, não peça chaves de API e não faça chamadas a serviços externos de pagamento.
- O módulo `payments` expõe um provedor simulado atrás de uma interface (`PaymentProvider`), para que uma integração real possa substituí-lo no futuro sem mexer no resto.
- Fluxo simulado: o aluno escolhe um método → o backend cria um `Payment` com `simulated: true` e `status: pending` → após um pequeno atraso, o provedor simulado marca como `paid` (ou `failed` num cenário de teste) e gera uma `reference` fictícia.
- A interface deve mostrar de forma clara que é um pagamento de demonstração ("Pagamento simulado"). Nunca recolha números de cartão ou dados bancários reais.
- "Ganhos" do professor e "Histórico de pagamentos" do aluno leem dos registos `Payment` simulados.

## Diagnóstico Inteligente (MVP)
- Questionário: nível/classe, disciplinas com dificuldade, objetivo (reforço, exames, melhorar notas, outro), horários disponíveis.
- Recomendação por pontuação simples e explicável: correspondência de disciplina, nível, disponibilidade, modalidade, avaliação e preço. Só professores `verified`. Devolva a lista ordenada com a pontuação. Não use IA externa por enquanto.

## Regras do frontend
- Mobile-first e responsivo, com Tailwind. Evite CSS próprio salvo necessidade.
- Componentes standalone, lazy loading por feature, `OnPush` quando possível.
- Chamadas HTTP só em services (`core/services` ou na própria feature), nunca dentro de componentes.
- Rotas de área reservada protegidas por guards (`student`, `teacher`).
- Textos da interface em português de Angola (ex.: "Encontrar Professor", "Tornar-se Professor", "Criar Conta"). Moeda: Kwanza (AOA).
- Menu público: Início, Encontrar Professor, Tornar-se Professor, Sobre Nós, Contactos. Ações: Entrar e Criar Conta.
- Cartão de professor: foto, nome, disciplina, avaliação, preço por hora e botão "Ver Perfil".

## Âmbito do MVP
Prioridade: registo e autenticação, listagem e pesquisa de professores, perfis, pedidos de aula, verificação de professores (feita por admin), avaliações, pagamento simulado, Diagnóstico Inteligente simples.
Fora de âmbito: aplicação móvel, pagamentos reais, chat em tempo real, IA avançada. Não implemente nada disto sem pedido explícito.

## Convenções
- TypeScript estrito, sem `any`. Nomes de código em inglês; textos para o utilizador em português.
- Ficheiros em kebab-case, classes em PascalCase, variáveis em camelCase.
- Commits pequenos, no formato Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`, `test:`). Uma tarefa por branch.
- Todo código novo de lógica tem teste. Corrigir um bug começa por um teste que o reproduz.

## Nunca faça
- Ler, alterar ou fazer commit de `.env` ou de qualquer segredo.
- Apagar ou alterar dados no Atlas de produção; use sempre a base de dados de desenvolvimento ou de testes.
- Adicionar dependências sem justificar no resumo da tarefa.
- Desativar lint, testes ou verificação de tipos para "fazer passar".
- Refatorações grandes não pedidas.

## Ao terminar uma tarefa
1. Rode `npm run check` e corrija o que falhar.
2. Resuma o que mudou, que ficheiros tocou e o que ficou por fazer.
3. Se algo no pedido for ambíguo e mudar o resultado, pergunte antes de implementar.