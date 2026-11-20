<p align="center">
  <img src="banner.png" alt="DatePlan" width="640">
</p>

<h1 align="center">DatePlan Web</h1>

<p align="center">
  <b>O site oficial do DatePlan, o app para casais.</b><br>
  HTML, CSS e JavaScript estáticos. Sem framework, sem build e sem tela de carregamento.
</p>

<p align="center">
  <a href="https://dateplanapp.netlify.app">Site</a> ·
  <a href="https://play.google.com/store/apps/details?id=mayckgomes.com.dateplan">Google Play</a> ·
  <a href="https://github.com/DatePlanApplication">Organização</a> ·
  <a href="./README.md">English</a>
</p>

---

O site apresenta o [DatePlan](https://github.com/DatePlanApplication/DatePlan) para novos visitantes, direciona para o
Google Play e hospeda as páginas de que o app e as lojas precisam: a **política de privacidade**, os **termos de uso** e
os redirecionamentos dos formulários de feedback e de relato de bugs.

## Por que este projeto foi criado?

O DatePlan nasceu como um app Android para casais e, com o crescimento do projeto, surgiu a necessidade de uma presença
na web: um endereço público onde qualquer pessoa descubra o app, entenda o que ele faz e seja levada ao Google Play.

A primeira versão foi feita com **Kotlin Multiplatform + Compose Multiplatform compilado para WASM**. A escolha fazia
sentido no ecossistema KMP, mas trouxe um problema prático para uma landing page: **um loading inicial obrigatório**
enquanto o navegador baixava e iniciava o runtime WASM, mesmo com o conteúdo totalmente estático. Isso significava:

- primeira impressão ruim, com um spinner antes de qualquer conteúdo;
- SEO comprometido, porque crawlers e leitores de IA (ChatGPT, Perplexity, Gemini) não executam WASM;
- megabytes de bundle para um conteúdo que caberia em kilobytes;
- complexidade de build e deploy para algo que não compartilha lógica com o app.

A decisão foi **migrar para HTML + CSS + JS puro**, sem loading e com deploy direto no Netlify, sem etapa de build.

## Funcionalidades

- **Zero loading:** renderiza na hora, sem runtime e sem bundle pesado.
- **SEO e AEO:** indexável pelo Google e legível por modelos de IA via JSON-LD.
- **Português e inglês:** detectados pelo navegador, salvos no `localStorage` e trocáveis no cabeçalho.
- **Fácil de editar:** features, vantagens e FAQ ficam em um único arquivo, o [`content.js`](./content.js).
- **Identidade igual à do app:** fonte Alexandria, vermelho `#FF0000`, hero escuro e espaçamentos alinhados.
- **Páginas legais:** política de privacidade e termos de uso nos dois idiomas, com versão.

## Estrutura

```text
.
├── index.html               Estrutura da página (não editar para conteúdo)
├── styles.css               Todo o CSS: tokens, layout, componentes, responsivo
├── content.js               CONTEÚDO EDITÁVEL: features, vantagens e FAQ (PT e EN)
├── i18n.js                  Textos fixos PT/EN e troca de idioma
├── main.js                  Starfield, FAQ accordion e scroll reveal
├── policy-privacy.html      Política de privacidade (PT e EN)
├── terms-of-use.html        Termos de uso (PT e EN)
├── netlify.toml             URLs amigáveis e redirecionamentos
├── sitemap.xml · robots.txt SEO
├── app-ads.txt              Arquivo de autorização do AdMob
├── google37d8…f923.html     Verificação do Google Search Console
├── banner.png               1200×630 para Open Graph (WhatsApp, LinkedIn, X)
├── app-screenshot.png       Screenshot exibida no mockup do celular
├── favicon.ico · apple-touch-icon.png
└── docs/logo.png            Logo usada neste README
```

## Rodando localmente

Não há nada para instalar. Abra o `index.html` no navegador ou sirva a pasta para testar a detecção de idioma:

```bash
python -m http.server 8000
# abra http://localhost:8000
```

As URLs amigáveis (`/policy-privacy`, `/terms-of-use`) e os redirecionamentos dos formulários só funcionam no Netlify
ou com `npx netlify dev`.

## Editando o conteúdo

Todo o conteúdo dinâmico fica em [`content.js`](./content.js). Edite **os dois idiomas** (`pt` e `en`) e mantenha a mesma ordem.

```js
// Adicionar uma feature (siteContent.features.pt e o mesmo item em .en)
{ icon: "🗓️", title: "Nova feature", desc: "O que ela faz." },

// Adicionar uma pergunta no FAQ (siteContent.faq.pt e .en)
{ q: "Pergunta?", a: "Resposta." },

// Card em destaque (fundo escuro)
{ icon: "🔥", title: "Destaque", desc: "Texto.", highlight: true },
```

Para remover, apague o objeto inteiro (de `{` até `},`) nos dois idiomas.

## Internacionalização

O [`i18n.js`](./i18n.js) tem os textos fixos (títulos de seção, botões, rodapé). O conteúdo dinâmico vem do `content.js`,
em um array por idioma.

1. Usa a preferência salva no `localStorage`, se houver.
2. Senão, lê `navigator.language`: navegadores em português usam **PT-BR**; os demais, **EN**.
3. Clicar em PT ou EN no cabeçalho salva a escolha.

O HTML base está em **português** (público principal), para que crawlers e IAs que não executam JS leiam o conteúdo
certo. A troca para inglês acontece no navegador, depois do carregamento.

## SEO e leitura por IA

O `index.html` tem três blocos de JSON-LD (Schema.org):

| Tipo | Finalidade |
|---|---|
| `SoftwareApplication` | Descreve o app para o Google: categoria, sistema, features e preço |
| `FAQPage` | Faz o FAQ aparecer como rich snippet e ser citado por IAs |
| `Organization` | Vincula o site à Play Store como fonte oficial |

Também há `canonical` e `hreflang`, Open Graph, cards do Twitter, sitemap e `robots.txt`.

## Deploy (Netlify)

Não há build: o Netlify publica a raiz do repositório.

1. No Netlify, **Add new site → Import an existing project** e conecte este repositório.
2. Deixe o build command vazio e o publish directory como `.`.
3. Cada push na branch padrão é publicado automaticamente.

O [`netlify.toml`](./netlify.toml) define as URLs de que o app depende, então **não as renomeie**:

| URL | Destino |
|---|---|
| `/policy-privacy` | `policy-privacy.html` (aberta pela tela de perfil do app) |
| `/terms-of-use` | `terms-of-use.html` |
| `/bug-report-form` · `/feedback-form` | Google Forms |
| `/download` | Página do app no Google Play |
| `/about` | Este repositório |

## Tecnologias

HTML5 · CSS3 (Grid, Flexbox, variáveis) · JavaScript ES6+ · Google Fonts (Alexandria) · Netlify · Schema.org JSON-LD.

## Desenvolvido com auxílio de IA

Parte deste site foi desenvolvida com ajuda de ferramentas de IA. A abordagem e o processo estão descritos
[neste post](https://www.linkedin.com/posts/mayckgomes_ai-artificialintelligence-vibecoding-share-7478129317172985856-m8b2/).

## Projetos relacionados

- [**DatePlan**](https://github.com/DatePlanApplication/DatePlan): o app (Kotlin Multiplatform)
- [**DatePlan-API**](https://github.com/DatePlanApplication/DatePlan-API): o backend (Spring Boot, PostgreSQL, Redis)

## Contribuindo

Correções e traduções são bem-vindas: abra uma issue ou um pull request. Para qualquer assunto da política de privacidade
ou dos termos de uso, abra uma issue antes. Não inclua dados pessoais.

## Licença

Código *source-available* sob a [PolyForm Noncommercial 1.0.0](./LICENSE): uso **não comercial** permitido; uso comercial
exige autorização por escrito. O nome "DatePlan", a logo, as imagens e a **política de privacidade e os termos de uso**
não estão cobertos pela licença; não os reutilize em outro produto.

Criado por [Mayck Gomes](https://github.com/MayckGomes).
