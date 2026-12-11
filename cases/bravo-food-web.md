<div align="center">

<h1>Bravo Food Web — Gestão Financeira &amp; Integração Angular</h1>

<p>
  <sub><code>PROJETO CORPORATIVO PRIVADO · CROSOFTEN</code> &nbsp;·&nbsp; <code>ANGULAR 16</code> &nbsp;·&nbsp; <code>STANDALONE COMPONENTS</code> &nbsp;·&nbsp; <code>RXJS</code> &nbsp;·&nbsp; <code>REST API</code></sub>
</p>

<p>
  <img src="https://img.shields.io/badge/Angular_16-111218?style=for-the-badge&logo=angular&logoColor=EC511A" alt="Angular 16" />
  <img src="https://img.shields.io/badge/TypeScript-111218?style=for-the-badge&logo=typescript&logoColor=D83831" alt="TypeScript" />
  <img src="https://img.shields.io/badge/RxJS-111218?style=for-the-badge&logo=reactivex&logoColor=EC511A" alt="RxJS" />
  <img src="https://img.shields.io/badge/Angular_Material-111218?style=for-the-badge&logo=angular&logoColor=FF6B00" alt="Angular Material" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-111218?style=for-the-badge&logo=tailwindcss&logoColor=EC511A" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/ApexCharts-111218?style=for-the-badge&labelColor=111218&color=FF6B00" alt="ApexCharts" />
</p>

<p>
  <a href="../README.md">← Voltar ao Perfil</a> &nbsp;·&nbsp;
  <a href="./drop-web.md">Ver também: Drop Web (Angular 13) →</a>
</p>

</div>

---

> **Aviso de Confidencialidade:** Este é um **case técnico de arquitetura** referente à minha atuação como **Desenvolvedor Web Front-end PJ na Crosoften** *(Mar/2025 – Nov/2025)*. O repositório original é **privado** e protegido por confidencialidade corporativa; por isso, nenhum trecho de código proprietário, endpoint interno ou dado sensível é exposto aqui.

---

## Visão Geral

O **Bravo Food Web** é uma plataforma web de **gestão financeira e fluxo de caixa empresarial** construída em **Angular 16** com **Standalone Components** e *lazy loading*, atendendo dois perfis de acesso distintos após o login (**Gerencial / Business** e **Financeiro / Employee**).

**Meu papel:** projetar e integrar a **camada HTTP de comunicação com o back-end REST**, autenticação por perfil, interceptor de sessão, modelagem de contratos (DTOs e Responses), formatação regional (`pt-BR` / `BRL`) e os fluxos operacionais financeiros end-to-end.

---

## Arquitetura de Integração Implementada

```mermaid
flowchart LR
  UI["Standalone Components (List / New / Dialogs)"] --> API["ApiRequestService (10 Dominios REST + RxJS map)"]
  API --> BASE["BaseRequestService (HttpClient GET/POST/PATCH/DELETE)"]
  BASE --> INT["HttpRequestInterceptor (Bearer Token + Tratamento 401)"]
  INT --> BE["API REST Back-end"]
  API --> DTO["Camada de Models (DTOs de envio & Responses tipadas)"]
  UI --> UX["AlertService (MatSnackBar) & DialogService (MatDialog)"]
```

### Pilares Técnicos da Camada de Integração

- **Camada HTTP Hierárquica (`BaseRequestService` + `ApiRequestService`):** abstração centralizada sobre `HttpClient` cobrindo **10 domínios financeiros**, com transformação de payloads via RxJS (`pipe(map(...))`) e normalização de datas ISO sem deslocamento de fuso horário (`StringAssistService`).
- **Autenticação & Roteamento por Perfil (`AuthService` + `HttpRequestInterceptor`):** login com redirecionamento condicional conforme a `role` retornada, anexação automática de `Authorization: Bearer` e captura global de erro `401` com encerramento de sessão e retorno à tela de login.
- **Modelagem Defensiva de Contratos (`DTO` & `Response`):** separação entre classes de envio (`*DTO` com valores padrão) e classes de retorno (`*Response`), com fallback defensivo para variações `camelCase` / `PascalCase`.
- **Atualização Reativa Filho → Pai:** subcomponentes de criação (`NewComponent`) disparam `@Output() eventEmit` após confirmações `POST`, recarregando automaticamente as tabelas de listagem.
- **UX & Formatação Regional:** locale `pt-BR` registrado na raiz, `CurrencyChangePipe` (`BRL`), `ngx-mask` para valores/documentos, notificações padronizadas (`AlertService`) e diálogos de confirmação de exclusão (`DialogService`).

---

## Domínios e Fluxos Integrados (10 Domínios REST)

| Domínio / Tela | Operações Integradas |
| :--- | :--- |
| **Autenticação** | Login com validação reativa, persistência de sessão e redirecionamento por perfil (`Business` → `/gerencial`, `Employee` → `/financial`). |
| **Entradas & Saídas** | Listagem com parsing de datas, cadastro integrado com selects dinâmicos de **Contas Financeiras** e **Categorias** carregados da API e atualização automática da tabela. |
| **Transferências entre Contas** | Listagem achatando contas de débito/crédito, validação de contas distintas na UI e registro de transferência via API. |
| **Boletos, Despesas Recorrentes & Vencimentos** | Separação lógica entre boletos avulsos e despesas fixas, cadastro e modal de atualização/baixa com cálculo de valor + juros (`PATCH`). |
| **Contas a Receber** | Listagem com badges dinâmicos de status, cadastro validado e carregamento de contas financeiras no modal de baixa. |
| **Parâmetros — Contas & Categorias** | Listagem e cadastro de contas bancárias/financeiras (com saldo inicial) e categorias de lançamento. |
| **Parâmetros — Operações** | Listagem com **toggle inline** disparando `PATCH` direto da tabela + inicialização automática (*seed*) de operações padrão quando a listagem retorna vazia. |
| **Colaboradores / Acessos** | **CRUD completo** (`GET`, `GET /:id`, `POST`, `PATCH`, `DELETE`) em tela unificada (visualização → edição), toggle `ACTIVE`/`INACTIVE` e exclusão com diálogo de confirmação. |

---

## Stack Utilizada

- **Core:** Angular 16 (`standalone: true` + `loadComponent`/`loadChildren`), TypeScript 5, RxJS 7, Angular Material 16, Tailwind CSS 3, SCSS
- **Bibliotecas:** `HttpClient`, `ng-apexcharts`, `ngx-mask`, `MatSnackBar`, `MatDialog`
- **Processo:** Git, GitHub (branch `develop`), metodologia ágil (Scrum)

---

<div align="center">
  <sub><a href="../README.md">← Voltar ao perfil de João Gabriel Loureiro</a> &nbsp;·&nbsp; <a href="./drop-web.md">Anterior: Drop Web (Angular 13) →</a></sub>
</div>
