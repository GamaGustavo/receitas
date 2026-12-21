# Padrão de Páginas de Receitas
**Site:** `receitas.gamagustavo.com.br` · **Versão:** 1.0 · **Dez/2026**
**Local sugerido no repo:** `docs/padrao-receitas.md`
**Implementação de referência:** `/Peru_natal/` (Peru de Natal 2.0 — versão com calculadora integrada)

---

## 1. Objetivo

Definir a estrutura, o estilo e o comportamento padrão de **todas** as páginas de receita do site, para que qualquer receita nova:

1. siga a mesma sequência de seções (Calculadora → Ingredientes → Modo de fazer → Cronograma);
2. tenha as quantidades de ingredientes e passos **derivadas da calculadora**;
3. mantenha identidade visual própria, mas dentro do mesmo sistema de design;
4. esteja sempre conectada à **página inicial** (hub de receitas), que é a referência central do site.

Cada página é **um único arquivo `index.html` autocontido** (HTML + CSS + JS inline, sem dependências além do Google Fonts). Isso garante que qualquer receita funcione em qualquer subpath sem build.

---

## 2. Arquitetura do site

```
receitas/                        ← repo público, GitHub Pages (branch main, raiz)
├── index.html                   ← PÁGINA INICIAL (hub) — ver §3
├── CNAME                        ← receitas.gamagustavo.com.br (não remover)
├── docs/
│   └── padrao-receitas.md       ← este documento
├── Peru_natal/
│   └── index.html               ← Peru de Natal 2.0 (referência do padrão)
└── Peru_marinado/
    └── index.html               ← Salmoura do Bubu (pendente de adequação — ver §9)
```

| URL | Conteúdo |
|---|---|
| `https://receitas.gamagustavo.com.br/` | Página inicial (hub) |
| `https://receitas.gamagustavo.com.br/Peru_natal/` | Receita: Peru de Natal 2.0 |
| `https://receitas.gamagustavo.com.br/Peru_marinado/` | Receita: Salmoura do Bubu |

**Regras de arquitetura:**

- **Uma pasta por receita**, contendo apenas `index.html` (assets extras só se inevitáveis).
- Nomes de pasta são **case-sensitive** na URL. Receitas existentes mantêm `Peru_natal` e `Peru_marinado`; receitas novas usam `snake_case` com inicial maiúscula (ex.: `Chester_citrico`) para consistency visual da URL.
- **Todos os links de navegação entre páginas são relativos** (`../`, `./Pasta/`). Nunca usar caminho absoluto `/...`: assim o site funciona tanto no domínio customizado quanto no preview `usuario.github.io/receitas/`.
- Links internos da própria receita são apenas âncoras (`#calculadora`, `#passo-3`).
- Deploy: `git push` na `main` → publicação automática (~1 min). O arquivo `CNAME` da raiz é parte do deploy e não pode ser removido.

---

## 3. Página inicial (hub) — a referência central

A `index.html` da raiz é o **ponto de entrada e de retorno** de todo o site. Ela não é uma receita: é o índice que apresenta e distribui para as receitas.

### 3.1 Contrato da página inicial

| Item | Regra |
|---|---|
| Título | `Receitas · gamagustavo` |
| Conteúdo | Um card por receita publicada, na ordem definida pelo mantenedor |
| Link do card | Relativo: `./Nome_da_pasta/` |
| Visual | Mesma base escura do sistema (§6), tipografia display + body, cards com hover de elevação e borda accent |
| Rodapé | Assinatura do projeto + link para o GitHub do repo (opcional) |

**Card canônico de receita (estrutura mínima):**

```html
<a class="card" href="./Peru_natal/">
  <div class="t">🦃 Peru de Natal 2.0 — Bruno Salomão</div>
  <div class="d">Manteiga sob a pele, calculadora por peso, ponto aos 68 °C e cronograma da ceia.</div>
</a>
```

Cada card tem: **título** (nome + autor/origem), **descrição de uma linha** (o que torna a receita interessante) e o **href relativo**. Emojis/ícone são bem-vindos como identidade rápida.

### 3.2 Links de retorno obrigatórios (em TODA página de receita)

Toda receita **deve** referenciar a página inicial em três pontos:

1. **Brand da navbar** — o logo/nome do site aponta para o hub, não para o topo da própria página:

```html
<a class="brand" href="../" aria-label="Todas as receitas — página inicial">
  <span class="brand-mark"><!-- ícone --></span>
  <span>Receitas<small>gamagustavo.com.br</small></span>
</a>
```

2. **Primeiro item da navegação** — link explícito de volta:

```html
<a class="nav-link nav-home" href="../">← Receitas</a>
```

3. **Rodapé** — link textual de retorno:

```html
<a class="foot-top" href="../">← todas as receitas</a>
```

> O nome da receita pode aparecer como subtítulo do hero/kicker, mas o **brand é do site**, não da receita. O hub é sempre o destino do brand.

### 3.3 Ao publicar receita nova

A publicação só está completa quando o **card correspondente existir na página inicial**. Receita sem card no hub é considerada não publicada.

---

## 4. Estrutura obrigatória da página de receita

Sequência canônica de blocos, de cima para baixo:

| # | Bloco | `id` | Ghost/kicker | Título padrão | Obrigatório |
|---|---|---|---|---|---|
| 0 | Navbar fixa | `nav` | — | links: ← Receitas · Calculadora · Ingredientes · Modo de fazer · Cronograma | ✅ |
| 1 | Hero | `topo` | kicker com autor/origem | nome da receita em display grande | ✅ |
| 2 | Faixa marquee | — | — | ingredientes-chave em loop | ✅ |
| 3 | **Calculadora** | `calculadora` | `01` | "Calculadora do/de [proteína]" | ✅ |
| 4 | **Ingredientes** | `ingredientes` | `02` | **"Separe tudo antes de [ação da receita]"** | ✅ |
| 5 | **Modo de fazer** | `preparo` | `03` | "Modo de fazer, em N passos" | ✅ |
| 6 | Módulos opcionais | semântico (`regras`, `termometro`…) | `★` | livre | ⬜ |
| 7 | **Cronograma** | `cronograma` | `04` | "O cronograma [da ceia/do assado]" | ✅ |
| 8 | CTA final + créditos | `salvar` | — | "Salva pra [ocasião]" + copiar/imprimir/compartilhar + fontes | ✅ |
| 9 | Footer | — | — | crédito da transcrição + link `← todas as receitas` | ✅ |

**Regras da sequência:**

- A ordem **01 → 02 → 03 → 04 é fixa** e não pode ser reordenada por receita.
- Módulos opcionais (ex.: simulador de termômetro, regras de ouro, ciência dos ingredientes) entram **entre o Modo de fazer e o Cronograma**, com ghost `★` — eles não consomem a numeração do núcleo.
- Divisores (`.divider`) separam os blocos principais.
- A navbar lista apenas o núcleo (opcionais podem entrar se couberem, na posição correta). O estado ativo acompanha a seção visível (IntersectionObserver).
- Âncoras respeitam a altura da navbar: `[id]{scroll-margin-top:calc(var(--nav-h) + 18px)}` com `--nav-h` medido via JS.

### 4.1 Requisitos por bloco

**Hero** — kicker (autor · canal/origem · aula/fonte), H1 em duas linhas com a segunda em gradiente de texto, subtítulo com a promessa da receita, nota manuscrita (fonte hand), badges-pílula com os números-assinatura, 2 CTAs (`Calcular meu [item]` → `#calculadora`; secundário → `#ingredientes`), e **ilustração SVG artesanal do prato/técnica** com microanimações (vapor, bolhas, brilho). Entrada encenada (`.rise` com `--d` escalonado).

**Calculadora** — ver contrato de dados (§5). Painel de controles à esquerda; visual SVG reativo + cards de resultado à direita; régua de referência com as regras originais da receita; chips de contexto; resumo copiável; nota de segurança alimentar quando aplicável.

**Ingredientes ("Separe tudo antes de…")** — checklist com progresso persistido; grupos em cards (base/gordura, temperos, aromáticos…); **quantidades ligadas à calculadora** (§5); pílula ao vivo com o resumo (`🦃 X kg · 🧈 Y g · 🔥 tempo`); selo de modo (`✓ valores da aula` vs `⚖️ adaptado — ajustar na calculadora ↑` com link para `#calculadora`); linha de equipamento; itens fixos da receita original marcados como "fixo, como na aula".

**Modo de fazer** — passos numerados em cards, agrupados por fase (Preparo / Fogo / Mesa ou equivalentes); aside sticky com anel de progresso, "próximo passo" e reset com desfazer; **números dos passos ligados à calculadora**; passos críticos com estilo de aviso (`.warn-step`) e chips de perigo quando houver risco (ex.: fígado fora, sem papel-alumínio).

**Cronograma** — input `datetime-local` ("quando vai pra mesa?") + chips rápidos de data; cálculo de trás pra frente a partir do horário de servir usando os tempos da calculadora; contagem regressiva ao vivo (intervalo de 1 s); linha do tempo com faixas por fase + legenda; cards de marco com destaque da fase atual; chip da navbar com contagem para o evento.

**CTA final** — crédito à fonte original (autor, canal, links reais), botões **Copiar receita completa** (texto gerado com os valores atuais da calculadora), **Imprimir/PDF** e **Compartilhar** (Web Share API com fallback de cópia).

---

## 5. Contrato de dados — a calculadora é a fonte de verdade

### 5.1 Fluxo

```
estado.calc  ──►  compute()  ──►  renderCalc()
                                   ├─► resultados da calculadora (#r*)
                                   ├─► visual SVG (escala/nível/tempo)
                                   ├─► ingredientes (#ing*)   ← obrigatório
                                   ├─► passos (#s<N>*)        ← obrigatório
                                   ├─► resumo de impressão (#printSummary)
                                   └─► renderPlan()           ← cronograma recalcula junto
```

- Toda mudança de controle chama `renderCalc()` — nunca atualizar uma seção isoladamente.
- `renderPlan()` lê o resultado da calculadora (tempos/peso), então mexer no peso atualiza o cronograma na hora.
- Leitores de tela: um único `#calcSpeak` (`aria-live="polite"`, `.sr-only`) atualizado no evento `change` (não no `input`).

### 5.2 Convenção de IDs

| Prefixo | Onde | Exemplos |
|---|---|---|
| `r*` | resultados da calculadora | `rTime`, `rButter`, `rSalt`, `rExtra` |
| `ing*` | spans de quantidade nos ingredientes | `ingButter`, `ingSalt`, `ingTomilho`, `ingLivePill`, `ingMode` |
| `s<N>*` | spans de quantidade no passo N | `s2Butter`, `s4Pan`, `s8Time` |
| `m*` / `card*` | marcos e cards do cronograma | `mPrep`, `mIn`, `cardOut` |
| fixos | infraestrutura | `printSummary`, `calcSpeak`, `navChip`, `toasts` |

### 5.3 Estado e persistência

```js
state = {
  ing:   Set,                       // ingredientes marcados
  steps: Set,                       // passos concluídos
  calc:  { /* peso, opções… */ },   // fonte de verdade
  serve: 'YYYY-MM-DDTHH:mm',        // evento do cronograma
  // opcionais por receita (ex.: unitF)
}
```

- localStorage com namespace **`<slug>.v1.<chave>`** (ex.: `peru2.v1.calc`, `bubu.v1.ing`). Slugs atuais: `peru2` (Peru_natal), `bubu` (Peru_marinado).
- Leitura/escrita sempre com `try/catch` (modo privado não pode quebrar a página).
- Estado restaurado no load **sem** disparar celebrações.

### 5.4 Formatadores (pt-BR)

| Função | Regra | Exemplo |
|---|---|---|
| números | `Intl.NumberFormat('pt-BR')`, vírgula decimal | `1,8 kg` |
| frações de colher | arredondar ao ¼ mais próximo, mínimo ¼; usar `¼ ½ ¾` | `1 ½ col. chá` |
| plural de colher | "colher(es) de chá bem cheia(s)" conforme valor | `2 col. chá bem cheias` |
| tempo | `h` + minutos com 2 dígitos, sem `min` | `5h30`, `2h` |
| data/hora | `dia-semana, DD mmm · HHhMM` | `qui, 24 dez · 21h00` |

### 5.5 Mínimos do painel de controles

Slider com preenchimento reativo **+** steppers `−/+` **+** presets (incluindo o preset "receita original") **+** reset com toast de desfazer **+** "copiar minha versão". Opcionais conforme a receita: toggles (escalar temperos, arredondar), segmented (ex.: 1½ vs 2 barras), unidade °C/°F. Todo controle aplica na hora — nada de botão "aplicar".

### 5.6 Regras de escala

- As fórmulas/regras da fonte original ficam **exibidas** no bloco da calculadora (régua de referência) e são a base do `compute()`.
- Quando a receita original define quantidades fixas (ex.: mirepoix), elas **não escalam** e são rotuladas como fixas.
- Badge de conferência: quando os controles reproduzem exatamente a receita original, mostrar selo `✓ bate com a aula/vídeo`.

---

## 6. Padrão visual

### 6.1 Tokens (estrutura fixa, paleta por receita)

Toda página define os mesmos **nomes** de token; os **valores** mudam conforme o assunto da receita (a paleta nasce do prato — forno/manteiga, marinada/pinheiro, etc.):

```css
:root{
  /* base escura derivada do assunto (5 tons) */
  --bg-950 … --bg-600;
  /* texto */
  --cream; --cream-soft; --muted; --faint;
  /* acento dominante + variações (cor-assinatura da receita) */
  --accent; --accent-2; --accent-deep; --accent-ink;
  /* acentos de apoio (2–3 cores vivas do assunto) */
  --ember…  --herb…  --steel…  /* nomes livres, papéis fixos */
  /* semânticas — significado FIXO em todo o site */
  --ok;      /* sucesso / ponto certo / janela perfeita */
  --warn;    /* atenção / prazo apertado */
  --danger;  /* erro / cru / passou do ponto / descarte */
  --info;    /* neutro informativo */
  /* linhas, superfícies, raios, movimento */
  --line; --line-strong; --card; --r-lg:22px; --r-md:16px;
  --ease:cubic-bezier(.22,.9,.3,1);
  --nav-h; --scrollY;   /* medidos via JS */
}
```

**Regras de paleta:** fundo sempre escuro e tingido pelo assunto (nunca preto puro); um acento dominante claro o suficiente para texto sobre o fundo; contraste mínimo **4.5:1** para texto; botões primários usam gradiente do acento com texto `--accent-ink` escuro.

### 6.2 Tipografia

| Papel | Regra | Exemplos em uso |
|---|---|---|
| Display (H1/H2/números) | Google Fonts com personalidade, peso 800–900 | Bricolage Grotesque, Fraunces |
| Body/UI | sans legível, 400–700 | Instrument Sans, Space Grotesk |
| Hand (notas do chef) | manuscrita, usada com parcimônia | Caveat |

Sempre com fallbacks (`Georgia, serif` / `system-ui` / `cursive`) e `display=swap`. H2: `clamp(2rem, 4.6vw, 3.3rem)`. Números tabulares (`font-variant-numeric:tabular-nums`) em tudo que atualiza.

### 6.3 Inventário de componentes (usar os mesmos em toda receita)

Navbar fixa com blur + estado ativo · pílulas/badges · botões (`primário gradiente`, `ghost`, `sm`, `icon-btn`) · cards com hover de borda · kicker com traço · ghost numérico gigante · marquee inclinado com pausa no hover · checklist com box custom + barra de progresso · step cards com selo de concluído e variante de aviso · aside sticky com anel de progresso · sliders com track preenchido + steppers · switches · presets/segmented · cards de resultado com filete colorido por tipo · régua de fórmulas tracejada · timeline com faixas + legenda · cards de marco · contagem regressiva display · toasts com ação de desfazer · confetti de celebração.

### 6.4 Fundo e movimento

- Fundo em camadas: gradiente radial multi-parada + 3 blobs aurora animados (40–60 s) + **grão** (SVG turbulence, opacidade ~0.05) + partículas temáticas (neve na marinada, brasas no forno).
- Parallax sutil via `--scrollY` (rAF-throttled, só `transform/opacity`).
- Reveals por IntersectionObserver com stagger `--d`; entrada do hero encenada.
- **`prefers-reduced-motion`**: desliga partículas/animações/parallax e revela tudo; `noscript` revela o conteúdo.
- Scrollbar custom na paleta (webkit + Firefox), incluindo regiões com scroll próprio (nav mobile).

---

## 7. Interações obrigatórias

| Interação | Regra |
|---|---|
| Persistência | checklist, passos, calculadora e data do evento salvos no namespace da receita |
| Desfazer | toda ação destrutiva (limpar lista, reiniciar passos, reset da calculadora) gera toast com **desfazer** |
| Celebração | confetti + toast ao completar checklist, todos os passos, ou atingir o ponto ideal do simulador |
| Copiar | Clipboard API com fallback `execCommand`; texto sempre gerado dos **valores atuais** |
| Imprimir | `@media print` próprio: fundo branco, sem cromo interativo (`.no-print`), checkboxes imprimíveis, `#printSummary` com a adaptação atual visível só no papel |
| Compartilhar | `navigator.share` com fallback "copiar link" + toast |
| Acessibilidade | `:focus-visible` no acento; labels reais; `aria-pressed` nos toggles de passo; `role=progressbar` com `aria-valuenow`; alvos de toque ≥ 38 px |
| Resiliência | zero dependências JS externas; guards em localStorage/clipboard/share; um único `setInterval` (cronograma); rAF cancelável em animações de simulação |

---

## 8. SEO e metadados

```html
<title>[Nome da receita] — [Autor] · [Origem]</title>
<meta name="description" content="[resumo com os números-assinatura da receita]">
<meta name="theme-color" content="[--bg-950 da receita]">
<link rel="canonical" href="https://receitas.gamagustavo.com.br/[Pasta]/">
<link rel="icon" href="data:image/svg+xml,[emoji da receita]">
```

Idioma `pt-BR` sempre. Créditos e links da fonte original (canal, site, redes) no CTA final — nunca inventar links; usar apenas os citados na fonte.

---

## 9. Implementações de referência

| Página | Sequência §4 | Ingredientes ligados à calculadora | Links p/ hub §3.2 | Status |
|---|---|---|---|---|
| `/Peru_natal/` | ✅ (opcionais ★ entre 03 e 04) | ✅ | ❌ brand aponta p/ `#topo` | **Referência** — falta só adequar os 3 links de retorno |
| `/Peru_marinado/` | ❌ (ingredientes antes da calculadora) | ❌ (lista fixa do vídeo) | ❌ | **Migrar**: reordenar p/ 01–04, ligar `renderCalc()` aos `#ing*`/`#s<N>*`, adicionar links de retorno |

Ao migrar a marinada: manter a paleta pinheiro/salmoura e a matemática percentual (4%/2% + 2%/1% + 1%/0,2%) como regras da calculadora; o cronograma existente (janela 24–48 h) já está no espírito do §4.1.

---

## 10. Publicando uma nova receita — passo a passo

1. **Transcrever a fonte** e extrair: regras de escala, tempos, temperaturas/pontos, itens fixos e Avisos críticos.
2. **Criar a pasta** `Nome_da_receita/` com `index.html` único, copiando o esqueleto da página de referência (`/Peru_natal/`).
3. **Definir a paleta da receita** dentro da estrutura de tokens (§6.1) e trocar display/body se quiser identidade própria.
4. **Implementar `compute()`** com as regras da fonte e ligar `renderCalc()` a resultados, ingredientes, passos e cronograma (§5).
5. **Escrever o conteúdo** na sequência fixa §4, com "Separe tudo antes de [ação]" e os avisos críticos em `.warn-step`.
6. **Adicionar os 3 links de retorno ao hub** (§3.2) e conferir âncoras/estados da navbar.
7. **Registrar o card na página inicial** (§3.1) — sem isso a receita não está publicada.
8. **Validar**: reduzir movimento, imprimir, copiar, compartilhar, persistência após reload, e as URLs no domínio customizado.
9. **Commit + push** na `main` e conferir o deploy na aba Actions.

---

## 11. Revisão dos passos (conclusão)

Recapitulando o padrão de ponta a ponta: o site é um repo único no GitHub Pages em que **a página inicial é o hub** — todo brand, primeiro item de nav e rodapé das receitas apontam para ela via links relativos, e toda receita publicada tem card lá. Dentro de cada receita, a sequência é sempre **01 Calculadora → 02 "Separe tudo antes de…" → 03 Modo de fazer → 04 Cronograma**, com módulos opcionais marcados com ★ entre o 03 e o 04. A calculadora é a fonte de verdade: um único `renderCalc()` propaga peso, quantidades e tempos para ingredientes, passos e cronograma, com estado persistido em `<slug>.v1.*` e formatação pt-BR padronizada. O estilo compartilha a mesma estrutura de tokens, componentes e movimento, mudando apenas a paleta e as fontes conforme o assunto da receita. Publicar, por fim, significa seguir os nove passos da §10 — da transcrição ao card no hub e ao push que dispara o deploy.
