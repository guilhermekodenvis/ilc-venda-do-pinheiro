# Design brief — I Love Cannabis · Venda do Pinheiro

**Objetivo único da página:** levar quem chega (sobretudo via telemóvel, vindo do Google/Instagram)
a visitar a loja — ligar, pedir direções ou falar no Instagram.

**Conceito:** *botica botânica ao entardecer*. A página lê-se como o interior da loja:
paredes verde-pinho, rótulos de papel creme, luz âmbar. A metáfora que governa tudo é o
**coração-folha** — "I Love C🌿" — amor + planta, do logotipo ao marcador de secção.

**Paleta (committed):**
- `--pinho  #12271A` — fundo profundo
- `--pinho-2 #1A3524` — superfícies elevadas
- `--salva  #9DBF9E` — line-art, texto secundário
- `--creme  #F3EDDF` — texto sobre escuro; secção "Visita" invertida (papel)
- `--ambar  #E0A458` — acento reservado: CTA primário, estrelas, estado "aberto"

**Tipografia:** Young Serif (display — quente, de rótulo de botica) + Instrument Sans (corpo/UI).
Escala fluida com `clamp()`.

**Assinatura:** o coração em line-art com uma folha de 7 folíolos dentro, que se
auto-desenha no carregamento (stroke-dashoffset). Eco: pílula "Aberto agora / Fechado"
calculada ao vivo no fuso Europe/Lisbon.

**Motion:** uma coreografia de entrada no hero (type rise + desenho da folha), reveals
discretos ao scroll, ticker de categorias. Tudo com easing próprio
`cubic-bezier(.16,1,.3,1)` e desligado com `prefers-reduced-motion`.

**O que a página tem de provar:** que uma loja de bairro pode parecer premium sem perder
a proximidade — e que dá para confiar (críticas reais, morada real, horário real, zero
promessas médicas).

**Dados reais usados (verificados 2026-07-12 na ficha Google / Instagram @ilcbrandvp):**
- Morada: R. Casal dos Ninhos 5 1-A, 2665-536 Venda do Pinheiro
- Telefone: 963 206 142
- Horário: Seg–Sex 12:00–20:00 · Sáb 10:00–18:00 · Dom fechado
- Google: 5,0★ · 51 críticas
- Slogan da marca: "A escolha natural de quem exige o melhor!"
- Marca-mãe: ilovecannabis.pt · IG da loja: @ilcbrandvp · 18+
