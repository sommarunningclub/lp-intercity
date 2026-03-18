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
- Data: definida via variável de ambiente `NEXT_PUBLIC_EVENT_DATE` (ISO 8601, ex: `2026-04-25T20:00:00-03:00`)

---

## 2. Arquitetura

```
lp-intercity/
├── app/
│   ├── layout.tsx              # Root layout (fontes, globals, metadata)
│   ├── page.tsx                # Landing page (Server Component)
│   └── actions.ts              # Server Action: inscrição
├── components/
│   ├── Header.tsx              # Nav pill glassmorphism fixo
│   ├── HeroList.tsx            # Lista hero tipografia gigante
│   ├── MapSection.tsx          # Wrapper Server Component → importa MapClient.tsx
│   ├── MapClient.tsx           # Client Component ('use client') com Leaflet
│   ├── RegisterForm.tsx        # Formulário de inscrição (Client Component)
│   ├── Widget.tsx              # Widget flutuante fixo
│   ├── Footer.tsx              # Footer + countdown
│   └── Loader.tsx              # Animação de entrada (Client Component)
├── lib/
│   ├── supabase-service.ts     # Cliente service role (Server Actions + Server Components)
│   └── cpf.ts                  # Utilitário: validação de dígitos verificadores do CPF
├── styles/
│   └── globals.css             # CSS variables + reset
└── public/
    └── somma-logo-dark.svg     # Logo baixada do CDN Shopify (fundo preto)
    └── somma-logo-light.png    # Logo baixada do CDN Shopify (fundo branco)
```

### Cliente Supabase

Um único cliente server-side usando service role. Toda leitura (contagem de vagas) e toda escrita (inscrição) passa por ele — RLS bloqueia anon para SELECT e INSERT, portanto não há necessidade de um cliente anon separado nesta versão.

**`lib/supabase-service.ts`** — usado em Server Components e Server Actions (nunca exposto ao client):
```ts
import { createClient } from '@supabase/supabase-js'
export const supabaseService = createClient(
  process.env.NEXT_PUBLIC_SUPABASE_URL!,
  process.env.SUPABASE_SERVICE_ROLE_KEY!   // nunca vaza para o browser
)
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
- **Sourcing da fonte:** Helvetica Now Display é uma fonte comercial Monotype. Entregar os arquivos WOFF2 licenciados em `public/fonts/` e declará-los com `@font-face` em `globals.css`. Se não houver licença disponível, usar `Inter` (Google Fonts, open source) como substituta estética mais próxima — adicionar via `next/font/google` no `layout.tsx`.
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

### Assets de Logo
As logos devem ser baixadas e colocadas em `public/` durante o setup, não servidas via CDN externo:
- `public/somma-logo-dark.svg` — fundo preto (logo branca+laranja)
- `public/somma-logo-light.png` — fundo branco (logo preta+laranja)

---

## 4. Estrutura da Página (Seções)

### 4.1 Loader
- Tela preta com "SOMMA" em laranja (8.5vw), centralizado
- Animação: texto sobe e desaparece — `translateY(-100%)` em 0.65s após 0.8s de delay
- **Decisão intencional:** aparece em todo carregamento de página, sem persistência em localStorage. Comportamento simples e aceitável para landing page.

### 4.2 Header (fixo)
- Pill glassmorphism: `backdrop-filter: blur(4rem)`, `background: hsla(0,0%,7%,.7)`, `border-radius: 3.3rem`
- Largura: 65% desktop, 100vw - 2rem mobile
- **Esquerda:** Logo Somma (SVG branca+laranja) + "INTERCITY ©2026" em laranja
- **Direita:** botão "MENU" (outline laranja, pill) + CTA "INSCREVA-SE →" (pill laranja sólido)
- **Menu expandido:** desliza verticalmente (`max-height` transition), links âncora: `#sobre`, `#pelotons`, `#inscricao`
- Mobile: overlay full-screen ao abrir menu

### 4.3 Hero List
- Padding-top: `--margin-main-top` (20rem desktop / 11rem mobile)
- Itens em `8.5vw`, laranja, `line-height: 0.8`, `letter-spacing: -0.02em`, `uppercase`
- Glow radial laranja no centro/baixo (pseudo-element `::after`, `filter: blur(60px)`)
- Estrutura dos itens:
  ```
  INTERCITY                    ← is-title (sem indentação)
  SOMMA CLUB                   ← is-title (sem indentação)
    Águas Claras  ⁴ᴷ ⁸ᴷ        ← link âncora #inscricao, indent 16.666vw
  Race the Night Away          ← is-footer (sem indentação)
  ```
- Animação entrada: fade-in staggered (50ms delay por item, `opacity 0.45s linear`)
- Hover: `translateX(1.5rem)` com `cubic-bezier(0.34, 0.19, 0.15, 1)`, 0.4s

### 4.4 Seção "O Corre" (`id="sobre"`)
- Layout 3 colunas: `[número] [subcabeçalho] [conteúdo]`
- Fonte do conteúdo: `3rem`, laranja
- Itens:
  - **01 / QUANDO:** "Sábado, 25 Abr 2026 — 20h" (data configurável via `NEXT_PUBLIC_EVENT_DATE`)
  - **02 / ONDE:** "Águas Claras, DF — Ponto de encontro a divulgar"
  - **03 / VAGAS:** "50 por pelotão — inscrições limitadas"
  - **04 / EQUIPE:** "Toda a equipe Somma estará junto"

### 4.5 Mapa DF (`id="pelotons"`)

**Arquitetura Client/Server:**
- `MapSection.tsx` é um **Server Component** que renderiza um wrapper `<div>` e usa `next/dynamic` com `ssr: false` para importar `MapClient.tsx`
- `MapClient.tsx` carrega `'use client'` e contém toda a lógica do Leaflet, incluindo o import de `leaflet/dist/leaflet.css` (obrigatório no Client Component, não no globals.css)

**Configuração do mapa:**
- Tile: CartoDB Dark Matter (`https://{s}.basemaps.cartocdn.com/dark_all/{z}/{x}/{y}{r}.png`)
- Centro: Águas Claras (`lat: -15.8397, lng: -48.0157`), zoom inicial: 11
- Marcador customizado SVG laranja (#ff2c03)
- Altura: `60vh`, largura: `100%`
- Interação habilitada (pan/zoom)

### 4.6 Formulário de Inscrição (`id="inscricao"`)
- Pill glassmorphism centralizado (max-width: 600px)
- Vagas restantes exibidas por pelotão no Server Component pai (ver Seção 5 — query de vagas)
- **Campos:**
  - Nome completo (`text`, required)
  - Email (`email`, required)
  - Telefone (`text`, máscara `(00) 00000-0000` via `react-imask`, required — armazenado como dígitos puros no banco, ex: `61988887777`)
  - CPF (`text`, máscara `000.000.000-00` via `react-imask`, validação dígito verificador no servidor, required — armazenado como hash, não raw)
  - Sexo (radio pill: M / F / Outro — valores submetidos: `'m'`, `'f'`, `'outro'`)
  - Pelotão (radio pill: 4km / 8km — valores submetidos: `'4km'`, `'8km'`)
- **Proteção anti-bot:** campo honeypot oculto (`website`) — se preenchido, Server Action rejeita silenciosamente
- **Botão:** "GARANTIR VAGA" — desabilita durante submit, exibe "ENVIANDO..."
- **Sucesso:** form some, mensagem "VAGA GARANTIDA! Fique ligado nas novidades." em laranja
- **Erros tratados:**
  - Email ou CPF duplicado (`'duplicate'`): "Você já possui um cadastro." (ambas as unique violations retornam o mesmo token — ver Decisões)
  - Pelotão lotado (`'peloton_full'`): "Pelotão esgotado — aguarde novas vagas."
  - CPF inválido (`'invalid_cpf'`): "CPF inválido. Verifique os dígitos."
  - Payload inválido (`'invalid'`): "Preencha todos os campos corretamente." (este estado é tecnicamente irreproduzível via UI normal — mapeado para a mensagem genérica se preferir simplificar)
  - Honeypot detectado: silêncio (simula sucesso, nenhuma mensagem)
  - Erro de infraestrutura (`'generic'`): "Algo deu errado. Tente novamente."
- **Acessibilidade:** todos os inputs têm `<label>` associado, estados de erro com `aria-describedby`, focus rings visíveis. A relação de contraste laranja/preto (#ff2c03 sobre #000) é 3.5:1 — abaixo do WCAG AA para texto normal; **decisão de design intencional** em favor da identidade visual da marca. Textos de erro e labels críticos serão em branco (#fff) para garantir contraste adequado.

### 4.7 Widget Flutuante
- `position: fixed`, `bottom: 20px`, `left: 50%`, `translateX(-50%)`
- Glassmorphism pill: `backdrop-filter: blur(50px)`, `border-radius: 50px`
- Colunas: `Evento | Data | Horário | Vagas 4km | Vagas 8km`
- Vagas: prop recebida do Server Component pai (query definida na Seção 5)

### 4.8 Footer
- Logo Somma + "INTERCITY SOMMA CLUB ©2026"
- Tagline: "Race the Night Away"
- Countdown para `NEXT_PUBLIC_EVENT_DATE` (Client Component, formato `DD:HH:MM:SS`)
- Confirmação de email: **fora do escopo desta versão**

---

## 5. Modelo de Dados (Supabase)

### Tabela: `inscricoes`

| Coluna | Tipo | Restrições |
|--------|------|------------|
| `id` | `uuid` | PK, default `gen_random_uuid()` |
| `nome` | `text` | NOT NULL |
| `email` | `text` | NOT NULL, UNIQUE |
| `telefone` | `text` | NOT NULL, CHECK `char_length(telefone) >= 10` |
| `cpf_hash` | `text` | NOT NULL, UNIQUE — SHA-256 do CPF normalizado (apenas dígitos) com salt do servidor |
| `sexo` | `text` | NOT NULL, CHECK IN (`'m'`, `'f'`, `'outro'`) — tudo minúsculo |
| `peloton` | `text` | NOT NULL, CHECK IN (`'4km'`, `'8km'`) |
| `created_at` | `timestamptz` | default `now()` |

**Nota LGPD:** CPF não é armazenado em texto claro. Apenas o hash SHA-256 (com salt fixo definido em `SUPABASE_CPF_SALT`) é persistido. Isso permite verificar duplicatas sem expor o documento. A variável `SUPABASE_CPF_SALT` é server-only (não prefixada com `NEXT_PUBLIC_`).

### Controle de Vagas — Prevenção de Race Condition

A verificação de vagas disponíveis usa uma **Postgres Function** (RPC) que executa count + insert atomicamente dentro de uma transação:

```sql
CREATE OR REPLACE FUNCTION inscrever_atleta(
  p_nome text, p_email text, p_telefone text,
  p_cpf_hash text, p_sexo text, p_peloton text
) RETURNS json AS $$
DECLARE
  v_count int;
BEGIN
  -- Bloqueia a tabela para serializar inserts concorrentes no mesmo pelotão.
  -- FOR UPDATE em SELECT COUNT(*) é inválido no Postgres (agrega sem retornar linhas).
  -- SHARE ROW EXCLUSIVE impede inserts simultâneos até o fim da transação.
  LOCK TABLE inscricoes IN SHARE ROW EXCLUSIVE MODE;

  SELECT COUNT(*) INTO v_count
  FROM inscricoes WHERE peloton = p_peloton;

  IF v_count >= 50 THEN
    RETURN json_build_object('error', 'peloton_full');
  END IF;

  INSERT INTO inscricoes (nome, email, telefone, cpf_hash, sexo, peloton)
  VALUES (p_nome, p_email, p_telefone, p_cpf_hash, p_sexo, p_peloton);

  RETURN json_build_object('success', true);
EXCEPTION
  WHEN unique_violation THEN
    RETURN json_build_object('error', 'duplicate');
END;
$$ LANGUAGE plpgsql SECURITY DEFINER;
```

A Server Action chama `supabaseService.rpc('inscrever_atleta', {...})` e interpreta o JSON retornado.

### Query de Vagas Disponíveis (Server Component)

A contagem de vagas é feita com o `supabaseService` (service role), pois RLS bloqueia SELECT para anon. Como o dado é um agregado sem PII, não há risco de exposição. Executada no Server Component pai com `revalidate: 60`.

```ts
// app/page.tsx (Server Component)
import { supabaseService } from '@/lib/supabase-service'

const [{ count: count4k }, { count: count8k }] = await Promise.all([
  supabaseService
    .from('inscricoes')
    .select('*', { count: 'exact', head: true })
    .eq('peloton', '4km'),
  supabaseService
    .from('inscricoes')
    .select('*', { count: 'exact', head: true })
    .eq('peloton', '8km'),
])

const vagasRestantes = {
  '4km': Math.max(0, 50 - (count4k ?? 0)),
  '8km': Math.max(0, 50 - (count8k ?? 0)),
}
```

Cache via `export const revalidate = 60` no `page.tsx`.

### RLS (Row Level Security)
- INSERT: **bloqueado** para anon — toda inserção passa pelo service role via RPC
- SELECT: **bloqueado** para anon — contagem de vagas também usa service role (agregado sem PII)
- UPDATE/DELETE: bloqueado

### Variáveis de Ambiente
```
NEXT_PUBLIC_SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=      # server-only
SUPABASE_CPF_SALT=              # server-only, string aleatória longa
NEXT_PUBLIC_EVENT_DATE=2026-04-25T20:00:00-03:00
# NEXT_PUBLIC_SUPABASE_ANON_KEY não é utilizado — RLS bloqueia anon para todas as operações
```

---

## 6. Server Action — Inscrição

```ts
// app/actions.ts
'use server'
import { supabaseService } from '@/lib/supabase-service'
import { cpfValido } from '@/lib/cpf'   // lib/cpf.ts: validação de dígitos verificadores
import { z } from 'zod'
import { createHash } from 'crypto'
import { revalidatePath } from 'next/cache'

const schema = z.object({
  nome: z.string().min(3).max(100),
  email: z.string().email(),
  telefone: z.string().min(10).max(20),
  cpf: z.string().regex(/^\d{11}$/),           // apenas dígitos, 11 chars
  sexo: z.enum(['m', 'f', 'outro']),
  peloton: z.enum(['4km', '8km']),
  website: z.string().optional(),                // honeypot: aceita qualquer valor, verificado manualmente abaixo
})

export async function inscrever(formData: FormData) {
  const raw = Object.fromEntries(formData)
  const parsed = schema.safeParse(raw)

  if (!parsed.success) return { error: 'invalid' }
  if (parsed.data.website) return { success: true }          // honeypot: bot preenche campo oculto → silêncio (simula sucesso)

  // Validar dígitos verificadores do CPF
  if (!cpfValido(parsed.data.cpf)) return { error: 'invalid_cpf' }

  // Hash do CPF
  const cpfHash = createHash('sha256')
    .update(parsed.data.cpf + process.env.SUPABASE_CPF_SALT)
    .digest('hex')

  // Remover máscara do telefone (armazenar apenas dígitos)
  const telefoneLimpo = parsed.data.telefone.replace(/\D/g, '')

  // Inserção atômica via RPC
  const { data, error: rpcError } = await supabaseService.rpc('inscrever_atleta', {
    p_nome: parsed.data.nome,
    p_email: parsed.data.email,
    p_telefone: telefoneLimpo,
    p_cpf_hash: cpfHash,
    p_sexo: parsed.data.sexo,
    p_peloton: parsed.data.peloton,
  })

  if (rpcError) {
    console.error('[inscrever] RPC error:', rpcError.message)
    return { error: 'generic' }
  }

  if (data?.error === 'peloton_full') return { error: 'peloton_full' }
  // 'duplicate' cobre tanto email quanto cpf_hash (ambos UNIQUE).
  // A mensagem exibida será genérica: "Você já possui um cadastro."
  if (data?.error === 'duplicate') return { error: 'duplicate' }
  if (!data?.success) return { error: 'generic' }

  revalidatePath('/')
  return { success: true }
}
```

---

## 7. Utilitário CPF (`lib/cpf.ts`)

```ts
// lib/cpf.ts
export function cpfValido(cpf: string): boolean {
  // cpf já deve ter exatamente 11 dígitos (validado pelo schema Zod)
  if (/^(\d)\1{10}$/.test(cpf)) return false  // rejeita sequências iguais (ex: 11111111111)

  let soma = 0
  for (let i = 0; i < 9; i++) soma += parseInt(cpf[i]) * (10 - i)
  let d1 = (soma * 10) % 11
  if (d1 === 10 || d1 === 11) d1 = 0
  if (d1 !== parseInt(cpf[9])) return false

  soma = 0
  for (let i = 0; i < 10; i++) soma += parseInt(cpf[i]) * (11 - i)
  let d2 = (soma * 10) % 11
  if (d2 === 10 || d2 === 11) d2 = 0
  return d2 === parseInt(cpf[10])
}
```

---

## 8. Animações

| Animação | Detalhes |
|----------|----------|
| Loader lift | `translateY(-100%)`, 0.65s linear, delay 0.8s |
| Hero stagger | fade-in, 50ms delay por item, `opacity 0.45s linear` |
| Hero hover | `translateX(1.5rem)`, `cubic-bezier(0.34, 0.19, 0.15, 1)`, 0.4s |
| Selection | `background: #ff2c03; color: #000` |
| Transition global | `background-color 0.25s, color 0.25s` |

---

## 9. Responsividade

| Breakpoint | Ajuste |
|------------|--------|
| Mobile ≤767px | `--pwx: 1rem`, `padding-top: 11rem`, header full-width |
| Tablet ≤1179px | header 100% largura |
| Desktop ≤1439px | header 100% largura |
| Desktop 1440px+ | header 65% largura, indentação completa |

---

## 10. Deploy

- **Plataforma:** Vercel (suporte nativo Next.js 14 + Server Actions)
- **Env vars:** configurar no painel Vercel (todas as 5 variáveis listadas na Seção 5)
- **Supabase:** projeto gratuito suficiente (≤100 inscrições)
- **Assets:** logos baixadas e versionadas em `public/` durante setup inicial

---

## 11. Decisões de Design Documentadas

| Decisão | Justificativa |
|---------|---------------|
| Loader sem localStorage | Simplicidade; comportamento aceitável para LP de evento |
| CPF hasheado, não criptografado simetricamente | Suficiente para evitar exposição, e permite verificar duplicatas sem armazenar o dado |
| Contraste laranja/preto abaixo WCAG AA | Identidade visual da marca; mitigado com branco para textos críticos |
| Sem email de confirmação | Fora do escopo v1 |
| Sem CAPTCHA (apenas honeypot) | 100 vagas limitam o impacto; adicionar Turnstile se houver abuso |
| `duplicate` não distingue email vs CPF | A Postgres function captura unique_violation de ambas as constraints com o mesmo handler; distinção exigiria dois blocos EXCEPTION separados — complexidade não justificada em v1. Mensagem genérica: "Você já possui um cadastro." |
| Contagem de vagas via service role (não anon) | RLS bloqueia SELECT para anon; usar service role para aggregate count não expõe PII (apenas contagem) |
| `LOCK TABLE SHARE ROW EXCLUSIVE MODE` na Postgres Function | `FOR UPDATE` é inválido em queries com aggregate (`COUNT(*)`). Usando lock de tabela para serializar inserts concorrentes. Mais conservador que o necessário para 100 vagas, mas correto e simples |
| Telefone armazenado como dígitos puros | Facilita exportações e integrações futuras; desmaskerar no submit antes de enviar ao servidor |
| `supabase-anon.ts` não criado | Toda leitura usa service role devido ao RLS total; cliente anon não tem uso nesta versão |
