<!---
Titulo: Andershow Blog
Nome do repositório: andershow-blog
Data do upload: 02.07.23
Cor do badge: 2563eb
-->

<h1 align="center" id="top">Andershow Blog</h1>

<p align="center">
  <a href="https://github.com/Anderson-Andre-P/andershow-blog">
    <img alt="Made by Anderson André" src="https://img.shields.io/badge/-Github-2563eb?style=for-the-badge&logo=Github&logoColor=white&link=https://github.com/Anderson-Andre-P" />
  </a>
  <a href="https://www.linkedin.com/in/anderson-andre-pereira/">
    <img alt="Anderson André" src="https://img.shields.io/badge/-Anderson%20André-2563eb?style=for-the-badge&logo=Linkedin&logoColor=white" />
  </a>
  <img alt="Repository size" src="https://img.shields.io/github/repo-size/Anderson-Andre-P/andershow-blog?style=for-the-badge&label=Repo%20Size:&labelColor=2563eb&color=2563eb">
</p>

<p align="center">
  <img alt="Upload date" src="https://img.shields.io/badge/andershow--blog-02.07.23-2563eb?style=for-the-badge&labelColor=2563eb">
  <img alt="GitHub last commit" src="https://img.shields.io/github/last-commit/Anderson-Andre-P/andershow-blog?style=for-the-badge&label=last%20commit:&labelColor=2563eb&color=2563eb">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-2563eb?style=for-the-badge&labelColor=2563eb&color=2563eb">
</p>

<p align="center">
  <a href="#sobre">Sobre</a> &#xa0; | &#xa0;
  <a href="#tecnologias">Tecnologias</a> &#xa0; | &#xa0;
  <a href="#como-contribuir">Como Contribuir</a> &#xa0; | &#xa0;
  <a href="#executando-o-projeto">Executando o Projeto</a> &#xa0; | &#xa0;
  <a href="#licença">Licença</a> &#xa0; | &#xa0;
  <a href="https://github.com/Anderson-Andre-P" target="_blank">Autor</a>
</p>

<p align="center"><a href="README.md">English</a> &#xa0; | &#xa0; <b>Português (Brasil)</b></p>

## Sobre

Site pessoal, portfólio e blog de Anderson Eleutério, engenheiro mobile que
trabalha principalmente com Flutter. Reúne os projetos (com estudos de caso),
a experiência profissional, recomendações do LinkedIn e artigos sobre
desenvolvimento mobile, desenvolvimento web e arquitetura de software.

Site: [anderson-andre.netlify.app](https://anderson-andre.netlify.app)

Começou a partir do template
[tailwind-nextjs-starter-blog](https://github.com/timlrx/tailwind-nextjs-starter-blog)
e foi transformado em portfólio. O que o diferencia do template:

- **Bilíngue.** Inglês (`en-US`, o padrão, sem prefixo na URL) e português do
  Brasil (`pt-BR`, em `/pt-BR`). Todo post, estudo de caso, bio e texto da
  interface existe nos dois idiomas.
- **Portfólio em primeiro lugar.** A home mostra projetos em destaque,
  experiência, recomendações e skills antes dos últimos posts.
- **Sem paginação.** A listagem do blog tem busca, tópicos, filtros de tag e de
  tempo de leitura e ordenação no navegador, tudo guardado na URL para que uma
  visão filtrada possa ser compartilhada.
- **Prévias de link geradas.** Um script de build desenha uma imagem Open Graph
  para cada página, post e projeto em cada idioma.

O site é totalmente estático: cada página é gerada no build a partir dos
arquivos em `data/`. Não há banco de dados nem código de servidor em tempo de
execução.

#### Como funciona

O conteúdo fica em `data/`, uma pasta por idioma. No build, o Next.js lê esse
conteúdo com `getStaticProps` / `getStaticPaths` e grava HTML estático. Alguns
scripts rodam em volta do `next build` para produzir arquivos de que as páginas
precisam.

```mermaid
flowchart LR
  A["data/blog/LOCALE/*.mdx"] --> B["gray-matter: frontmatter"]
  A --> C["mdx-bundler + remark/rehype"]
  B --> D["Listas, tags, filtros, RSS"]
  C --> E["Página do post"]
  F["data/*.js"] --> G["Home, projetos, about"]
  H["generate-og-images.mjs"] --> I["public/static/images/og"]
  J["next build"] --> K["generate-sitemap.js"] --> L["public/sitemap.xml"]
```

**1. Ordem do build.** `yarn build` executa três passos em sequência:

| Passo | Comando | Saída |
| --- | --- | --- |
| Imagens de prévia de link | `node ./scripts/generate-og-images.mjs` | `public/static/images/og/<locale>/...png` |
| Site estático | `next build` | `.next/`, mais os feeds RSS gravados como efeito colateral (veja abaixo) |
| Sitemap | `node ./scripts/generate-sitemap` | `public/sitemap.xml` |

As três saídas estão no `.gitignore`. São sempre recriadas, nunca versionadas.

**2. Idiomas.** O `next.config.js` declara os locales `en-US` (padrão) e
`pt-BR` com o `localeDetection` do próprio Next desligado, porque o Next também
mandaria navegadores em `pt-PT` para o português. Em vez disso:

- `components/LocaleRedirect.js` roda uma vez, no primeiro carregamento. Se o
  primeiro idioma do navegador for exatamente `pt-br`, leva o visitante para a
  mesma página em `/pt-BR`; qualquer outro idioma fica em inglês.
- O seletor EN/PT (`components/LanguageSwitch.js`) leva à mesma página no outro
  idioma e grava a escolha no cookie `NEXT_LOCALE` por um ano. Quando esse
  cookie existe, o idioma do navegador é ignorado.
- Os textos da interface vêm de `data/i18n.js` por meio de `useT()`
  (`lib/i18n.js`).
- Dados traduzidos usam `{ 'en-US': '...', 'pt-BR': '...' }`. `localize()`
  (`lib/locales.js`) escolhe o valor do idioma e, na falta dele, usa o inglês.

A lista de locales se repete em `next.config.js`, `lib/locales.js`,
`scripts/generate-sitemap.js` e `scripts/generate-og-images.mjs`. Mantenha
todas iguais.

**3. Carregando o MDX.** `lib/mdx.js` faz dois tipos de leitura:

- `getAllFilesFrontMatter(folder)` só lê o frontmatter com `gray-matter`.
  Ignora rascunhos (`draft: true`), calcula o tempo de leitura
  (`readingMinutes`, a partir do Markdown bruto, arredondado, no mínimo 1
  minuto) e ordena os posts por `date`, depois `lastmod`, depois slug, para que
  posts com a mesma data venham sempre na mesma ordem. Isso alimenta todas as
  listas, filtros e feeds.
- `getFileBySlug(folder, slug)` compila um arquivo com `mdx-bundler` (esbuild).
  Os plugins, em ordem:

| Etapa | Plugin | O que faz |
| --- | --- | --- |
| remark | `remark-extract-frontmatter` (local) | Lê o frontmatter YAML |
| remark | `remark-toc-headings` (local) | Junta os títulos num sumário |
| remark | `remark-gfm` | Tabelas, listas de tarefas, tachado |
| remark | `remark-code-title` (local) | ` ```js:arquivo.js ` mostra `arquivo.js` como título acima do bloco |
| remark | `remark-footnotes` | Notas de rodapé, inclusive inline |
| remark | `remark-math` | Matemática com `$...$` |
| remark | `remark-img-to-jsx` (local) | Imagens locais viram `<Image>` com largura e altura reais |
| rehype | `rehype-slug`, `rehype-autolink-headings` | Âncoras nos títulos |
| rehype | `rehype-katex` | Renderiza a matemática |
| rehype | `rehype-citation` | Citações de `data/references-data.bib` |
| rehype | `rehype-prism-plus` | Destaque de sintaxe |
| rehype | `rehype-preset-minify` | Minifica a saída |

Os arquivos MDX podem usar os componentes exportados por
`components/MDXComponents.js` (`Image`, `TOCInline`, `Screenshots`, mais `a` e
`pre` personalizados). O campo `layout` do frontmatter escolhe o arquivo de
layout em `layouts/`; os posts usam `PostLayout` por padrão.

**4. Frontmatter.** Campos que o código lê:

| Campo | Usado para |
| --- | --- |
| `title`, `summary` | Listas, SEO, RSS, busca |
| `date` | Ordenação, `pubDate` do RSS. Data ISO, opcionalmente com hora |
| `lastmod` | Desempate quando dois posts têm a mesma `date` |
| `tags` | Páginas de tag, tópicos, filtros, categorias do RSS |
| `draft` | `true` esconde o post das listas, tags, RSS e sitemap |
| `authors` | Arquivos em `data/authors/<locale>/`. Padrão `['default']` |
| `series` | Agrupa posts. Anterior/próximo passam a ser as partes vizinhas |
| `images` | Ignorado: a imagem Open Graph gerada o substituiu |
| `canonicalUrl` | Link canônico; o post fica fora do sitemap |
| `layout` | Nome do arquivo de layout; padrão `PostLayout` |

Um rascunho ainda ganha uma página (todo arquivo vira rota), mas ela mostra
apenas "Under Construction" no lugar do conteúdo.

**5. Séries e anterior/próximo.** Em `pages/blog/[...slug].js`, se o post tem
`series`, o anterior e o próximo são os posts vizinhos da mesma série. Nas
pontas da série, voltam a ser os vizinhos da lista completa, para que a primeira
parte ainda aponte para o que veio antes dela. O layout os rotula como
"parte anterior/próxima" ou "mais antigo/mais novo", conforme o caso.

**6. Tags.** `lib/tags.js` transforma cada tag num slug com `kebabCase`
(`State Management` -> `state-management`) e conta os posts por tag, por
idioma. `/tags` lista as tags pela contagem; `/tags/<slug>` lista os posts.
Posts em português usam nomes de tag em português, então cada idioma tem as
suas tags.

**7. Listagem do blog (busca, filtros, sem paginação).** `layouts/ListLayout.js`
recebe todos os posts e filtra no navegador:

| Controle | Regra |
| --- | --- |
| Busca (`q`) | Texto, sem diferenciar maiúsculas, no título, resumo e tags |
| Tópico (`topic`) | Um post está no tópico se tiver qualquer tag do tópico (`data/blogTopics.js`, tags nos dois idiomas) |
| Tag (`tag`) | Tag exata |
| Tempo de leitura (`length`) | curto: menos de 5 min; médio: 5 a 10 min; longo: mais de 10 min |
| Ordenação (`sort`) | mais novos (padrão), mais antigos, mais curtos, mais longos, título |
| Visualização (`view`) | grade (padrão) ou lista, também salva no `localStorage` |

Valores diferentes do padrão vão para a query string com um `router.replace`
raso (shallow), então uma visão filtrada é um link compartilhável. As antigas
páginas numeradas (`/blog/page/:page`) redirecionam de forma permanente para
`/blog`. As páginas de tag usam o mesmo layout, só com ordenação e
visualização.

**8. Feeds RSS.** Não há script separado: os feeds são gravados durante o
`next build`, dentro do `getStaticProps`, por `lib/generate-rss.js`.

| Feed | Gravado por | Arquivo |
| --- | --- | --- |
| Todos os posts em inglês | qualquer página de post em inglês | `public/feed.xml` |
| Todos os posts em português | qualquer página de post em português | `public/feed.pt-BR.xml` |
| Uma tag, inglês | `/tags/<tag>` | `public/tags/<tag>/feed.xml` |
| Uma tag, português | `/pt-BR/tags/<tag>` | `public/pt-BR/tags/<tag>/feed.xml` |

**9. Sitemap.** `scripts/generate-sitemap.js` roda depois do `next build`. Para
cada idioma, adiciona as páginas de primeiro nível de `pages/`, todos os
estudos de caso, todo post publicado sem `canonicalUrl` e toda tag que tenha um
feed em `public/`. Essa última parte é o motivo de rodar depois do build.

**10. Imagens de prévia de link.** `scripts/generate-og-images.mjs` desenha
cards PNG de 1200x630 com [satori](https://github.com/vercel/satori) e
`@resvg/resvg-js`, usando a fonte Inter e a foto de perfil: um card geral por
idioma, um por post e um por projeto. `components/SEO.js` aponta as tags
Open Graph e Twitter para eles.

**11. Projetos.** `data/projectsData.js` lista os projetos (título, slug,
descrição traduzida, imagem ou telas de prévia, links, `featured`). Os projetos
em destaque vêm primeiro; o primeiro deles ganha o card grande na home e em
`/projects`. Um projeto pode ter um estudo de caso em
`data/projects/<locale>/<slug>.mdx`. Se faltar o português, a página em
português mostra o estudo em inglês; se não houver nenhum, a página mostra só
os dados de `projectsData.js`.

**12. Comentários.** Configurados em `siteMetadata.comment`. O provedor é o
[Giscus](https://giscus.app/) (GitHub Discussions deste repositório, categoria
`General`, discussões associadas pelo `title` do post). Os componentes de
Utterances e Disqus também existem, escolhidos por `provider`. O Giscus só
carrega depois que o leitor clica em "Carregar comentários", e acompanha o tema
claro/escuro do site e o idioma da página (`en` / `pt`).

**13. Analytics.** `components/analytics/index.js` suporta Plausible, Simple
Analytics, Umami, Google Analytics e PostHog. Cada um só carrega em produção e
só quando o seu id está preenchido em `siteMetadata.analytics`. Hoje todos
estão vazios, então **o site não coleta nenhuma métrica**. Ligar um deles também
exige adicionar o domínio dele à Content Security Policy em `next.config.js`,
que hoje só permite scripts externos de `giscus.app`.

**14. Newsletter.** Não existe. O formulário de newsletter do template não faz
parte deste projeto.

**15. Outros detalhes.**

- No bundle de produção do cliente, o React é trocado pelo Preact
  (`next.config.js`) para enviar menos JavaScript.
- As imagens são servidas com `unoptimized`, porque o otimizador de imagens da
  Netlify não consegue carregar a biblioteca nativa do `sharp` neste projeto.
  Imagens novas em `public/` devem entrar já otimizadas (WebP ou JPG, com cerca
  de 1280px de largura).
- Cabeçalhos de segurança (CSP, HSTS, `X-Frame-Options: DENY` e outros) valem
  para todas as rotas, em `next.config.js`.
- URLs antigas de posts redirecionam de forma permanente para os slugs novos
  (`redirects()` em `next.config.js`).
- Tema claro, escuro ou do sistema com `next-themes`; as animações respeitam a
  opção "reduzir movimento" do sistema operacional.

#### Funcionalidades Implementadas

| Seção | O que faz |
| --- | --- |
| **Home** | Apresentação, selo "aberto a oportunidades", download do currículo (só quando o PDF existe), projetos em destaque, experiência, recomendações, skills e os 3 últimos posts |
| **Blog** | Todos os posts com busca, tópicos, filtros de tag e tempo de leitura, ordenação e visualização em grade ou lista |
| **Post** | Artigo em MDX com título nos blocos de código, destaque de sintaxe, matemática, citações, notas de rodapé, tempo de leitura, navegação por série e comentários |
| **Tags** | Tags com contagem de posts; uma página e um feed RSS por tag |
| **Projetos** | Grade de projetos e páginas de estudo de caso com navegação anterior/próximo |
| **About** | Bio de `data/authors/<locale>/default.md`, mais formação e experiência |
| **Idiomas** | Inglês e português, detecção pelo navegador e seletor EN/PT que lembra a escolha |
| **SEO** | Meta tags por página, imagens Open Graph geradas, sitemap e RSS |

#### Arquivos de configuração

| Arquivo | O que guarda |
| --- | --- |
| `data/siteMetadata.js` | Título, URL, descrições, redes sociais, PDFs do currículo, tema, analytics, comentários |
| `data/i18n.js` | Todos os textos da interface, nos dois idiomas |
| `data/headerNavLinks.js` | Menu do topo (os rótulos vêm do `i18n.js`) |
| `data/projectsData.js` | Projetos mostrados na home e em `/projects` |
| `data/experienceData.js`, `data/educationData.js`, `data/recommendationsData.js` | Seções da home e do About |
| `data/blogTopics.js` | Tópicos do filtro do blog e as tags de cada um |
| `data/authors/<locale>/default.md` | Bio do autor (frontmatter: nome, avatar, cargo, links) |
| `data/references-data.bib` | Bibliografia para citações nos posts |

Para trocar o currículo, coloque o PDF em `public/static/files/` e informe o
caminho em `resume`. Um idioma com `null` usa o PDF em inglês.

#### Escrevendo um post

Cada post tem um arquivo por idioma, **com o mesmo nome**:

- `data/blog/en-US/meu-post.mdx` vira `/blog/meu-post`
- `data/blog/pt-BR/meu-post.mdx` vira `/pt-BR/blog/meu-post`

```yaml
---
title: 'Título do post'
date: 'AAAA-MM-DD'
lastmod: 'AAAA-MM-DD'
tags: ['Flutter']
draft: false
summary: 'Resumo exibido nas listas, na busca e nas prévias das redes sociais.'
authors: ['default']
series: 'Nome da série (opcional)'
---
```

Depois:

1. Coloque as imagens em `public/static/images/` e use o caminho
   `/static/images/...`. No Markdown, uma imagem local vira um `<Image>` com
   tamanho. Se o leitor escolheu o tema escuro, o site pede uma cópia `-dark`
   das imagens `.png` e `.jpg` (`nome-dark.png`), então crie essa cópia ou use
   `.webp`.
2. Se uma tag nova deve aparecer num tópico, adicione-a (nos dois idiomas) em
   `data/blogTopics.js`.
3. Rode `yarn dev` e confira `/blog/meu-post` e `/pt-BR/blog/meu-post`.

`scripts/compose.js` (`node scripts/compose.js`) é o gerador interativo do
template. Ele ainda cria o arquivo em `data/blog/` (fora das pastas de idioma),
então mova o arquivo para `en-US/` e `pt-BR/` depois.

Os estudos de caso seguem a mesma regra em `data/projects/en-US/` e
`data/projects/pt-BR/`, e também precisam de uma entrada com o mesmo `slug` em
`data/projectsData.js`.

#### Estrutura do projeto

```
components/   Partes da interface: cards, SEO, seletor de idioma, comments/, analytics/, blog/
css/          Entrada do Tailwind e tema do Prism
data/         Todo o conteúdo e a configuração (blog/, projects/, authors/, *.js)
docs/         IMPROVEMENTS.md: melhorias pendentes
layouts/      PostLayout, ProjectLayout, ListLayout, AuthorLayout
lib/          Leitura do MDX, tags, RSS, i18n, plugins remark, utilitários
pages/        Rotas do Next.js (index, blog, tags, projects, about, 404)
public/       Arquivos estáticos: imagens, favicons, PDF do currículo
scripts/      Imagens OG, sitemap, servidor de dev com recarga do conteúdo, gerador de posts
```

#### Principais Conquistas

- [x] Site bilíngue (inglês e português) com detecção pelo navegador e escolha lembrada
- [x] Home de portfólio com projetos, experiência, recomendações e skills
- [x] Páginas de estudo de caso com o inglês como reserva
- [x] Busca, tópicos e filtros do blog na URL, no lugar da paginação
- [x] Séries de posts com navegação por parte anterior/próxima
- [x] Imagens Open Graph geradas por página, post e projeto
- [x] RSS por idioma e por tag, e sitemap
- [ ] Currículo em português (`resume['pt-BR']` está `null`)
- [ ] Cards de skills no tema escuro (usam classes que não existem)
- [ ] Seletor de idioma dentro do menu do celular
- [ ] Otimização automática de imagens (bloqueada pelo `sharp` na Netlify)

A lista completa está em [docs/IMPROVEMENTS.md](docs/IMPROVEMENTS.md).

## Tecnologias

O projeto foi desenvolvido com as seguintes tecnologias e ferramentas:

### Web

- [Next.js 12](https://nextjs.org/) (geração estática, rotas com i18n)
- [React 17](https://react.dev/) e [Preact](https://preactjs.com/) (cliente em produção)
- [Tailwind CSS 3](https://tailwindcss.com/) com [@tailwindcss/typography](https://github.com/tailwindlabs/tailwindcss-typography) e [@tailwindcss/forms](https://github.com/tailwindlabs/tailwindcss-forms)
- [next-themes](https://github.com/pacocoursey/next-themes)
- [Framer Motion](https://www.framer.com/motion/)
- [Headless UI](https://headlessui.com/), [Heroicons](https://heroicons.com/) e [React Icons](https://react-icons.github.io/react-icons/)
- [Inter](https://rsms.me/inter/) via [@fontsource/inter](https://fontsource.org/fonts/inter)

### Arquitetura

Site estático: conteúdo em MDX e arquivos de dados JavaScript em `data/`, lido
no build por `lib/` e renderizado por `pages/` e `layouts/`.

### Conteúdo

- [mdx-bundler](https://github.com/kentcdodds/mdx-bundler) e [esbuild](https://esbuild.github.io/)
- [gray-matter](https://github.com/jonschlinkert/gray-matter)
- Plugins [remark](https://github.com/remarkjs/remark) e [rehype](https://github.com/rehypejs/rehype) (GFM, notas de rodapé, matemática, KaTeX, citações, Prism, slug, autolink, minify)
- [reading-time](https://github.com/ngryman/reading-time)

### Scripts de build

- [satori](https://github.com/vercel/satori) e [@resvg/resvg-js](https://github.com/yisibl/resvg-js) (imagens Open Graph)
- [globby](https://github.com/sindresorhus/globby) (sitemap)

### Serviços

- [Giscus](https://giscus.app/) (comentários)
- [Netlify](https://www.netlify.com/) (hospedagem)

### Qualidade de código

- [ESLint](https://eslint.org/) (`eslint-config-next`, plugin do Prettier)
- [Prettier](https://prettier.io/) com `prettier-plugin-tailwindcss`

## Como Contribuir

Se quiser contribuir com o projeto, siga estes passos:

#### Passo 1

Faça um fork deste repositório e clone-o na sua máquina com o comando abaixo.

```bash
git clone https://github.com/Anderson-Andre-P/andershow-blog.git
```

#### Passo 2

Crie uma branch com um nome que descreva a sua contribuição.

```bash
git checkout -b minha-feature
```

#### Passo 3

Faça as suas alterações ou adições. O conteúdo vai em `data/`; qualquer texto
novo da interface vai em `data/i18n.js`, nos dois idiomas.

#### Passo 4

Não há testes automatizados. Rode o linter e um build de produção completo, que
também compila todos os posts e acusa MDX quebrado.

```bash
yarn lint
yarn build
```

#### Passo 5

Faça o commit das alterações e envie para o seu repositório. As mensagens
seguem o Conventional Commits, `tipo: mensagem` (o histórico usa `feat`, `fix`
e `content` para posts e estudos de caso).

```bash
git commit -m "content: add post about offline sync"
```

#### Passo 6

Abra um pull request para este repositório, descrevendo as alterações e dando informações adicionais, se necessário.

Depois que o pull request for aceito, você pode apagar a sua branch.

## Executando o Projeto

Antes de começar, você precisa ter instalados o [Git](https://git-scm.com), o
[Node.js](https://nodejs.org/) e o [Yarn 1](https://classic.yarnpkg.com/). O
campo `packageManager` do `package.json` fixa o `yarn@1.22.22`; nenhuma versão
do Node é fixada.

```bash
# Clonando o repositório
$ git clone https://github.com/Anderson-Andre-P/andershow-blog.git

# Entrando na pasta do projeto
$ cd andershow-blog

# Instalando as dependências
$ yarn install

# Rodando o projeto (http://localhost:3000)
$ yarn dev
```

Nenhuma variável de ambiente é necessária. A única que o código lê é
`NEXT_PUBLIC_DISQUS_SHORTNAME`, usada só se o provedor de comentários for
trocado para o Disqus.

### Scripts

| Comando | O que faz |
| --- | --- |
| `yarn dev` | Servidor de desenvolvimento |
| `yarn start` | Servidor de desenvolvimento que também recarrega a página quando um arquivo em `data/` muda (`scripts/next-remote-watch.js`) |
| `yarn build` | Imagens Open Graph, build de produção (com os feeds RSS) e sitemap |
| `yarn og` | Só as imagens Open Graph |
| `yarn serve` | Serve o build de produção |
| `yarn analyze` | Build de produção com o analisador de bundle |
| `yarn lint` | ESLint com correção automática em `pages`, `components`, `lib`, `layouts` e `scripts` |

### Publicando

O site fica na [Netlify](https://www.netlify.com/), em
[anderson-andre.netlify.app](https://anderson-andre.netlify.app). Não há
`netlify.toml` no repositório: as configurações de build ficam no painel da
Netlify. O comando de build é `yarn build`. Se o endereço mudar, atualize
`siteUrl` em `data/siteMetadata.js`, porque o sitemap, o RSS, os links
canônicos e as imagens de prévia usam esse valor.

## Contato

Se tiver dúvidas ou sugestões sobre o projeto, abra uma
[issue](https://github.com/Anderson-Andre-P/andershow-blog/issues) ou entre em contato. Obrigado pelo
interesse e pelo apoio ao projeto!

- [LinkedIn](https://www.linkedin.com/in/anderson-andre-pereira/)

## Licença

Este projeto está sob a Licença MIT. Leia o arquivo [LICENSE](LICENSE) para
mais detalhes. O aviso de copyright nele é de Timothy Lin (2021), porque o site
é baseado no template
[tailwind-nextjs-starter-blog](https://github.com/timlrx/tailwind-nextjs-starter-blog),
também MIT, criado por ele. Obrigado a ele pelo ponto de partida.

<a href="#top">Voltar ao topo</a>
