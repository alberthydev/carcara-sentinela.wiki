## Paleta de Cores

A identidade visual do Carcará Sentinela segue a filosofia de design Apple, com foco em clareza, contraste e acessibilidade, com um toque de identidade institucional verde.

### Modo Claro (Light Mode)

#### Cores Principais
| Elemento | Cor | Uso |
|---|---|---|
| Verde IFC Videira (Primary) | `#1e7f3d` | Botões, links, elementos interativos |
| Verde Hover (Primary Focus) | `#228f45` | Estado hover de elementos primários |
| Texto Principal (Foreground) | `#1d1d1f` | Títulos, corpo de texto |
| Background | `#ffffff` | Fundo principal da aplicação |

#### Cores de Superfície
| Elemento | Cor | Uso |
|---|---|---|
| Parchment (Secondary/Muted) | `#f5f5f7` | Cards, tiles, superfícies secundárias |
| Pearl (Input Background) | `#fafafc` | Campos de entrada, inputs |
| Switch Background | `#d2d2d7` | Componentes de toggle, switches |

#### Texto e Bordas
| Elemento | Cor | Uso |
|---|---|---|
| Muted Foreground | `#7a7a7a` | Texto secundário, labels |
| Border/Hairline | `#e0e0e0` | Divisões, bordas suaves |

### Modo Escuro (Dark Mode)

#### Cores Principais
| Elemento | Cor | Uso |
|---|---|---|
| Azul Apple (Primary) | `#0066cc` | Botões, links, elementos interativos |
| Azul Hover (Primary Focus) | `#0071e3` | Estado hover de elementos primários |
| Texto Principal | `#ffffff` | Títulos, corpo de texto |
| Background | `#1d1d1f` | Fundo principal da aplicação |

#### Cores de Superfície
| Elemento | Cor | Uso |
|---|---|---|
| Card/Tile 1 | `#272729` | Cards, tiles principais |
| Card/Tile 2 (Secondary/Muted) | `#2a2a2c` | Superfícies alternativas |
| Input Background | `#2a2a2c` | Campos de entrada, inputs |

#### Texto e Bordas
| Elemento | Cor | Uso |
|---|---|---|
| Muted Foreground | `#cccccc` | Texto secundário, labels |
| Border | `#333333` | Divisões, bordas |

### Aplicação das Cores

| Componente | Modo Claro | Modo Escuro |
|---|---|---|
| **Botão Principal** | `#1e7f3d` → `#228f45` (hover) | `#0066cc` → `#0071e3` (hover) |
| **Botão Secundário** | Border `#1e7f3d` | Border `#0066cc` |
| **Links/Texto Interativo** | `#1e7f3d` | `#0066cc` |
| **Cards de Features** | Background `#f5f5f7` | Background `#272729` |
| **Inputs** | Bg `#fafafc`, Border `#e0e0e0` | Bg `#2a2a2c`, Border `#333333` |
| **Input Focus** | Border `#1e7f3d` | Border `#0066cc` |
| **Ícones em Botões Circulares** | Bg verde com ícone branco | Bg azul com ícone branco |
| **Toggle Tema** | Background `#f5f5f7` | Background `#2a2a2c` |

### Filosofia de Design

A paleta de cores segue princípios minimalistas Apple:

- ✓ **Accent Color Único**: Verde para modo claro (identidade IFC), Azul para modo escuro
- ✓ **Superfícies Neutras**: Tons off-white e cinza para estrutura visual limpa
- ✓ **Alto Contraste**: Texto principal sempre legível (`#1d1d1f` / `#ffffff`)
- ✓ **Estados Secundários**: Tons de cinza suaves para elementos em segundo plano
- ✓ **Acessibilidade**: Ratios de contraste conformes com WCAG AA

## Tipografia

Baseado no design system da Apple, o projeto utiliza a família **SF Pro** (San Francisco Pro) para garantir legibilidade e consistência visual.

### Famílias de Fonte

**SF Pro Display**
```css
font-family: "SF Pro Display, system-ui, -apple-system, sans-serif"
```
- Usada para headlines e títulos grandes (≥ 19px)
- Otimizada para tamanhos display

**SF Pro Text**
```css
font-family: "SF Pro Text, system-ui, -apple-system, sans-serif"
```
- Usada para corpo de texto, botões, captions (< 20px)
- Otimizada para legibilidade em tamanhos menores

### Hierarquia Tipográfica

| Estilo | Fonte | Tamanho | Peso | Line-height | Letter-spacing | Uso |
|---|---|---|---|---|---|---|
| Hero Display | SF Pro Display | 56px | 600 | 1.07 | -0.28px | Título principal |
| Display Large | SF Pro Display | 40px | 600 | 1.1 | 0 | Subtítulos |
| Lead | SF Pro Display | 28px | 400 | 1.14 | 0.196px | Taglines |
| Body | SF Pro Text | 17px | 400 | 1.47 | -0.374px | Texto descritivo |
| Body Strong | SF Pro Text | 17px | 600 | 1.24 | -0.374px | Títulos de cards |
| Caption | SF Pro Text | 14px | 400 | 1.43 | -0.224px | Descrições |
| Fine Print | SF Pro Text | 12px | 400 | 1.0 | -0.12px | Rodapé |

### Pesos de Fonte

| Peso | Valor | Uso |
|---|---|---|
| Light | 300 | Botões especiais (raro) |
| Regular | 400 | Corpo de texto, labels |
| Semibold | 600 | Títulos, headlines, ênfase |

### Alternativas (Fallback)

**Opção 1: Inter (Google Fonts)**
```css
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600&display=swap');
font-family: "Inter", system-ui, -apple-system, sans-serif;
```

**Opção 2: System Fonts (Nativo)**
```css
font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
```
- macOS/iOS: renderiza SF Pro automaticamente
- Windows: utiliza Segoe UI
- Android/Linux: utiliza Roboto/sistema

### Implementação

```css
/* src/styles/fonts.css */
@font-face {
  font-family: 'SF Pro Display';
  src: url('https://sf.abarba.me/SF-Pro-Display-Semibold.otf');
  font-weight: 600;
}

@font-face {
  font-family: 'SF Pro Text';
  src: url('https://sf.abarba.me/SF-Pro-Text-Regular.otf');
  font-weight: 400;
}

@font-face {
  font-family: 'SF Pro Text';
  src: url('https://sf.abarba.me/SF-Pro-Text-Semibold.otf');
  font-weight: 600;
}
```