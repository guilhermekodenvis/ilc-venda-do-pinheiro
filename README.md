# I Love Cannabis · Venda do Pinheiro — Landing Page

Landing page de alta conversão para a loja **I Love Cannabis** de Venda do Pinheiro (Mafra, Portugal).

- **Stack:** HTML/CSS/JS puro, um único ficheiro (`index.html`). Zero dependências, zero build,
  zero imagens — toda a arte é SVG procedural. Fontes (Young Serif + Instrument Sans) via Google Fonts.
- **Conversão:** CTA duplo (direções + chamada), prova social real (5,0★ · 51 críticas Google),
  estado "Aberto/Fechado" calculado ao vivo (fuso Europe/Lisbon), barra fixa mobile
  Ligar / Direções / Instagram, FAQ, mapa embebido e schema.org `Store` para SEO local.
- **Acessibilidade/performance:** contraste AA, `prefers-reduced-motion`, `focus-visible`,
  alvos de toque ≥44px, sem scroll horizontal a 390/1440, zero erros de consola.

## Desenvolvimento

É um site estático — basta servir a pasta:

```bash
npx serve .
```

## Deploy

Qualquer host estático. Na Vercel: importar o repositório, framework preset **Other**,
sem build command, output = raiz.

## Dados da loja (verificados 2026-07-12)

- R. Casal dos Ninhos 5 1-A, 2665-536 Venda do Pinheiro
- Tel: 963 206 142 · Instagram: [@ilcbrandvp](https://www.instagram.com/ilcbrandvp/)
- Seg–Sex 12:00–20:00 · Sáb 10:00–18:00 · Dom fechado
- Marca-mãe: [ilovecannabis.pt](https://www.ilovecannabis.pt)

Ver [BRIEF.md](BRIEF.md) para o brief de design completo.
