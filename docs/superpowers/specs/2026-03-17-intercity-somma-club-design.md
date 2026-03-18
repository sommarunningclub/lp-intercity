# Intercity Somma Club — Landing Page Design Spec

**Data:** 2026-03-17
**Status:** Aprovado
**Stack:** Next.js 14 (App Router) + Tailwind CSS + Supabase + Leaflet.js + TypeScript

---

## 1. Visão Geral

Landing page para o **Intercity Somma Club** — evento de corrida noturna em Águas Claras, Distrito Federal. Estética inspirada no Nike After Dark Tour: tipografia gigante, fundo preto, cores laranja (#ff2c03)/branco/preto, glassmorphism, animações fluidas.

**Evento:**
- Local: Águas Claras, DF
- Distâncias: 4km e 8km
- Horário: 20h
- Vagas: 50 por pelotão (100 total)
- Ponto de encontro: a divulgar

---

## 2. Arquitetura

```
lp-intercity/
├── app/
│   ├── layout.tsx          # Root layout (fontes, globals, metadata)
│   ├── page.tsx            # Landing page (Server Component)
│   └── actions.ts          # Server Action: inscrição no Supabase
├── components/
│   ├── Header.tsx          # Nav pill glassmorphism fixo
│   ├── HeroList.tsx        # Lista hero tipografia gigante
│   ├── MapSection.tsx      # Mapa DF com Leaflet (lazy-loaded)
│   ├── RegisterForm.tsx    # Formulário de inscrição (Client Component)
│   ├── Widget.tsx          # Widget flutuante fixo (vagas + evento)
│   ├── Footer.tsx          # Footer minimalista + countdown
│   └── Loader.tsx          # Animação de entrada
├── lib/
│   └── supabase.ts         # Supabase server client
├── styles/
│   └── globals.css         # CSS variables + reset
└── public/
    └── fonts/              # Helvetica Now Display (se disponível)
```

---

## 3. Design System & Tokens

### Paleta de Cores
```css
:root {
  --color-bg: #000000;
  --color-text: #ff2c03;          /* laranja Somma */
  --color-orange: #ff2c03;
  --color-white: #ffffff;
  --color-black: #000000;
  --color-black-off: #1d1818;
  --color-grey: #403c3c;
  --color-nav-bg: hsla(0, 0%, 7%, 0.7);
  --color-widget-bg: rgba(32, 32, 32, 0.7);
}
```

### Tipografia
- Principal: `"Helvetica Now Display", Helvetica, Arial, sans-serif`
- `font-size` base: `1.6rem` (16px)
- `letter-spacing` base: `0.02em`
- `-webkit-font-smoothing: antialiased`
- `text-transform: uppercase` em botões, labels, títulos

### Escala Tipográfica
| Token | Valor | Uso |
|-------|-------|-----|
| `--size-small` | `1.2rem` | labels, captions, botões |
| `--size-body` | `1.6rem` | texto geral |
| `--size-rich-text` | `3rem` | parágrafos, footer |
| `--size-hero` | `8.5vw` | títulos hero gigantes |
| `--hero-line-height` | `0.8` | títulos grandes |
| `--hero-letter-spacing` | `-2px` | tracking negativo |
| `--listFontSize` | `8.5vw` | lista hero |
| `--listBaseIndent` | `16.666vw` | indentação dos itens |

### Espaçamento
| Token | Valor |
|-------|-------|
| `--pwx` | `2rem` |
| `--pwx-mobile` | `1rem` |
| `--margin-main-top` | `20rem` |
| `--margin-main-top-mobile` | `11rem` |
| `--radius-button` | `5rem` |
| `--radius-nav` | `3.3rem` |

### Logos
- Fundo preto: `https://cdn.shopify.com/s/files/1/0788/1932/8253/files/Logo_Nova_Somma_Branca_Laranja.svg`
- Fundo branco: `https://cdn.shopify.com/s/files/1/0788/1932/8253/files/HORIZONTAL_PRETA_LARANJA.png`

---

## 4. Estrutura da Página (Seções)

### 4.1 Loader
- Tela preta com "SOMMA" em laranja (8.5vw), centralizado
- Animação: texto sobe e desaparece — `translateY(-100%)` em 0.65s após 0.8s de delay
- Aparece apenas no primeiro carregamento (sem localStorage, simples)

### 4.2 Header (fixo)
- Pill glassmorphism: `backdrop-filter: blur(4rem)`, `background: hsla(0,0%,7%,.7)`, `border-radius: 3.3rem`
- Largura: 65% desktop, 100vw - 2rem mobile
- **Esquerda:** Logo Somma (SVG branca+laranja) + "INTERCITY ©2026" em laranja
- **Direita:** botão "MENU" (outline laranja, pill) + CTA "INSCREVA-SE →" (pill laranja sólido)
- **Menu expandido:** desliza verticalmente, links âncora: `#sobre`, `#pelotons`, `#inscricao`
- Mobile: overlay full-screen ao abrir menu

### 4.3 Hero List
- Padding-top: `--margin-main-top` (20rem desktop / 11rem mobile)
- Itens em `8.5vw`, laranja, `line-height: 0.8`, `letter-spacing: -0.02em`, `uppercase`
- Glow radial laranja no centro/baixo (pseudo-element `::after`, `filter: blur(60px)`)
- Estrutura dos itens:
  ```
  INTERCITY                    ← is-title (sem indentação)
  SOMMA CLUB                   ← is-title (sem indentação)
    Águas Claras  ⁴ᴷ ⁸ᴷ        ← link com indent 16.666vw + sup badge
  Race the Night Away          ← is-footer (sem indentação)
  ```
- Animação entrada: fade-in staggered (50ms delay por item)
- Hover: `translateX(1.5rem)` com `cubic-bezier(0.34, 0.19, 0.15, 1)`

### 4.4 Seção "O Corre" (módulo de texto)
- Layout 3 colunas: `[número] [subcabeçalho] [conteúdo]`
- Conteúdo:
  - **01 / QUANDO:** "Sábado, [DATA] — 20h"
  - **02 / ONDE:** "Águas Claras, DF — Ponto de encontro a divulgar"
  - **03 / VAGAS:** "50 por pelotão — corre com vagas limitadas"
  - **04 / EQUIPE:** "Toda a equipe Somma estará junto"

### 4.5 Mapa DF
- `next/dynamic` com `ssr: false`
- Tile: CartoDB Dark Matter
- Centro: Águas Claras (`lat: -15.8397, lng: -48.0157`), zoom: 11
- Marcador customizado SVG laranja (#ff2c03)
- Altura: `60vh`, largura: `100%`
- Interação habilitada (pan/zoom)

### 4.6 Formulário de Inscrição (`id="inscricao"`)
- Pill glassmorphism centralizado (max-width: 600px)
- Vagas restantes exibidas por pelotão (Server Component, `revalidate: 60`)
- **Campos:**
  - Nome completo (text)
  - Email (email)
  - Telefone (text, máscara `(00) 00000-0000`)
  - CPF (text, máscara `000.000.000-00`, validação de dígito verificador)
  - Sexo (radio pill: M / F / Outro)
  - Pelotão (radio pill: 4km / 8km)
- **Botão:** "GARANTIR VAGA" — desabilita durante submit, exibe "ENVIANDO..."
- **Sucesso:** form some, mensagem "VAGA GARANTIDA! Fique ligado nas novidades." em laranja
- **Erros tratados:**
  - Email duplicado: "Você já está inscrito!"
  - CPF duplicado: "Este CPF já foi cadastrado."
  - Pelotão lotado: "Pelotão esgotado — aguarde novas vagas."
  - Erro genérico: "Algo deu errado. Tente novamente."

### 4.7 Widget Flutuante
- `position: fixed`, `bottom: 20px`, `left: 50%`, `translateX(-50%)`
- Glassmorphism pill: `backdrop-filter: blur(50px)`, `border-radius: 50px`
- Colunas: `Evento | Data | Horário | Vagas 4km | Vagas 8km`
- Vagas em tempo real (prop do Server Component pai)

### 4.8 Footer
- Logo Somma + "INTERCITY SOMMA CLUB ©2026"
- Tagline: "Race the Night Away"
- Countdown para a data do evento (Client Component, formato `DD:HH:MM:SS`)

---

## 5. Modelo de Dados (Supabase)

### Tabela: `inscricoes`

| Coluna | Tipo | Restrições |
|--------|------|------------|
| `id` | `uuid` | PK, default `gen_random_uuid()` |
| `nome` | `text` | NOT NULL |
| `email` | `text` | NOT NULL, UNIQUE |
| `telefone` | `text` | NOT NULL |
| `cpf` | `text` | NOT NULL, UNIQUE |
| `sexo` | `text` | NOT NULL, CHECK IN ('M','F','outro') |
| `peloton` | `text` | NOT NULL, CHECK IN ('4km','8km') |
| `created_at` | `timestamptz` | default `now()` |

### RLS (Row Level Security)
- INSERT: público permitido (usuários anônimos podem se inscrever)
- SELECT: bloqueado (apenas service role)
- UPDATE/DELETE: bloqueado

### Variáveis de Ambiente
```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=     # usado apenas no servidor (Server Action)
```

---

## 6. Server Action — Inscrição

```ts
// app/actions.ts
'use server'

export async function inscrever(formData: FormData) {
  // 1. Extrair e sanitizar campos
  // 2. Validar CPF (dígitos verificadores)
  // 3. Verificar vagas disponíveis no pelotão (< 50)
  // 4. Inserir no Supabase (capturar erros de unique constraint)
  // 5. Retornar { success: boolean, error?: string }
}
```

---

## 7. Animações

| Animação | Detalhes |
|----------|----------|
| Loader lift | `translateY(-100%)`, 0.65s linear, delay 0.8s |
| Hero stagger | fade-in, 50ms delay por item, `opacity 0.45s linear` |
| Hero hover | `translateX(1.5rem)`, `cubic-bezier(0.34, 0.19, 0.15, 1)`, 0.4s |
| Selection | `background: #ff2c03; color: #000` |
| Transition global | `background-color 0.25s, color 0.25s` |

---

## 8. Responsividade

| Breakpoint | Ajuste |
|------------|--------|
| Mobile ≤767px | `--pwx: 1rem`, `padding-top: 11rem`, header full-width |
| Tablet ≤1179px | header 100% largura |
| Desktop ≤1439px | header 100% largura |
| Desktop 1440px+ | header 65% largura, indentação completa |

---

## 9. Deploy

- **Plataforma:** Vercel (recomendado, suporte nativo a Next.js App Router e Server Actions)
- **Env vars:** configurar no painel Vercel
- **Supabase:** projeto gratuito suficiente para o volume esperado (≤100 inscrições)
