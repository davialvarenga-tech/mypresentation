# DESIGN.md — Regras de gosto da landing page Davi Alvarenga

> Decisões de gosto registradas para que a próxima sessão não repita erros. Cada regra tem o porquê e a fonte da correção.

## Surfaces

- **Fundo da página é claro (`--bg: #ffffff`)**, nunca escuro. Pedido explícito do usuário: paletas escuras prejudicam a leitura e o visual comercial.
- **Cartões/secão usam superfícies leves (`--surface: #f8fafc`, `--surface-2: #f1f5f9`)** com borda sutil (`--line: #e2e8f0`). Nunca sombras pretas pesadas.
- **Navbar translúcido** (`backdrop-filter: blur()` + `rgba(255,255,255,.85)`), nunca opaco escuro. (apple-design: materiais leves apontam hierarquia sem roubar foco.)

## Color

- **Accent principal é azul tecnológico (`--accent: #0ea5e9`)**, com hover `--accent-strong: #0369a1` e fundo sutil `--accent-soft: #e0f2fe` para chips/etiquetas. Remete a tecnologia, contraste excelente sobre branco e superfícies claras.
- **Texto primário é escuro (`--ink: #0f172a`)**, nunca cinza claro sobre fundo escuro. Garante boa leitura.
- **Texto secundário é `--muted: #64748b`**, usado apenas para rótulos secundários e metadados.
- Nunca usar hex puro fora de tokens. Cor de destaque só em accent e seus derivados.

## Typography

- **Títulos: `Space Grotesk`**, tamanho responsivo com `clamp()`, `line-height` apertado (1.02–1.1), `letter-spacing` negativo em texto grande (`-0.04em` a `-0.07em`). (apple-design: tracking size-specific.)
- **Corpo: `Inter`**, `line-height: 1.6`, `letter-spacing` perto de zero. Nunca tamanho fixo abaixo de 16px no corpo.
- Hierarquia construída com peso + tamanho + leading como conjunto, não tamanho sozinho.

## Spacing & layout

- Seções com padding vertical generoso (`112px` desktop, `77px` mobile) e borda superior sutil (`--line`) para separar seções sem caixas pesadas.
- `wrap` com `max-width: 1240px` e margens laterais responsivas (`calc(100% - 48px)` desktop, `calc(100% - 36px)` mobile).
- Grid de serviços com colunas proporcionais, nunca larguras fixas em px para texto.

## Motion

- **Reveal de seções**: `opacity` + `translateY(10px)` curto, `ease-out` 500–600ms, stagger de 80–120ms entre itens de uma mesma lista (emil-design-eng: enter com `scale(0.95)`+`opacity`, nunca `scale(0)`).
- **Botões**: `:active` com `transform: scale(0.97)`, duração 160ms, easing `cubic-bezier(0.23, 1, 0.32, 1)`. Feedback instantâneo na pressão.
- **Nunca** animar ações de teclado/teclas (menu mobile toggle fica sem animação de entrada).
- `prefers-reduced-motion`: substituir slides por cross-fade curto (200ms) e remover movimento.

## Accessibility

- Foco visível (`:focus-visible`) com outline em accent (`--accent-strong`), offset 4px.
- Botões e links com estados `:hover`/` :active` visíveis.
- Hover animations gated por `@media (hover: hover) and (pointer: fine)` (evitar falsos positivos em touch).

<!-- Decisões tomadas na sessão de refatoração (2026-12-22): paleta clara, azul tecnológico como accent, copy reposicionado para pessoa física atendendo comércio local, 5 serviços ao invés de 3 pacotes rígidos. -->
