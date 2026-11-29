# VMC Consultoria para Leiloeiros — site institucional

Landing page estática (HTML + CSS puro, sem build) da VMC Consultoria para Leiloeiros, consultoria de Vinicius M. Carvalho para leiloeiros oficiais.

## Estrutura
- `index.html` — página única, em português (pt-BR)
- `assets/css/styles.css` — todos os estilos (variáveis de cor em `:root`). Ao alterar o CSS, aumentar o `?v=N` do link no `index.html` para furar o cache dos navegadores
- `assets/img/` — foto em dois formatos (`vinicius-vale.webp`, carregado primeiro, e `vinicius-vale.jpg`, reserva) e favicon. Ao trocar a foto, substituir **os dois** arquivos e aumentar o `?v=N` do `<source>` e do `<img>` no `index.html`
- `robots.txt`, `sitemap.xml` — SEO básico

## Regras do conteúdo
- É uma **prestação de serviços e consultoria**: em algumas frentes o Vinicius executa, em outras orienta o leiloeiro e a equipe dele. Nunca escrever que ele "faz tudo" ou "substitui a equipe".
- **Não** oferecer modelo de edital: edital é sempre "elaborado em parceria com advogados especializados".
- As 4 etapas (Setup Inicial, Montagem do Evento, Operação de Pregão, Growth & Atendimento) têm o **mesmo peso visual** — nenhuma destacada como plano principal.
- Ordem das seções: problemas → soluções (4 etapas) → quem sou (formação e experiência) → contato.

## Identidade visual
- Azul-marinho `#16294A`, ouro `#D4A72C`, cinza escuro `#2A2D33`, azul aço `#3E6A9E`
- Fontes (Google Fonts): Sora (títulos), Inter (texto), Manrope (logo)
- Logo: "vmc" minúsculo + losango dourado + linha de batida + "consultoria para leiloeiros"

## Domínio
Domínio principal: `https://www.consultoriavmc.com.br` (o domínio sem www redireciona para ele). Usado em `index.html` (canonical, og:url, og:image, JSON-LD), `robots.txt`, `sitemap.xml` e no arquivo `CNAME`. Se mudar, trocar em todos.

## Deploy
Hospedado no **GitHub Pages** do repositório público **`vinirdc/consultoria-vmc`** (branch `main`, pasta `/ (root)`). É o **único** repositório do site — o antigo `vinirdc/vmc-site` (privado) não publica nada e não deve receber alterações. Não há etapa de build. O arquivo `CNAME` define o domínio próprio — não apagar. DNS no Registro.br: 4 registros A + 4 AAAA no domínio raiz apontando para os IPs do GitHub Pages, e CNAME `www` → `vinirdc.github.io`.
