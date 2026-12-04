# Axanzo
Site institucional multipágina da Axanzo, que reúne AkzoNobel e Axalta em tintas e revestimentos para casa, indústria e estrada.

## Axanzo

Site institucional multipágina da **Axanzo**, marca apresentada neste projeto como a união entre **AkzoNobel** e **Axalta Coating Systems**, reunindo soluções em tintas e revestimentos para **casa, indústria e estrada**.

> Projeto desenvolvido por **Giovani Soares Courel**.

---

## Sobre o projeto

O site apresenta o portfólio da Axanzo, as empresas que a formam, uma paleta de cores interativa, parceiros por segmento e informações de contato e localização. Todo o conteúdo está em português do Brasil (`pt-BR`).

## Páginas

| Arquivo | Descrição |
|---|---|
| `index.html` | Página inicial com apresentação e atalhos para as soluções |
| `solucoes.html` | Áreas de atuação: Decorativo, Industrial e Automotivo |
| `sobre.html` | Quem somos: a proposta da Axanzo e a união das duas marcas |
| `akzonobel.html` | Perfil da AkzoNobel: marcas, presença no Brasil e sustentabilidade |
| `axalta.html` | Perfil da Axalta: setores, marcas, tecnologias e presença no Brasil |
| `cores.html` | Paleta de cores com amostras e nomes ao passar o cursor |
| `parceiros.html` | Empresas relacionadas, organizadas por segmento |
| `sustentabilidade.html` | Durabilidade, eficiência e responsabilidade ambiental |
| `localizacao.html` | Endereço, horário de atendimento e mapa incorporado (Google Maps) |
| `contato.html` | Informações de atendimento e formulário de contato |

## Tecnologias

- **HTML5** semântico (`header`, `nav`, `main`, `section`, `article`, `footer`)
- **CSS3** puro, com Flexbox, gradientes e `media query`
- **Google Fonts**: [Sora](https://fonts.google.com/specimen/Sora) e [Source Sans 3](https://fonts.google.com/specimen/Source+Sans+3)
- **Google Maps** (iframe) na página de localização
- Sem frameworks e sem JavaScript: site 100% estático

## Estilos (CSS)

O visual é definido em `style.css`, comentado seção por seção. O arquivo `melhorias.css`, carregado depois dele, acrescenta ajustes de acessibilidade.

### Tipografia

| Uso | Fonte |
|---|---|
| Títulos (`h1`, `h2`, `h3`), logo, botões | **Sora** (700 a 800) |
| Texto corrido e menus | **Source Sans 3** |

### Cores principais

| Cor | Hex | Onde aparece |
|---|---|---|
| Vermelho | `#e4002b` | Botões (`.btn`) e detalhes |
| Laranja | `#f25a1f` | Logo, links ao passar o cursor, bordas de destaque |
| Azul | `#1b4ddb` | Cards, detalhes e bordas |
| Azul-marinho | `#0a1a5c` | Títulos, estatísticas, início dos gradientes |
| Azul do rodapé | `#060f3a` | Fundo do rodapé |
| Fundo suave | `#f3f5fc` | Seções alternadas (`.section-tint`) e cards |
| Texto | `#141b34` | Cor do texto principal |

### Componentes

| Classe | Função |
|---|---|
| `.container` | Centraliza o conteúdo com largura máxima de 1200 px |
| `.site-header` | Cabeçalho fixo no topo (`sticky`) com menu |
| `.hero` / `.page-hero` | Faixas de abertura com gradiente (azul para laranja e vinho) |
| `.hero-split` | Abertura com texto e imagem lado a lado |
| `.btn`, `.btn-small`, `.btn-ghost` | Botões em formato de pílula |
| `.solutions` / `.solution` | Cards de soluções com gradiente e efeito ao passar o cursor |
| `.merge` | Bloco visual da união AkzoNobel + Axalta |
| `.stats` / `.stat` | Números de destaque das empresas |
| `.card-grid` / `.text-card` | Grades de cards de texto |
| `.swatches` | Amostras de cor; o nome aparece ao passar o cursor |
| `.partner-grid` / `.partner-card` | Grade de logos de parceiros |
| `.eco-list`, `.location-info` | Listas com borda colorida (laranja, azul ou vermelho) |
| `.map`, `.form` | Mapa incorporado e formulário de contato |
| `.site-footer` | Rodapé em três colunas |

### Responsividade

O layout usa `flex-wrap` com larguras máximas (`max-width: 100%`), então os blocos se reorganizam sozinhos em telas menores. Há também uma `media query` em `max-width: 768px` que empilha o texto e a imagem da `.hero-split` e centraliza o conteúdo.

### Acessibilidade (`melhorias.css`)

- Link "Pular para o conteúdo" para navegação por teclado
- Contorno de foco visível em links, botões e campos
- Destaque da página atual no menu (`aria-current="page"`)
- Redução de animações para quem prefere menos movimento (`prefers-reduced-motion`)

## Estrutura do repositório

```
axanzo/
├── index.html
├── solucoes.html
├── sobre.html
├── akzonobel.html
├── axalta.html
├── cores.html
├── parceiros.html
├── sustentabilidade.html
├── localizacao.html
├── contato.html
├── style.css
├── melhorias.css
└── (imagens e logotipos: .svg, .png, .jpg)
```

> As imagens usadas (logos de parceiros, `axanzo.jpg`, `logo-akzonobel.png`, `axalta.png`, etc.) devem ficar na mesma pasta dos arquivos HTML, pois são referenciadas por caminho relativo.

## Como executar

Não é necessário instalar nada.

1. Clone o repositório:
   ```bash
   git clone https://github.com/SEU-USUARIO/axanzo.git
   ```
2. Entre na pasta:
   ```bash
   cd axanzo
   ```
3. Abra o `index.html` no navegador, ou, se preferir, use um servidor local:
   ```bash
   # com Python
   python -m http.server 8000
   ```
   Depois acesse `http://localhost:8000`.

## Aviso

Este é um projeto de caráter **demonstrativo/acadêmico**. A Axanzo, a união entre AkzoNobel e Axalta e a lista de empresas na página de parceiros são apresentadas conforme as informações fornecidas para o projeto. Logotipos e marcas citadas pertencem aos seus respectivos proprietários, e a presença de uma empresa na página de parceiros não confirma, por si só, uma parceria comercial direta.

## Autor

**Giovani Soares Courel**

---

© 2026 Axanzo. Todos os direitos reservados.
