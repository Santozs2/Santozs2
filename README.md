<div align="center">

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:022c22,50:065f46,100:10b981&height=230&section=header&text=Sempre%20aprendendo.&fontSize=58&fontColor=ecfdf5&fontAlignY=40&desc=Luis%20Nogueira%20%C2%B7%20aprendiz%20em%20tempo%20integral&descSize=18&descAlignY=62&animation=twinkling" width="100%" alt="Sempre aprendendo — Luis Nogueira"/>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3200&pause=900&color=10B981&center=true&vCenter=true&width=640&lines=%3E+git+commit+-m+%22aprendi+algo+novo+hoje%22;%3E+while+(vivo)+%7B+aprender()%3B+construir()%3B+%7D;%3E+erro+%3D+aula+gr%C3%A1tis;%3E+n%C3%ADveis+n%C3%A3o+se+alcan%C3%A7am%2C+se+constroem" alt="Typing SVG"/>
</a>

<br/>

[![Portfólio](https://img.shields.io/badge/portfólio-022c22?style=for-the-badge&logo=vercel&logoColor=10b981)](https://nogueiraweb.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/linkedin-022c22?style=for-the-badge&logo=linkedin&logoColor=10b981)](https://www.linkedin.com/in/luis-antonio-dos-santos-nogueira-52980634b/)
[![E-mail](https://img.shields.io/badge/e--mail-022c22?style=for-the-badge&logo=gmail&logoColor=10b981)](mailto:luis.senaie@gmail.com)

<img src="https://komarev.com/ghpvc/?username=Santozs2&label=curiosos%20que%20passaram%20por%20aqui&color=10b981&style=flat-square" alt="Visitas"/>

</div>

<br/>

```diff
+ Oi! Eu sou o Luis Antonio dos Santos Nogueira — o Nogueira.
+ Estudo Desenvolvimento de Sistemas no SENAI-SP, em São José do Rio Preto.
+ Não sou "quem já sabe". Sou quem não para de aprender.
- Ainda não sei tudo.
+ Mas amanhã vou saber um pouco mais do que hoje.
```

---

## 🌱 Meu manifesto

> Eu não escolho tecnologias para colecionar badges. Escolho problemas que ainda não sei resolver
> — e aprendo o que for preciso para resolvê-los.

Comecei com HTML em 2025. Um ano depois, tinha um TCC **em produção no Azure com mais de 200 testes**
e um **agente de IA** que lê PDFs e monta orçamentos sozinho. Nada disso estava no meu currículo
quando comecei — **cada projeto foi uma desculpa para aprender algo que eu ainda não sabia.**

<table>
<tr>
<td width="33%" valign="top">

### 🔍 Curiosidade
Pergunto *"como isso funciona por dentro?"* até chegar no código.

</td>
<td width="33%" valign="top">

### 🛠️ Prática
Aprendo construindo. Tutorial ensina a sintaxe; projeto ensina a pensar.

</td>
<td width="33%" valign="top">

### 🔁 Constância
Um pouco todo dia vale mais do que muito de vez em quando.

</td>
</tr>
</table>

---

## 🔄 Meu ciclo de aprendizado

```mermaid
flowchart LR
    A([🤔 Curiosidade]) --> B[📖 Estudo o básico]
    B --> C[🛠️ Construo algo real]
    C --> D{💥 Quebrou?}
    D -- sim --> E[🔍 Investigo e entendo o porquê]
    E --> C
    D -- não --> F[🧪 Escrevo testes]
    F --> G[♻️ Refatoro]
    G --> H[🗣️ Explico para alguém]
    H --> A
```

---

## 📓 O que cada projeto me ensinou

> Mais do que *o que eu construí*, é *o que eu aprendi construindo*.

<details open>
<summary><b>🎓 EducMatch — o projeto que mudou meu jeito de pensar</b></summary>

<a href="https://github.com/Santozs2/educmatch/actions/workflows/test.yml"><img src="https://github.com/Santozs2/educmatch/actions/workflows/test.yml/badge.svg" alt="testes"/></a>
<a href="https://github.com/Santozs2/educmatch/actions/workflows/deploy.yml"><img src="https://github.com/Santozs2/educmatch/actions/workflows/deploy.yml/badge.svg" alt="deploy"/></a>
<img src="https://img.shields.io/badge/em%20produção-Azure-10b981?style=flat-square&logo=microsoftazure&logoColor=white"/>

**O que é:** o aluno responde 10 perguntas e recebe os 5 cursos do SENAI que mais combinam com ele — e o porquê.
É meu **TCC, em grupo de 4**, usado de verdade pelo SENAI São José do Rio Preto.

| 🧩 O desafio | 📚 O que eu aprendi |
|---|---|
| Recomendar cursos de forma justa e explicável | **Similaridade de cosseno** e álgebra linear aplicada |
| Explicar o resultado para um adolescente | Integrar **IA** como camada opcional, sem depender dela |
| Não quebrar o que já funcionava | Escrever **+200 testes** e rodar **CI no GitHub Actions** |
| Colocar no ar de verdade | **Deploy contínuo** no Azure App Service |
| Coordenar 4 pessoas | Ser **Scrum Master**, proteger branches e revisar código |

`Python` `Django` `MySQL` `Azure` `GitHub Actions` · [🌐 site no ar](https://educmatch-7249.azurewebsites.net) · [📂 repositório](https://github.com/Santozs2/educmatch)

</details>

<details open>
<summary><b>🤖 Digimax — aprendendo a trabalhar com IA (e a não confiar cegamente nela)</b></summary>

**O que é:** atendimento de WhatsApp com IA para uma gráfica. O cliente manda o PDF, recebe orçamento e faz o pedido;
a loja acompanha tudo numa fila de impressão.

| 🧩 O desafio | 📚 O que eu aprendi |
|---|---|
| Fazer a IA executar ações reais | **Agentes com Claude e *tool use*** |
| A IA pode "inventar" um preço | Regra de ouro: **a IA conversa, o servidor calcula** — todo valor é recalculado no back-end |
| Entradas imprevisíveis do modelo | Validação de dados com **Zod** |
| Contar páginas e gerar currículo | Manipular PDFs com **pdf-lib** |
| IA custa dinheiro | Medir o **custo por conversa** e usar menu fixo onde a IA não é necessária |

`Node.js` `TypeScript` `Express` `Claude API` `Zod` · [📂 repositório](https://github.com/Santozs2/digimax-chatbot)

</details>

<details open>
<summary><b>📦 ReturnOps — aprendendo a pensar como produto</b></summary>

**O que é:** controle de devoluções de marketplaces, focado em recuperar dinheiro em disputas antes do prazo.

| 🧩 O desafio | 📚 O que eu aprendi |
|---|---|
| Receber pacotes rápido no balcão | Ler **código de barras** pela câmera ou leitor USB |
| Funcionar sem servidor | Persistência no navegador com **IndexedDB** |
| Mostrar o que importa primeiro | Pensar em **prioridades do dia** e métricas de resultado — design de produto, não só de tela |

`JavaScript` `Next.js` `IndexedDB` `Vercel` · [🌐 ver online](https://return-ops.vercel.app/) · [📂 repositório](https://github.com/Santozs2/ReturnOps)

</details>

<details>
<summary><b>🗺️ SIPAE — aprendendo a ouvir antes de codar</b></summary>

Sistema de gestão e alocação de salas e professores do SENAI.

| Projeto | 📚 O que eu aprendi |
|---|---|
| [**SIPAE — Mapa de Salas**](https://github.com/Santozs2/telas) | Transformar **3 entrevistas** com docentes e coordenação em regras de negócio; criar um **design system** com tokens CSS que troca o tema de 20 telas de uma vez |
| [**SIPAE — Alocação docente**](https://github.com/Santozs2/sipae) | **Modelagem relacional** (DER), **MySQL com triggers** e transações; cuidar de **dados sensíveis** (CPF fora da interface) |

`HTML` `CSS` `JavaScript` `Node.js` `MySQL`

</details>

<details>
<summary><b>🐍 A trilha Django — onde aprendi back-end de verdade</b></summary>

Cada um desses foi um degrau: do primeiro CRUD até autenticação, relacionamentos e APIs.

| Projeto | O que é | 📚 O degrau que subi |
|---|---|---|
| [⚙️ Cadastro de Máquinas](https://github.com/Santozs2/cadastro-maquinas) | Máquinas e colaboradores | Primeiro **CRUD** completo, forms e templates |
| [🍦 IceFrost](https://github.com/Santozs2/icefrost) | Loja de sorvetes | **Login/cadastro de usuários**, galeria e feedback |
| [🚗 AutoParts](https://github.com/Santozs2/autopart) | Indústria de autopeças | **10 modelos relacionados** — pedidos, itens, fornecedores, máquinas |
| [🎓 Conecta SENAI](https://github.com/Santozs2/conecta-senai) | Portal de cursos | Carga de dados por script e registro de interesse |
| [🍺 Bill's Bar](https://github.com/Santozs2/bills-bar) | Sistema para bar | Separar **API** de interface e montar um **leaderboard** |

</details>

<details>
<summary><b>🧪 Experimentos e fundamentos</b></summary>

| Projeto | 📚 O que eu aprendi |
|---|---|
| [⚡ Pokémon Sprint](https://github.com/Santozs2/pokemon-sprint) | **Orientação a Objetos** na prática: classes por tipo, herança e sistema de batalha |
| [💬 Simulador de Chatbot](https://github.com/Santozs2/chatbotteste) | Meu primeiro bot: **sessões por usuário** e **API REST** com Express — o embrião do Digimax |
| [💼 Portfólio](https://github.com/Santozs2/portfolio) | **Animações por rolagem** com GSAP e um **modelo 3D** no navegador |

</details>

---

## 🌳 Árvore de habilidades

> Não é uma lista do que eu "domino". É um mapa honesto de onde estou.

```text
🟢 USO NO DIA A DIA          ████████████░░░  Python · Django · JavaScript · HTML · CSS · Git
🔵 PRATICANDO EM PROJETOS    █████████░░░░░░  React · TypeScript · Node.js · Express · MySQL · APIs REST
🟡 APRENDENDO AGORA          █████░░░░░░░░░░  Claude API · Tool use · Testes com mocks · CI/CD · Next.js
🟣 PRÓXIMO NÍVEL             ██░░░░░░░░░░░░░  Docker · Kubernetes · Microsserviços · Eng. de Dados · MCP
```

<div align="center">

**🟢 Base sólida**<br/>
<img src="https://skillicons.dev/icons?i=python,django,js,html,css,git,github,vscode&theme=dark" alt="Base"/>

**🔵 Em prática**<br/>
<img src="https://skillicons.dev/icons?i=react,ts,nodejs,express,mysql,sqlite,tailwind,vite&theme=dark" alt="Em prática"/>

**🟡 Em estudo · 🟣 No horizonte**<br/>
<img src="https://skillicons.dev/icons?i=nextjs,postgres,supabase,azure,vercel,githubactions,docker,kubernetes&theme=dark" alt="Estudando"/>

</div>

---

## 🗓️ Diário de bordo

```mermaid
timeline
    title Do primeiro HTML até aqui
    2025 : Primeiro HTML e CSS
         : Descobri banco de dados
         : Primeiro CRUD em Django
    2026 : Git, GitHub e trabalho em equipe
         : APIs REST, JWT e integrações
         : React, TypeScript e Node.js
         : TCC EducMatch no ar com +200 testes
         : Primeiro agente de IA com Claude
    2027 : Engenharia de Software
         : Docker e Kubernetes
         : Engenharia de Dados
```

---

## 🎯 Estou aprendendo agora

- [x] Colocar um sistema em produção com CI/CD
- [x] Construir um agente de IA com *tool use*
- [x] Modelar banco relacional com triggers e transações
- [ ] **Repositórios desacoplados**, abstraindo o banco de dados
- [ ] **Testes unitários com mocks** em todos os projetos
- [ ] **Docker** para ambientes reprodutíveis
- [ ] **Kubernetes, microsserviços** e telemetria
- [ ] **MCP** e agentes mais autônomos
- [ ] **Engenharia de Dados**: modelagem e processamento

> 🎯 **Meta 2026–2027:** parar de pensar em tecnologias isoladas e aprender **engenharia de software** —
> arquitetura, testes e sistemas que escalam.

---

## 💡 Lições que eu levo

| # | Lição | Onde aprendi |
|:-:|---|---|
| 1 | **Erro é aula grátis.** Ler o stack trace ensina mais que muito vídeo. | Em todos os projetos 😅 |
| 2 | **Teste é o que deixa você mudar sem medo.** | EducMatch |
| 3 | **IA é ferramenta, não oráculo.** Quem decide o que importa é o código. | Digimax |
| 4 | **Antes de codar, escute quem vai usar.** | SIPAE |
| 5 | **Pronto é quando está no ar,** não quando roda na minha máquina. | EducMatch e ReturnOps |
| 6 | **Projeto pequeno também ensina.** Todo grande sistema começou num CRUD. | Trilha Django |

---

## 📈 Minha constância em números

<div align="center">

<img src="https://streak-stats.demolab.com?user=Santozs2&locale=pt_BR&hide_border=true&background=022C22&ring=10B981&fire=34D399&currStreakNum=ECFDF5&sideNums=ECFDF5&currStreakLabel=34D399&sideLabels=A7F3D0&dates=6EE7B7&stroke=065F46" alt="Sequência de contribuições"/>

<br/>

<img height="165em" src="https://github-readme-stats.vercel.app/api?username=Santozs2&show_icons=true&include_all_commits=true&count_private=true&hide_border=true&locale=pt-br&bg_color=022c22&title_color=34d399&icon_color=10b981&text_color=ecfdf5" alt="Estatísticas"/>
<img height="165em" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Santozs2&layout=compact&langs_count=8&hide_border=true&locale=pt-br&bg_color=022c22&title_color=34d399&text_color=ecfdf5" alt="Linguagens"/>

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=Santozs2&bg_color=022c22&color=a7f3d0&line=10b981&point=ecfdf5&area=true&area_color=10b981&hide_border=true" width="100%" alt="Gráfico de atividade"/>

</div>

---

## 🤝 Vamos aprender juntos?

<div align="center">

Estou **aberto a estágio**, projetos em equipe e qualquer conversa em que eu possa aprender algo novo.<br/>
Se você sabe algo que eu não sei — **melhor ainda.** Me chama! 🌱

<br/>

[![Portfólio](https://img.shields.io/badge/nogueiraweb.vercel.app-10b981?style=for-the-badge&logo=vercel&logoColor=022c22)](https://nogueiraweb.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-10b981?style=for-the-badge&logo=linkedin&logoColor=022c22)](https://www.linkedin.com/in/luis-antonio-dos-santos-nogueira-52980634b/)
[![E-mail](https://img.shields.io/badge/luis.senaie@gmail.com-10b981?style=for-the-badge&logo=gmail&logoColor=022c22)](mailto:luis.senaie@gmail.com)

<br/>

> *"Níveis não se alcançam, se constroem."*

<img src="https://capsule-render.vercel.app/api?type=venom&color=0:10b981,50:065f46,100:022c22&height=120&section=footer" width="100%" alt="Rodapé"/>

</div>
