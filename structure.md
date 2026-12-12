cep/
├── AGENTS.md, README.md, .gitignore, .env.local
├── docs/                         # cópia do PDF e decisões técnicas
├── .github/workflows/ci.yml
├── frontend/                     # Angular + Tailwind
│   └── src/app/
│       ├── core/                 # auth, guards, interceptors, services, models
│       ├── shared/               # navbar, footer, teacher-card, rating-stars, subject-chip
│       ├── layout/               # public-layout, dashboard-layout
│       └── features/
│           ├── home/             # banner, como funciona, categorias, destaques, diferenciais
│           ├── find-teacher/     # listagem, pesquisa e filtros
│           ├── teacher-profile/  # perfil público + pedido de aula
│           ├── become-teacher/
│           ├── diagnostic/       # Diagnóstico Inteligente
│           ├── auth/             # login, registo
│           ├── student-area/     # perfil, minhas aulas, favoritos, pagamentos, avaliações
│           ├── teacher-area/     # perfil, agenda, alunos, ganhos, avaliações
│           ├── about/, contact/
│           └── legal/            # privacidade, termos
└── backend/                      # Node + Express + Mongoose
    ├── src/
    │   ├── config/               # env, db (Atlas), logger
    │   ├── middleware/           # auth, roles, validate, errorHandler
    │   ├── utils/
    │   ├── modules/              # um por funcionalidade
    │   │   ├── auth/ users/ teachers/ subjects/ lessons/
    │   │   └── reviews/ favorites/ payments/ diagnostics/ contact/
    │   │       (cada um: routes, controller, service, model, schema)
    │   ├── app.ts
    │   └── server.ts
    └── tests/