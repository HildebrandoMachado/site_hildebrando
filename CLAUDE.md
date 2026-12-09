# CLAUDE.md

Site pessoal e institucional de Hildebrando Machado, publicado em `hildebrando.com.br`. Estrutura de arquivos, edição de conteúdo e publicação estão no `README.md`.

## Princípios técnicos

- Site estático em HTML e CSS puros: sem build, sem JavaScript, sem frameworks, sem dependências e sem fontes ou recursos externos. Não introduzir nada disso sem perguntar.
- O site deve abrir corretamente com dois cliques no `index.html`, sem servidor. Por isso o `index.html` usa caminhos relativos (`style.css`, `foto.jpg`, sem `/` no início).
- Página única (`index.html`) com estilos em `style.css`.
- O `404.html` é autossuficiente: tem o próprio CSS em um bloco `<style>` e não carrega o `style.css`, para abrir com estilo tanto direto do disco quanto em qualquer URL inexistente no GitHub Pages. O link "Voltar para o início" usa `/` e só funciona com o site publicado.
- Cores definidas em variáveis CSS no `:root`, com tema escuro via `prefers-color-scheme`. Qualquer cor nova precisa de versão para os dois temas. **Ao mudar cores ou fonte, atualize também o `<style>` do `404.html`.**
- Hospedagem prevista no GitHub Pages; o arquivo `CNAME` define o domínio e não deve ser alterado.

## Diretrizes de conteúdo

- O site deve ser simples: foto, nome, uma linha de apresentação, texto corrido e contato. Não transformar em "mini LinkedIn" (sem linha do tempo de cargos, cartões de competências ou listas de formação).
- Tom formal, em primeira pessoa e em pt-BR. Texto do corpo justificado (`.story p`).
- Foco atual: desenvolvedor de software há mais de 20 anos, mais de uma década na Alterdata Software, sócio fundador e CTO da Flit, interesse atual em inteligência artificial e segurança.
- Não mencionar família nem dados pessoais (endereço, telefone, e-mail pessoal). O único e-mail publicado é `hildebrando@flitapp.com.br`.
- Não inventar fatos. Fontes usadas:
  - LinkedIn (exportado em PDF, que não fica na pasta): cargos, períodos e formação.
  - https://flitapp.com.br/sobre: história da Flit (hackathon em 2017, primeira sede em 2019, Youk, Beneflit, Auditor.IA, Directon virou Flit em 2025, cofundadores Walter Flores e Robson Leal).
  - Informações confirmadas pelo próprio Hildebrando: CTO desde dezembro de 2018; formado em Análise e Desenvolvimento de Sistemas.

## Ao alterar textos ou cargo

Manter coerentes entre si: o `<title>`, `meta description`, `og:title`, `og:description`, a `.tagline` e o bloco JSON-LD do `<head>` (`jobTitle`, `worksFor`, `knowsAbout`, `sameAs`).

## Arquivos que não entram no site

Fotos originais, PDFs de currículo ou qualquer arquivo com dados pessoais não devem ficar na pasta do projeto: tudo nela é publicado. A foto do site é `foto.jpg`, quadrada, 480×480 px e com até cerca de 100 KB, gerada a partir do original com `sips -Z 480`.

## Verificação

1. Abrir o `index.html` direto do disco (`open index.html` no macOS) e conferir que estilo, foto e ícone carregam.
2. Conferir que o HTML do `index.html` e do `404.html` tem as tags balanceadas, que o JSON-LD é JSON válido e que nenhum caminho do `index.html` começa com `/`.
3. Olhar no navegador em largura de celular e de computador, nos temas claro e escuro.
