<div align="center">

<h1>Drop Web — Painel Administrativo &amp; Integração Angular</h1>

<p>
  <sub><code>PROJETO CORPORATIVO PRIVADO · CROSOFTEN</code> &nbsp;·&nbsp; <code>ANGULAR 13</code> &nbsp;·&nbsp; <code>TYPESCRIPT</code> &nbsp;·&nbsp; <code>RXJS</code> &nbsp;·&nbsp; <code>REST API</code></sub>
</p>

<p>
  <img src="https://img.shields.io/badge/Angular_13-111218?style=for-the-badge&logo=angular&logoColor=EC511A" alt="Angular 13" />
  <img src="https://img.shields.io/badge/TypeScript-111218?style=for-the-badge&logo=typescript&logoColor=D83831" alt="TypeScript" />
  <img src="https://img.shields.io/badge/RxJS-111218?style=for-the-badge&logo=reactivex&logoColor=EC511A" alt="RxJS" />
  <img src="https://img.shields.io/badge/Angular_Material-111218?style=for-the-badge&logo=angular&logoColor=FF6B00" alt="Angular Material" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-111218?style=for-the-badge&logo=tailwindcss&logoColor=EC511A" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Google_Maps-111218?style=for-the-badge&logo=googlemaps&logoColor=FAFAFA" alt="Google Maps" />
</p>

<p>
  <a href="../README.md">← Voltar ao Perfil</a> &nbsp;·&nbsp;
  <a href="./bravo-food-web.md">Ver também: Bravo Food Web (Angular 16) →</a>
</p>

</div>

---

> **Aviso de Confidencialidade:** Este é um **case técnico de arquitetura** referente à minha atuação como **Desenvolvedor Web Front-end PJ na Crosoften** *(Mar/2025 – Nov/2025)*. O repositório original é **privado** e protegido por confidencialidade corporativa; por isso, nenhum trecho de código proprietário, endpoint interno ou dado sensível é exposto aqui.

---

## Visão Geral

O **Drop Web** é um painel administrativo corporativo completo desenvolvido em **Angular 13 + TypeScript** para gestão de operações de serviços automotivos sob demanda — conectando gestão de usuários, aprovação de prestadores (*Droppers*), controle de estoque e pedidos de produtos, tabela de serviços/adicionais, histórico de atendimentos, repasses financeiros semanais e permissões administrativas.

**Meu papel:** arquitetar e implementar a **camada completa de integração Front-end ↔ Back-end**, estruturando os serviços por domínio, autenticação JWT, interceptação de requisições, pré-carregamento via *Route Resolvers*, paginação *server-side*, upload multipart e feedback assíncrono de interface.

---

## Arquitetura de Integração Implementada

```mermaid
flowchart LR
  UI["Modulos Angular (Reactive Forms / MatTable / Modals)"] --> RES["Route Resolvers (Pre-load de Detalhes)"]
  UI --> SVC["14 Services por Dominio (RxJS + HttpParams / FormData)"]
  RES --> SVC
  SVC --> INT["AuthInterceptor (Bearer JWT via TokenService)"]
  INT --> API["API REST Back-end"]
  SVC --> UX["Feedback UX (ngx-spinner / ngx-toastr / MatDialog)"]
```

### Pilares Técnicos da Camada Core

- **Autenticação & Sessão JWT (`AuthService`, `TokenService`, `UserService`):** login administrativo com armazenamento isolado do token, decodificação via `jwt-decode` e distribuição reativa do estado do usuário via `BehaviorSubject`.
- **Interceptação Centralizada (`AuthInterceptor`):** injeção automática do cabeçalho `Authorization: Bearer <token>` em todas as chamadas HTTP registradas no `CoreModule`.
- **Pré-carregamento de Rotas (`Route Resolvers`):** 3 resolvers dedicados (`DropperDetailsResolver`, `UserDetailsResolver` e `RequestDetailsResolver`) garantindo que telas de detalhe já recebam os dados carregados antes da renderização.
- **Paginação Server-Side & Filtros:** integração padronizada com `MatPaginator` enviando parâmetros `page` e `limit` via `HttpParams`, aliada à filtragem e ordenação em `MatTableDataSource`.
- **Upload Multipart (`FormData`):** envio combinado de metadados de formulário e arquivos de imagem no cadastro e edição de produtos.
- **Feedback Assíncrono:** gerenciamento de estado de carregamento e tratamento de erros da API com `ngx-spinner` e `ngx-toastr`.

---

## Escopo Integrado por Módulo (8 Módulos · 14 Services)

| Módulo | Responsabilidades Integradas |
| :--- | :--- |
| **Autenticação & Fluxo Público** | Login administrativo (JWT), recuperação de senha, cadastro de primeiro acesso, redefinição de senha, formulário de contato e carregamento dinâmico de Política de Privacidade e Termos de Uso. |
| **Dashboard & Geolocalização** | Cards de métricas operacionais e mapa interativo com **Google Maps** exibindo marcadores dos prestadores em tempo real + geolocalização do navegador com fallback. |
| **Usuários** | Listagem paginada *server-side*, tela de detalhes pré-carregada via *Resolver* e consulta ao histórico de serviços solicitados por cliente. |
| **Prestadores (Droppers)** | Listagem paginada, indicador de cadastros pendentes, aprovação/ativação e inativação via toggle com reversão de estado em erro, avaliações paginadas e histórico de atendimentos. |
| **Financeiro (Repasses Semanais)** | Listagem paginada de repasses, geração de novo ciclo semanal com recarga encadeada (`tap`), configuração de percentual de repasse e baixa de status de pagamento por prestador. |
| **Produtos (Estoque & Pedidos)** | Catálogo paginado, cadastro e edição com upload de imagem via `FormData`, modal de nova entrada de estoque, gestão de pedidos de prestadores (via *Resolver*) e atualização de status. |
| **Serviços (Histórico & Preços)** | Histórico paginado de limpezas + CRUD completo de valores de serviços base e serviços adicionais integrados via modais reativos. |
| **Configurações (Administradores)** | Gestão paginada de contas administrativas com cadastro/edição unificados e controle granular de permissões por módulo. |

---

## Stack Utilizada

- **Core:** Angular 13, TypeScript, RxJS, Angular Material, Angular CDK, Tailwind CSS, SCSS
- **Integrações & Bibliotecas:** `HttpClient`, `jwt-decode`, `@angular/google-maps`, `ngx-mask`, `ngx-spinner`, `ngx-toastr`, `mat-select-filter`
- **Processo:** Git, GitHub (fluxo com branch `develop`), metodologia ágil (Scrum)

---

<div align="center">
  <sub><a href="../README.md">← Voltar ao perfil de João Gabriel Loureiro</a> &nbsp;·&nbsp; <a href="./bravo-food-web.md">Próximo case: Bravo Food Web (Angular 16) →</a></sub>
</div>
