# Site institucional — OMR/UFU

Página institucional simples do Observatório de Memória e Reparação da Universidade Federal de Uberlândia, construída com HTML, CSS e um pequeno JavaScript para o menu mobile.

## Arquivos
- `index.html` — estrutura e conteúdo da página.
- `style.css` — identidade visual e responsividade.

## Como publicar no GitHub Pages
1. Crie um repositório no GitHub (por exemplo, `omr-ufu`).
2. Envie `index.html`, `style.css` e este `README.md` para a raiz do repositório.
3. No repositório, acesse **Settings → Pages**.
4. Em **Build and deployment**, escolha **Deploy from a branch**.
5. Selecione a branch `main` e a pasta `/ (root)`, depois clique em **Save**.
6. Aguarde a publicação e acesse o endereço indicado pelo GitHub Pages.

## Personalização
- As cores principais estão no início de `style.css`, nas variáveis `--black`, `--yellow` e `--paper`.
- Os textos e links ficam em `index.html`.
- A arte da seção “Memória e Reparação” foi construída em CSS, sem usar fotografias de terceiros. Para inserir fotografias oficiais, adicione os arquivos de imagem ao repositório e substitua ou complemente essa seção com elementos `<img>`.
- O site carrega as fontes DM Sans, DM Mono e Playfair Display do Google Fonts. Se preferir não depender de serviços externos, remova os links de fonte do `<head>` e mantenha as fontes alternativas do CSS.

## Observação
Este é um modelo inicial de apresentação institucional. Antes da publicação oficial, revise os textos, a identidade visual institucional, os contatos e as informações do projeto com a equipe do OMR/UFU.
