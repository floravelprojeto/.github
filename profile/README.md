# 🌸 Florável

<p align="center">
  <img src="./docs/logo.png" alt="Logo Florável" height="68" />
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;
  <img src="./docs/logo-proa.png" alt="Logo Instituto PROA" height="68" />
</p>

<p align="center">
  <em>“Quando nasce um bebê, todos os olhares se voltam para ele. Mas quem olha para a mãe?”</em>

  Plataforma web e PWA de acolhimento perinatal e impacto corporativo ESG, desenvolvida no **Instituto PROA**.
</p>

<p align="center">
  <a href="https://www.floravel.com.br"><strong>🌐 Plataforma</strong></a> &nbsp;·&nbsp;
  <a href="https://mae.floravel.com.br"><strong>🤱 Espaço da Mãe</strong></a> &nbsp;·&nbsp;
  <a href="https://psicologo.floravel.com.br"><strong>🩺 Portal do Terapeuta</strong></a> &nbsp;·&nbsp;
  <a href="https://rh.floravel.com.br"><strong>🏢 Dashboard RH</strong></a> &nbsp;·&nbsp;
  <a href="https://linktr.ee/floraveloficial"><strong>🔗 Linktree</strong></a>
</p>

---

## 📑 Índice

1. [🌐 Sobre o Projeto](#-sobre-o-projeto)
2. [🧭 Missão, Visão e Valores](#-missão-visão-e-valores)
3. [💚 O Problema e os 3 Pilares](#-o-problema-e-os-3-pilares)
4. [🌐 Portais e Funcionalidades](#-portais-e-funcionalidades)
5. [⚙️ Arquitetura e Funcionamento](#️-arquitetura-e-funcionamento)
6. [🎨 Design System e Acessibilidade](#-design-system-e-acessibilidade)
7. [🛠️ Stack Tecnológica](#️-stack-tecnológica)
8. [☁️ Infraestrutura e Deploy](#️-infraestrutura-e-deploy)
9. [📁 Estrutura do Projeto](#-estrutura-do-projeto)
10. [🚀 Execução Local e Testes](#-execução-local-e-testes)
11. [👥 Equipe Florável](#-equipe-florável)
12. [🙏 Agradecimentos](#-agradecimentos)

---

## 🌸 Sobre o Projeto

O **Florável** é uma plataforma digital desenvolvida para oferecer acolhimento, acompanhamento emocional e suporte às mulheres durante a gestação e o pós-parto.

A proposta surgiu da percepção de que, durante esse período, grande parte da atenção é direcionada ao bebê, enquanto as necessidades emocionais e psicológicas da mãe acabam ficando em segundo plano.

Para enfrentar esse problema, desenvolvemos um ecossistema digital que conecta mães, psicólogos e empresas em diferentes ambientes, oferecendo ferramentas de acompanhamento, comunicação e suporte.

O projeto reúne aplicações web, Progressive Web Apps (PWA), uma API RESTful e infraestrutura em nuvem, formando uma solução integrada.

Desenvolvido em equipe durante a jornada no **Instituto PROA**, o Florável busca utilizar a tecnologia para tornar o cuidado emocional materno mais acessível, seguro e presente.

## 🧭 Missão, Visão e Valores

- **🎯 Missão:** Acolher gestantes e puérperas com escuta qualificada, ferramentas acessíveis e conexão segura com psicólogas verificadas pelo CRP.
- **🔭 Visão:** Tornar o cuidado emocional materno um padrão acessível no Brasil, unindo famílias, especialistas e empresas por meio de iniciativas de impacto social e ESG.
- **💚 Valores:** Acolhimento sem julgamentos, ética clínica e sigilo (CFP e LGPD), acessibilidade real e transparência.

---

## 💚 O Problema e os 3 Pilares

Na gestação e no puerpério, todos olham para o bebê, mas poucas pessoas direcionam a mesma atenção à mãe.

Durante a pesquisa e validação do projeto, identificamos dificuldades relacionadas à solidão, ao medo de julgamentos, à falta de acolhimento e às barreiras financeiras para conseguir acompanhamento psicológico.

No Instituto PROA, validamos essa necessidade por meio de:

- **👩🏾🍼 150 mães ouvidas:** relataram solidão, medo de julgamento e dificuldades de acesso ao suporte.
- **🧠 Psicólogos(as) entrevistados:** contribuíram para validar questões relacionadas ao sigilo ético, à atuação profissional e à triagem pela Escala de Edimburgo (EPDS).

### Os 3 pilares do Florável

**🌸 Acolher**

Oferecer um espaço seguro, com conteúdos confiáveis, canais de acolhimento e ferramentas de comunicação entre mães e empresas.

**🌿 Perceber**

Disponibilizar ferramentas de acompanhamento emocional, como diário, mapa de humor e triagem EPDS, com encaminhamento para os serviços adequados quando necessário.

**🤝 Conectar**

Aproximar mães, profissionais de psicologia e comunidades por meio de rodas de conversa, recursos de interação e conexão com psicólogas com registro profissional ativo.

---

## 🌐 Portais e Funcionalidades

O Florável é dividido em quatro ambientes principais, cada um desenvolvido para atender às necessidades de um público específico.

| Portal | Endereço | Descrição |
| :--- | :--- | :--- |
| 🌸 Landing e Autenticação | [www.floravel.com.br](https://www.floravel.com.br) | Apresentação da plataforma, login unificado, cadastro e recuperação de senha. |
| 🤱 Espaço da Mãe | [mae.floravel.com.br](https://mae.floravel.com.br) | Diário emocional, triagem EPDS, rodas de conversa, Clube de Flores e cartas ao RH. |
| 🩺 Portal do Terapeuta | [psicologo.floravel.com.br](https://psicologo.floravel.com.br) | Agenda, sala ao vivo e gerenciamento das mães atendidas. |
| 🏢 Dashboard RH | [rh.floravel.com.br](https://rh.floravel.com.br) | Licenças corporativas, cartas das mães e relatórios com proteção de privacidade. |

### 🤱 Espaço da Mãe

Ambiente desenvolvido para oferecer acolhimento e acompanhamento emocional durante a gestação e o pós-parto.

Principais recursos:

- Diário emocional.
- Mapa de humor.
- Triagem pela Escala de Edimburgo (EPDS).
- Rodas de conversa.
- Comunidade de apoio.
- Clube de Flores.
- Cartas direcionadas ao RH.

### 🩺 Portal do Terapeuta

Ambiente destinado aos profissionais de psicologia, facilitando o acompanhamento e a organização dos atendimentos.

Principais recursos:

- Gerenciamento de agenda.
- Visualização das mães atendidas.
- Sala de atendimento ao vivo.
- Identificação e validação profissional pelo CRP.

### 🏢 Dashboard RH

Ambiente corporativo desenvolvido para aproximar as empresas das necessidades das colaboradoras durante a maternidade.

Principais recursos:

- Gerenciamento de licenças corporativas.
- Recebimento de cartas das mães.
- Relatórios corporativos.
- Proteção de informações por meio de anonimização e K-Anonimato (K ≥ 5).

### 🌸 Landing Page e Autenticação

Porta de entrada da plataforma, responsável pela apresentação institucional e pelo acesso aos diferentes ambientes.

Principais recursos:

- Apresentação do projeto.
- Cadastro de usuários.
- Login unificado.
- Recuperação de senha.
- Redirecionamento para os ambientes correspondentes.

---

## ⚙️ Arquitetura e Funcionamento

O Florável foi desenvolvido utilizando uma arquitetura composta por aplicações independentes, que compartilham recursos e se comunicam com uma API centralizada.

O projeto utiliza React no desenvolvimento das interfaces e Java 21 com Spring Boot no back-end, responsável pela estrutura da API RESTful.

### Visão geral da arquitetura

```mermaid
flowchart TD
    U["Usuários da Plataforma"]

    U --> L["Landing e Autenticação"]

    L --> M["Espaço da Mãe (PWA)"]
    L --> P["Portal do Terapeuta"]
    L --> R["Dashboard RH"]

    M --> API["API RESTful"]
    P --> API
    R --> API
    L --> API

    API --> DB["Camada de Dados"]

    API --> AWS["Infraestrutura AWS"]
```

### Organização da arquitetura

- **Monorepo:** organização das quatro aplicações em um único repositório, utilizando npm Workspaces.
- **Aplicações independentes:** cada portal possui sua própria estrutura e responsabilidades.
- **Autenticação centralizada:** login unificado para os diferentes ambientes da plataforma.
- **API RESTful:** comunicação entre as aplicações e o back-end por meio de requisições HTTP.
- **Comunicação segura:** utilização de HTTPS e proxy reverso para integração entre os serviços.
- **Componentes compartilhados:** centralização de estilos e recursos utilizados pelos diferentes portais.

### Back-end e API

O back-end do Florável foi desenvolvido em **Java 21 com Spring Boot**, estruturando a comunicação entre os diferentes módulos da plataforma.

A API RESTful centraliza as operações necessárias para o funcionamento dos ambientes, permitindo que as aplicações consumam os recursos disponibilizados pelo servidor.

**Repositório do Back-end:**  
[floravel-backend-api](https://github.com/Daniellramos09/floravel-backend-api)

---

## 🎨 Design System e Acessibilidade

O projeto utiliza um Design System compartilhado entre os quatro portais, garantindo consistência visual e padronização dos componentes.

A camada visual está centralizada em:

`packages/shared/src/styles/floravel-ui.css`

### Paleta de cores

| Token | Hex | Uso |
| :--- | :--- | :--- |
| `--fl-canvas` | `#FCF7F9` | Fundo principal rosado suave |
| `--fl-paper` | `#FFFDFC` | Cards e modais |
| `--fl-linen` | `#F5ECE3` | Superfície quente secundária |
| `--fl-blush` | `#F4DDE5` | Destaques afetivos |
| `--fl-blush-deep` | `#E8A9BB` | Destaques secundários |
| `--fl-forest` | `#294D33` | Ações primárias e títulos |
| `--fl-forest-deep` | `#1F3A27` | Elementos de destaque |
| `--fl-ink` | `#2B2829` | Tipografia principal |
| `--fl-ink-soft` | `#5A5254` | Tipografia secundária |

### Tipografia e componentes

- **Fraunces:** utilizada nos títulos, trazendo uma identidade visual acolhedora.
- **DM Sans / Plus Jakarta Sans:** utilizadas em formulários, textos e elementos de interface.
- **Geometria:** controles com raio de 10px, cards de 14px e painéis de 18px.
- **Componentes compartilhados:** padronização de elementos visuais entre os portais.

### Acessibilidade

O Florável também considera recursos de acessibilidade para tornar a plataforma mais inclusiva:

- Ajuste de tamanho da fonte (A- / A+).
- Filtros para daltonismo.
- Guia de leitura.
- Recurso Ouvir Tela.
- Respeito à configuração `prefers-reduced-motion`.
- Aplicações PWA instaláveis.

---

## 🛠️ Stack Tecnológica

O desenvolvimento do Florável envolveu diferentes tecnologias para construir as interfaces, estruturar o back-end, realizar testes e disponibilizar a plataforma.

### Front-end

![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript_ES2023-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white)

- React 19
- JavaScript ES2023
- Vite
- Tailwind CSS
- Progressive Web Apps (PWA)

### Back-end

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)

- Java 21
- Spring Boot
- API RESTful

### Testes e Qualidade

![Vitest](https://img.shields.io/badge/Vitest-6E9F18?style=flat-square&logo=vitest&logoColor=white)
![Testing Library](https://img.shields.io/badge/Testing_Library-E33332?style=flat-square&logo=testinglibrary&logoColor=white)
![ESLint](https://img.shields.io/badge/ESLint-4B32C3?style=flat-square&logo=eslint&logoColor=white)

- Vitest
- Testing Library
- ESLint

### Cloud e Infraestrutura

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonaws&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)

- AWS EC2
- Vercel Edge
- Registro.br
- DNS e SSL

### Versionamento e Automação

![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

- Git
- GitHub
- GitHub Actions
- npm Workspaces
- Pre-Commit Anti-Segredos

---

## ☁️ Infraestrutura e Deploy

A plataforma foi organizada para disponibilizar seus diferentes ambientes de forma independente, mantendo a comunicação entre as aplicações e o back-end.

**Infraestrutura utilizada:**

- **Vercel Edge:** hospedagem e disponibilização das aplicações front-end.
- **AWS EC2:** infraestrutura em nuvem utilizada para hospedar a API do back-end.
- **Registro.br:** gerenciamento de domínio, DNS e SSL.
- **HTTPS:** comunicação segura entre os serviços.

A arquitetura também utiliza proxy reverso para encaminhar as requisições das aplicações ao back-end, evitando problemas de conteúdo misto (Mixed Content).

---

## 📁 Estrutura do Projeto

O repositório principal está organizado em um monorepo, reunindo as quatro aplicações e os recursos compartilhados.

```text
Floravel-Front/
│
├── apps/
│   ├── landing/          # Landing Page, Login, Cadastro e Recuperação
│   │
│   ├── mae/              # Espaço da Mãe (PWA)
│   │                     # Diário, EPDS, Comunidade e Cartas ao RH
│   │
│   ├── psicologo/        # Portal do Terapeuta (PWA)
│   │                     # Agenda, Sala ao Vivo e Mães Atendidas
│   │
│   └── rh/               # Dashboard Corporativo
│                         # Licenças, Cartas e Relatórios
│
├── packages/
│   └── shared/           # Recursos compartilhados
│       ├── appLinks.js   # Rotas e integração com a API
│       └── styles/       # Design System
│
├── docs/
│   ├── equipe/           # Fotos dos integrantes
│   └── ...
│
├── scripts/              # Automação de build e deploy
│
└── package.json          # Configurações do monorepo
```

O back-end possui um repositório independente:

[Florável Backend API](https://github.com/Daniellramos09/floravel-backend-api)

---

## 🚀 Execução Local e Testes

Para executar o projeto localmente, é necessário ter instalado:

- Node.js >= 20
- npm >= 10

### Instalação

Clone o repositório:

```bash
git clone URL_DO_REPOSITORIO
```

Entre na pasta do projeto:

```bash
cd Floravel-Front
```

Instale as dependências:

```bash
npm install
```

### Executando as aplicações

Cada portal possui seu próprio comando de execução:

```bash
npm run dev:landing
```

```bash
npm run dev:mae
```

```bash
npm run dev:psicologo
```

```bash
npm run dev:rh
```

### Endereços locais

| Aplicação | Endereço |
| :--- | :--- |
| Landing | `http://localhost:5173` |
| Espaço da Mãe | `http://localhost:5174` |
| Portal do Terapeuta | `http://localhost:5175` |
| Dashboard RH | `http://localhost:5176` |

### Build de produção

Para gerar a versão de produção das quatro aplicações:

```bash
npm run build:all
```

### Testes

Para executar a suíte de testes:

```bash
npm run test:all
```

---

## 👥 Equipe Florável

O Florável foi desenvolvido por uma equipe de oito integrantes durante a jornada no Instituto PROA.

<table align="center">
  <tr>
    <td align="center" width="200">
      <img src="./docs/equipe/daniel.jpg" width="115" height="115" alt="Daniel Expedito" /><br />
      <strong>Daniel Expedito</strong><br />
      <sub>Desenvolvedor / IA</sub><br />
      <a href="https://www.linkedin.com/in/daniel-expedito/">LinkedIn</a>
    </td>
    <td align="center" width="200">
      <img src="./docs/equipe/luiz.jpg" width="115" height="115" alt="Luiz Gonzaga" /><br />
      <strong>Luiz Gonzaga</strong><br />
      <sub>Desenvolvedor / UX & UI</sub><br />
      <a href="https://www.linkedin.com/in/luiz-filho-dev/">LinkedIn</a>
    </td>
    <td align="center" width="200">
      <img src="./docs/equipe/maria.jpg" width="115" height="115" alt="Maria Rene" /><br />
      <strong>Maria Rene</strong><br />
      <sub>Desenvolvedora</sub><br />
      <a href="https://www.linkedin.com/in/mariaborda">LinkedIn</a>
    </td>
    <td align="center" width="200">
      <img src="./docs/equipe/gabriela.jpg" width="115" height="115" alt="Gabriela Glicelio" /><br />
      <strong>Gabriela Glicelio</strong><br />
      <sub>Documentarista & Financeiro</sub><br />
      <a href="https://www.linkedin.com/in/gabriela-glicerio">LinkedIn</a>
    </td>
  </tr>
  <tr>
    <td align="center" width="200">
      <img src="./docs/equipe/adrielly.jpg" width="115" height="115" alt="Adrielly Soares" /><br />
      <strong>Adrielly Soares</strong><br />
      <sub>Product Owner (P.O.)</sub><br />
      <a href="https://www.linkedin.com/in/adrielly-soares/">LinkedIn</a>
    </td>
    <td align="center" width="200">
      <img src="./docs/equipe/gustavo.jpg" width="115" height="115" alt="Gustavo Kazuhiro" /><br />
      <strong>Gustavo Kazuhiro</strong><br />
      <sub>Desenvolvedor</sub><br />
      <a href="https://www.linkedin.com/in/gustavoaragaki">LinkedIn</a>
    </td>
    <td align="center" width="200">
      <img src="./docs/equipe/victor.png" width="115" height="115" alt="Victor" /><br />
      <strong>Victor</strong><br />
      <sub>Scrum Master</sub><br />
      <a href="https://www.linkedin.com/in/vitelasmarques/">LinkedIn</a>
    </td>
    <td align="center" width="200">
      <img src="./docs/equipe/gabriel.jpg" width="115" height="115" alt="Gabriel" /><br />
      <strong>Gabriel</strong><br />
      <sub>Desenvolvedor</sub><br />
      <a href="https://www.linkedin.com/in/gabrielazevedo02/">LinkedIn</a>
    </td>
  </tr>
</table>

---

## 🙏 Agradecimentos

Mais do que um projeto de tecnologia, o **Florável** marcou um dos momentos mais especiais da nossa trajetória no **Instituto PROA**.

### À Nossa Equipe e à Turma 5 (Equipe 5)

- **Aos 8 integrantes da Florável:** Daniel Expedito, Luiz Gonzaga, Maria Rene, Gabriela Glicelio, Adrielly Soares, Gustavo Kazuhiro, Victor e Gabriel. Obrigado por cada troca, pela dedicação e por acreditarem desde o primeiro dia que poderíamos desenvolver algo com um propósito real.
- **À Equipe 5 e à Turma 5 de Java:** gratidão a todos os colegas pelas trocas entre equipes, pelas dicas durante o desenvolvimento e por tornarem nossa jornada mais leve e acolhedora.

### Ao Corpo Docente

- **Gabriel Augusto** *(Professor da Turma 5 de Java)* — obrigado por cada ensinamento, paciência e orientação que nos ajudaram a evoluir como profissionais e pessoas.
- **Débora** — obrigado por acreditar no projeto, ajudar no pitch e viabilizar as aulas de AWS que levaram a Florável para a nuvem.
- **Aurora** *(Professora de Comunicação)* — obrigado pelo cuidado com nossos currículos e por nos ensinar a comunicar nossa história com verdade.
- **Cláudia** *(Professora de Projeto)* — obrigado pela condução humana e organizada durante toda a jornada até a entrega final no Demo Day.

<p align="center">
  <em>Levaremos o aprendizado e o orgulho de ter vivido essa jornada no Instituto PROA para toda a vida.</em> 🌸💚
</p>

---

<p align="center">
  **Florável — Para que nenhuma mãe floresça sozinha.**
</p>