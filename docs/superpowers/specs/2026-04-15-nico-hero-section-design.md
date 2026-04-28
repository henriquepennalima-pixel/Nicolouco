---
name: Nico Hero Section
description: Hero section estática em HTML/CSS/JS puro para o produto Nico, Preguiça Viajante
type: project
---

# Hero Section — Nico, Preguiça Viajante

## Objetivo
Página de apresentação do Nico — agente de IA para viagens disponível no WhatsApp, vendido para anfitriões de Airbnb. Arquivo único `index.html`, sem frameworks externos.

## Arquivos de Origem
| Arquivo | Uso |
|---|---|
| `Fontes/Caldstone-SemiBold.otf` | Fonte principal (badges, marquee) |
| `Fontes/Caldstone-SemiBoldItalic.otf` | Headline principal |
| `Fontes/Poppins-Regular.ttf` | Corpo, subtítulos, botões |
| `NICO_Logo.png.png` | Logo abaixo da headline |
| `GIF_Nico.gif` | Conteúdo do frame na coluna direita |

## Layout

### Estrutura geral
- `100vh`, sem navbar
- 2 colunas desktop (`50% / 50%`), empilhadas no mobile (< 768px)
- Barra de marquee na base

### Coluna esquerda — `#FFF2E2`
| Elemento | Detalhe |
|---|---|
| Badge pill | Fundo `#3CA594`, texto branco, Caldstone SemiBold maiúsculas, ponto pulsante à esquerda — "Chegando em breve" |
| Linha de abertura | Poppins Regular, maiúsculas, `#4D2C1A` 60% opacidade, letter-spacing 0.12em — "VAI FAZER UMA VIAGEM?" |
| Headline | "Relaxa, eu te **ajudo.**" — Caldstone SemiBold Italic ~56px, `#4D2C1A`, com "ajudo." em `#FF751F` |
| Logo | `NICO_Logo.png.png`, max-width 260px |
| Subtítulo | Poppins 15px, `#4D2C1A` 70%, max-width 360px |
| Botão primário | Fundo `#FF751F`, texto branco, ícone WhatsApp SVG, border-radius 50px — "Falar com o Nico" |
| Botão secundário | Borda `1.5px #4D2C1A`, fundo transparente, border-radius 50px — "Ver como funciona" |
| Avatares | 3 círculos coloridos sobrepostos + "+50 anfitriões já estão na lista de espera" |

### Coluna direita — `#FF751F`
| Elemento | Detalhe |
|---|---|
| Grid de pontos | Brancos, opacidade 25%, canto superior direito (SVG ou CSS) |
| Círculo decorativo | `#4D2C1A` 15% opacidade, canto inferior esquerdo |
| Frame do GIF | `GIF_Nico.gif` em frame com fundo `#4D2C1A`, borda `3px #FFF2E2`, border-radius 16px, max-width 280px |
| Tag pill | Fundo `#FFF2E2`, texto `#FF751F`, Caldstone SemiBold — "🦥 Preguiçoso, mas eficiente" |

### Barra inferior — `#4D2C1A`
- Marquee CSS infinito, 25s linear
- Itens: "Roteiros personalizados · Dicas locais · No WhatsApp · Disponível 24h · Sem instalar nada · Para anfitriões Airbnb"
- Cada item com ponto `#FF751F`; conteúdo duplicado para loop sem corte

## Animações de Entrada
| Elemento | Delay |
|---|---|
| Badge | 0s |
| Linha de abertura | 0.15s |
| Headline | 0.3s |
| Logo | 0.45s (fade + scale 0.93→1) |
| Subtítulo | 0.55s |
| Botões | 0.7s |
| Avatares | 0.85s |
| Frame GIF (coluna direita) | 0.4s, slide from right translateX(30px→0), 0.7s |

Todos com `translateY(20px→0)` + `opacity(0→1)`, `animation-fill-mode: both`.

## Paleta de Cores
| Nome | Hex |
|---|---|
| Laranja Nico | `#FF751F` |
| Verde Turquesa | `#3CA594` |
| Marrom Cacau | `#4D2C1A` |
| Creme Areia | `#FFF2E2` |

## Decisões Confirmadas
- GIF exibido diretamente no frame (sem botão de play sobreposto)
- Contador de anfitriões: "+50 anfitriões já estão na lista de espera"
- Mobile (< 768px): colunas empilhadas, coluna direita com height fixa 320px
