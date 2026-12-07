# Identidade visual do Link’n See

O Link’n See encurta URLs e, para links criados com uma conta, compara acessos por canal. A interface pública privilegia a tarefa de encurtar. Na área autenticada, a hierarquia destaca as métricas, a lista de links e as ações de gerenciamento.

## Paleta

A proporção 60 / 30 / 10 orienta o peso visual. Use azul-marinho `#11263B` na base, verde-petróleo `#007A70` na navegação e lima `#D1F45A` nas ações principais. Em fundos escuros, use branco para texto principal e cinza azulado claro para texto secundário. Nos campos e botões lima, use texto azul-marinho.

### Degradês

Os seis estilos do Figma correspondem às variáveis do [tema Tailwind](../../src/app/globals.css). Use a direção de 135° e mantenha o degradê suave em superfícies de leitura. Campos e botões têm degradês próprios, com contraste entre texto e fundo nos dois extremos.

| Estilo     | Classe Tailwind          | Uso                                                                  |
| ---------- | ------------------------ | -------------------------------------------------------------------- |
| Fundo      | `bg-gradient-page`       | Telas públicas e autenticadas, cabeçalhos neutros e navegação ativa. |
| Navegação  | `bg-gradient-navigation` | Barra lateral e cabeçalho da visão geral. Com texto branco.          |
| Superfície | `bg-gradient-surface`    | Cartões, tabelas, painéis, modais e ações secundárias.               |
| Destaque   | `bg-gradient-hero`       | Encurtador público e títulos de seção que orientam a tarefa.         |
| Campo      | `bg-gradient-field`      | Entradas e URLs prontas para copiar, com texto azul-marinho.         |
| Ação       | `bg-gradient-action`     | Botão principal, com texto azul-marinho.                             |

Os tons de marca preservam a distinção entre áreas e ações. As séries dos gráficos, os rótulos e os divisores usam cores sólidas. [Critério de contraste para texto](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html) · [Critério de contraste para elementos gráficos](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html)

### Cores das estatísticas

Use `--color-chart-total` para o total consolidado e `--color-chart-series-1` a `--color-chart-series-3` para comparar variações. Na campanha de exemplo, essa ordem corresponde a Instagram, LinkedIn e WhatsApp. Mantenha a cor atribuída a cada variação ao ordenar ou filtrar os dados. Identifique as séries por nome e, quando houver sobreposição de linhas, também por traço ou marcador.

## Fluxos e conteúdo

- **Início público.** Priorize um campo central para a URL de destino e a ação “Encurtar link”. Mostre o link gerado com uma ação de copiar. Os links criados sem conta ficam fora de “Meus links”.
- **Entrar e cadastrar.** Ofereça Google e e-mail com senha. No cadastro por e-mail, mostre a etapa de verificação. Na recuperação, dê uma confirmação genérica do envio de instruções.
- **Meus links.** Mostre nome, link curto, destino, número de variações e acessos filtrados. Use a linha inteira para abrir as variações daquele link.
- **Variações.** Identifique o link principal e seu destino uma vez. Cada variação mostra canal, descrição, link curto e acessos filtrados. Para criar uma variação, peça nome do canal e descrição opcional. O destino vem do link principal.
- **Modais.** Posicione “Fechar” no canto superior direito. Dê um nome de ação ao controle de copiar e mostre a confirmação junto ao link.

[Protótipo interativo no Figma](https://www.figma.com/proto/VmDkBOeV2QB2V2eIGHRRfP/Link-n-See?node-id=19-46&scaling=scale-down)

## Tipografia

**Inter Variable** para a interface e a marca. A família oferece ajustes ópticos para textos pequenos e numerais tabulares para alinhar as colunas de métricas. Use peso 400 para texto corrido, 500 para rótulos, 600 para valores e subtítulos e 700 para títulos. [Família Inter](https://rsms.me/inter/)

| Aplicação                | Tamanho / entrelinha | Peso    |
| ------------------------ | -------------------- | ------- |
| Eixos e legendas         | 12 / 16 px           | 500     |
| Tabelas e filtros        | 14 / 20 px           | 400–500 |
| Texto corrido            | 16 / 24 px           | 400     |
| Título de seção          | 20 / 28 px           | 600     |
| Título de página         | 28 / 36 px           | 700     |
| Métrica em destaque      | 32 / 40 px           | 600     |
| Título da página inicial | 40–54 / 48–64 px     | 700     |

Em totais, percentuais, séries e colunas numéricas, aplique numerais tabulares (`tabular-nums` no Tailwind), alinhe colunas à direita e formate os números em português do Brasil.

## Marca

O olho de elos representa o endereço e a visualização dos acessos. A assinatura horizontal usa Inter 700 convertida em curvas.

| Aplicação                  | Arquivo                                                                    | Uso                                                                             |
| -------------------------- | -------------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| Assinatura em fundo claro  | [Logo para superfícies claras](../../public/brand/logo-linknsee.svg)       | Olho verde-petróleo e nome azul-marinho.                                        |
| Assinatura em fundo escuro | [Logo para superfícies escuras](../../public/brand/logo-linknsee-dark.svg) | Olho lima e nome branco.                                                        |
| Ícone quadrado             | [Ícone da marca](../../public/brand/icon-linknsee.svg)                     | Olho azul-marinho sobre lima para avatares, ícones de app e espaços sem o nome. |
| Ícone da aba               | [Favicon](../../src/app/favicon.ico)                                       | Versão do ícone quadrado em 16, 32 e 48 px, usada pelo Next.js.                 |

No cabeçalho escuro do protótipo, o selo de 46 px acompanha o nome branco em 28 px. Use uma das assinaturas horizontais quando houver espaço para apresentar o nome.
