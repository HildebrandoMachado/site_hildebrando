# hildebrando.com.br

Site institucional estático (HTML + CSS, sem build e sem dependências).

## Arquivos

| Arquivo | Função |
| --- | --- |
| `index.html` | Página única: foto, apresentação em texto corrido e contato |
| `style.css` | Estilos (responsivo, tema claro/escuro automático) |
| `404.html` | Página de erro usada automaticamente pelo GitHub Pages |
| `CNAME` | Domínio próprio para o GitHub Pages |
| `favicon.png` | Ícone da aba do navegador: miniatura 64×64 px do rosto, recortada da `foto.jpg` |
| `robots.txt` / `sitemap.xml` | Indexação em buscadores |
| `_config.yml` | Exclui `CLAUDE.md` e `README.md` do site publicado |

## Editando o conteúdo

Os textos ficam na seção `story` de `index.html`. Ao mudar de cargo, atualize também o `<title>`, `og:title`, a `tagline` e o bloco JSON-LD do `<head>` (`jobTitle` e `worksFor`). O e-mail de contato é `hildebrando@flitapp.com.br`.

### Foto

O site usa `foto.jpg` (480×480 px), exibida em círculo no topo da página e usada como imagem de compartilhamento (`og:image`). Para trocar, substitua o arquivo mantendo-o quadrado e leve (até ~100 KB).

## Visualizando localmente

Abra o `index.html` com dois cliques; não é preciso servidor nem nenhum programa instalado. Por isso, o `index.html` usa caminhos relativos (`style.css`, `foto.jpg`).

O `404.html` tem o próprio CSS embutido e também pode ser aberto com dois cliques para conferir o visual. O 404 de verdade só acontece com o site publicado: acesse um endereço inexistente, como `hildebrando.com.br/teste`.

## Publicando no GitHub Pages

1. Crie um repositório no GitHub e envie estes arquivos para a branch `main`.
2. No repositório: **Settings → Pages → Build and deployment → Deploy from a branch**, branch `main`, pasta `/ (root)`.
3. Em **Custom domain**, confirme `hildebrando.com.br` (o arquivo `CNAME` já define isso).
4. No Registro.br, em DNS do domínio, crie:
   - 4 registros `A` para `hildebrando.com.br`:
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - 1 registro `CNAME` para `www` apontando para `<seu-usuario>.github.io`.
5. Aguarde a propagação do DNS e marque **Enforce HTTPS** em Settings → Pages.
