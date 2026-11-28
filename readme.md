# Portal de Notícias - TechNews

Projeto desenvolvido durante a formação Full Stack da Rocketseat. O TechNews é uma página estática de portal de tecnologia construída com HTML5 e CSS3, utilizando CSS Grid para organizar os conteúdos em diferentes seções.

## Preview

![Preview da página Portal de Notícias](.github/cover.png)

## Tecnologias

- HTML5
- CSS3
- CSS Grid
- CSS Nesting
- Google Fonts

## Seções da página

- **Cabeçalho:** menu principal, logotipo, busca e navegação por categorias.
- **Destaques:** noticia principal e quatro cards com temas de tecnologia.
- **Mais lidas da semana:** notícias organizadas em uma grade horizontal.
- **Inteligência Artificial:** artigos com título, resumo e imagem.
- **Viu isso aqui:** lista lateral de notícias relacionadas.
- **Publicidade:** banner promocional.

## Funcionalidades

- Organização do conteúdo com CSS Grid.
- Cards com tags de categoria.
- Overlay com degradê sobre as imagens dos destaques.
- Imagens proporcionais e recortadas com `object-fit: cover`.
- Títulos destacados com variável tipográfica própria.
- Links com estados de hover.
- Estrutura preparada para aplicação de media queries responsivas.

## Como executar

Este projeto não possui dependências ou ferramentas de build.

1. Baixe ou clone o repositório.
2. Abra o arquivo `index.html` diretamente no navegador.

Também é possível executar um servidor local. Por exemplo, utilizando a extensão Live Server no VS Code:

```text
Clique com o botão direito em index.html
Selecione "Open with Live Server"
```

## Estrutura do projeto

```text
portal-noticias-grid/
├── assets/
│   ├── icons/
│   │   ├── ArrowRight-hover.svg
│   │   ├── List.svg
│   │   ├── MagnifyingGlass.svg
│   │   └── arrowRigth.svg
│   ├── images/
│   │   ├── Image 01.png
│   │   └── Image 18.png
│   ├── Ads.png
│   └── Logo.svg
├── styles/
│   ├── global.css
│   ├── header.css
│   ├── index.css
│   ├── sections.css
│   └── utility.css
├── index.html
└── readme.md
```

## Organização dos estilos

- `global.css`: reset, variáveis, tipografia e estilos gerais.
- `header.css`: cabeçalho principal e navegação de categorias.
- `sections.css`: estilos das seções de destaques, notícias semanais, IA e lateral.
- `utility.css`: classes utilitárias de grid, espaçamento e tamanhos de texto.
- `index.css`: arquivo central que importa todos os módulos CSS.

## Aprendizados

Durante o desenvolvimento deste projeto foram praticados:

- Estruturação semântica de páginas HTML.
- Organização de arquivos CSS por responsabilidade.
- Criação de layouts bidimensionais com CSS Grid.
- Uso de áreas de grid e templates de colunas.
- Aplicação de classes utilitárias.
- Manipulação de imagens com dimensões proporcionais.
- Uso de variáveis CSS para tipografia e cores.
- Criação de estados interativos com pseudoclasses.

## Sobre mim

Engenheiro de Software e desenvolvedor apaixonado por tecnologia, com foco em desenvolvimento Full Stack. Atualmente, estudo e trabalho principalmente com JavaScript, TypeScript, Angular, React e Node.js.

## Contato

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/jose-martinez-352032222/)
[![Gmail](https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:juniorjose1925@gmail.com)
[![Portfólio](https://img.shields.io/badge/Jose.Dev-0A0A03?style=for-the-badge&logo=react&logoColor=white)](https://my-portfolio-jose-martinez.netlify.app/)
