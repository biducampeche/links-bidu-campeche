# Links — Bidu Campeche (arquivos para publicação)

Estes arquivos são a página de links completa, em HTML estático — sem JavaScript,
sem login, sem cookies e sem tokens. O conteúdo está todo no próprio HTML, por isso
ferramentas como ChatGPT e Claude conseguem ler a página, e o WhatsApp consegue
gerar a prévia (as metatags Open Graph já estão no `index.html`).

## Arquivos

- `index.html` — a página completa (publicar como página inicial do site)
- `links-bidu-campeche.md` — todo o conteúdo em Markdown
- `links-bidu-campeche.json` — todo o conteúdo em JSON
- `og-image.jpg` — imagem da prévia (1200×630). A prévia do WhatsApp usa, na
  verdade, a imagem do Superprof indicada nas metatags; este arquivo está aqui
  como alternativa, caso prefira apontar `og:image` para ele depois de publicar.

## Publicar no Netlify (arrastar e soltar)

1. Abra https://app.netlify.com/drop
2. Arraste a pasta com estes arquivos (ou só o `index.html`) para a área indicada.
3. O Netlify entrega um endereço `https://<nome>.netlify.app` — esse é o link
   público para colar na bio do Instagram.
4. Para atualizar depois, arraste a pasta novamente no mesmo site (é preciso
   criar uma conta gratuita e reivindicar o site) ou faça um novo drop.

## Publicar no GitHub Pages

1. Crie um repositório público (por exemplo, `links-bidu-campeche`).
2. Envie estes arquivos para a branch principal.
3. Em Settings → Pages, escolha a branch principal como fonte.
4. O endereço será `https://<usuario>.github.io/links-bidu-campeche/`.
