# Conecta Mais - Projeto Integrador PROA

Plataforma web desenvolvida por jovens no **Instituto PROA** para conectar habilidades cotidianas e tempo livre no contraturno a oportunidades reais de renda extra, de forma **100% gratuita para estudantes**.

- **Site no Ar (Vercel):** [https://conecta-mais-three.vercel.app](https://conecta-mais-three.vercel.app)
- **Protótipo Oficial no Figma:** [Conecta Mais (Telas Desktop)](https://www.figma.com/design/Fk9t2TqetfQP7emQocf9vF/Prototipo-PROA)

---

## Estrutura de Pastas do Projeto

```text
projeto-integrador/
├── index.html          # Página Inicial pública (vitrine de oportunidades)
├── assets/
│   ├── favicon.png           # Ícone oficial da aba do navegador
│   ├── logo-conecta-mais.png # Logo oficial (C com cursor de clique)
│   └── logos/                # Logos oficiais em SVG dos 8 parceiros
├── pages/
│   ├── login.html      # Tela de Login (E-mail/Senha e Google)
│   ├── cadastro.html   # Cadastro gratuito em 4 etapas com LGPD
│   └── painel.html     # Área Logada (Início, Oportunidades, Detalhes, Favoritos, Chat, Simulador e Perfil)
├── css/
│   ├── home.css        # Estilos da página inicial
│   ├── auth.css        # Estilos das páginas de Login e Cadastro
│   └── painel.css      # Estilos da área logada
├── js/
│   ├── firebase-config.js   # Configuração do Firebase via variáveis de ambiente
│   ├── firebase-service.js  # Autenticação (E-mail/Senha e Google) e Cloud Firestore
│   ├── dados.js             # Dados iniciais e fallback local em localStorage
│   ├── home.js              # Busca, prévia de Match, simulador e FAQ da Home
│   ├── login.js             # Login via Firebase Auth e recuperação de senha
│   ├── cadastro.js          # Cadastro em 4 etapas com validação e força de senha
│   ├── painel.js            # Cálculo de Match %, filtros, detalhes, chat e perfil
│   └── acessibilidade.js    # VLibras, Modo Alto Contraste e ajuste de fonte (A- / A+)
├── scripts/
│   └── gerar-env.js         # Gera js/firebase-env.js a partir do .env / Vercel
├── firestore.rules          # Regras de segurança e privacidade LGPD do Cloud Firestore
├── .env.example             # Modelo das variáveis de ambiente do Firebase
├── vercel.json              # Configuração de build automático na Vercel
├── .gitignore               # Arquivos ignorados pelo Git (.env, node_modules, etc.)
└── README.md                # Documentação do repositório
```

---

## Como Executar o Projeto

1. Clone ou baixe este repositório.
2. Copie `.env.example` para `.env`, preencha suas chaves do Firebase e rode `node scripts/gerar-env.js` (ou abra direto sem `.env` para usar o Modo Demonstração Local).
3. Abra `index.html` no navegador ou usando a extensão **Live Server** no VS Code.

---

## Tecnologias e Metodologia

- **Front-End:** HTML5, CSS3 (Flexbox e CSS Grid) e JavaScript puro (Vanilla JS).
- **Design UX/UI:** Figma (fonte **Inter**, paleta Azul Marinho/Royal, Verde Esmeralda e Âmbar).
- **Metodologia:** Scrum (*Sprints, Product Backlog, Planning, Daily, Review e Retrospective*).
- **Acessibilidade (WCAG 2.1):** Widget oficial **VLibras**, ajuste de tamanho de fonte (`A-` / `A+`), foco visível por teclado e **Modo Alto Contraste**.
- **Banco de Dados e Autenticação:** **Firebase SDK v10** (*Firebase Authentication* com E-mail/Senha e Google + *Cloud Firestore* com regras `firestore.rules`), com chaves protegidas por `.env` / Environment Variables da Vercel.

---

## Alinhamento às ODS da ONU

- **ODS 8 - Trabalho Decente e Crescimento Econômico:** Geração de renda flexível e transparente para jovens estudantes.
- **ODS 1 - Erradicação da Pobreza:** Renda complementar real no contraturno dos estudos.
- **ODS 4 - Educação de Qualidade:** Respeita horários escolares/universitários e capacita via microtutoriais práticos.
- **ODS 10 - Redução das Desigualdades:** Oportunidades por mérito prático, considerando o dispositivo e acesso do estudante.

---

## Identidade Visual e Sustentabilidade

- **Identidade Visual:** Tipografia **Inter**, símbolo oficial do **"C" com cursor de clique** (conexão digital e ação), **Azul Marinho (`#021130`) / Azul Royal (`#2563EB`)**, **Verde Esmeralda (`#10B981`)** e **Âmbar (`#FBBF24`)**.
- **Modelo de Monetização:** **100% gratuito para o jovem estudante**; receita B2B via destaque de vagas, planos para empresas/comércios e parcerias ESG.

---

© 2026 **Conecta Mais** • Conectando pessoas a novas oportunidades.
