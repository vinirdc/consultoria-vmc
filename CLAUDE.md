# VMC Consultoria para Leiloeiros — site institucional

Landing page estática (HTML + CSS puro, sem build) da VMC Consultoria para Leiloeiros, consultoria de Vinicius M. Carvalho para leiloeiros oficiais.

## Estrutura
- `index.html` — página inicial (apresentação), em português (pt-BR)
- `planos/index.html` — página de planos e investimento (`/planos/`). Página separada e **não listada**: acessada só pelo link enviado ao cliente — não aparece no menu da página inicial, não está no `sitemap.xml` e tem `noindex` (fora do Google). Fala **apenas** dos custos de contratação; não misturar com o conteúdo da página inicial. Estilos inline + um `<style>` no `<head>`; FAQ com `<details>` (sem JavaScript). Usa caminhos a partir da raiz (`/assets/...`, `/`), que só funcionam no domínio próprio.
- `CNAME` — domínio do GitHub Pages. **Nunca apagar.**
- `assets/css/styles.css` — todos os estilos (variáveis de cor em `:root`). Ao alterar o CSS, aumentar o `?v=N` do link no `index.html` para furar o cache dos navegadores
- `assets/img/` — foto em dois formatos (`vinicius-vale.webp`, carregado primeiro, e `vinicius-vale.jpg`, reserva) e favicon. Ao trocar a foto, substituir **os dois** arquivos e aumentar o `?v=N` do `<source>` e do `<img>` no `index.html`
- `robots.txt`, `sitemap.xml` — SEO básico

## Regras do conteúdo
- É uma **prestação de serviços e consultoria**: em algumas frentes o Vinicius executa, em outras orienta o leiloeiro e a equipe dele. Nunca escrever que ele "faz tudo" ou "substitui a equipe".
- **Não** oferecer modelo de edital: edital é sempre "elaborado em parceria com advogados especializados". Esse item fica na etapa 02 (Montagem do Evento) com um `*`, que remete à nota no fim do quadro azul das etapas (`#nota-advogados`): documentos jurídicos têm custo à parte, informado na contratação e pago direto ao advogado parceiro, e o leiloeiro pode contratar o advogado que quiser.
- Setup Inicial começa pela **reunião de alinhamento** (ponto de partida de todo o trabalho). Itens das etapas em uma linha cada, curtos.
- As 4 etapas (Setup Inicial, Montagem do Evento, Operação de Pregão, Growth & Atendimento) têm o **mesmo peso visual** — nenhuma destacada como plano principal.
- Ordem das seções: problemas → soluções (4 etapas) → quem sou (formação e experiência) → contato.

## Identidade visual
- Azul-marinho `#16294A`, ouro `#D4A72C`, cinza escuro `#2A2D33`, azul aço `#3E6A9E`
- Fontes (Google Fonts): Sora (títulos), Inter (texto), Manrope (logo)
- Logo: "vmc" minúsculo + losango dourado + linha de batida + "consultoria para leiloeiros"

## Preços atuais (página /planos)
- Módulo 1 Gestão de Plataforma & Suporte: R$ 2.200/mês
- Módulo 2 Operação de Catálogo & Mídia: R$ 2.500/mês, até 30 leilões/lotes por mês; excedente negociado de acordo com o projeto solicitado (sem valor fixo na página)
- Módulo 3 Marketing & Tráfego de Lotes: R$ 3.000/mês, até 30 leilões por mês; excedente proporcional = R$ 3.000 ÷ 30 = R$ 100,00 por leilão adicional
- Se o valor de um módulo mudar, recalcular o excedente (valor ÷ 30).
- Plano VMC Full Fixo: R$ 6.500/mês + setup R$ 1.500, 0% de comissão, fidelidade 6 meses
- Plano VMC Parceiro: R$ 3.500/mês + 20% da comissão líquida, setup R$ 1.000 (único, na entrada — não existe "taxa de adesão" separada), fidelidade 12 meses
- Não mencionar "cobertura de férias" como vantagem: o contrato da VMC não promete ausência de férias.
- Comparativo CLT (`#comparativo`, antes do FAQ): 3 analistas plenos — Suporte e Sistemas R$ 8.643,00, Catálogo/Foto/Vídeo R$ 7.154,40, Marketing e Tráfego R$ 9.139,20 = R$ 24.936,60/mês. Comparado ao Full Fixo (R$ 6.500): economia R$ 18.436,60/mês (74%). **Se algum preço mudar, recalcular a economia e o %.**

## Como adicionar páginas ou arquivos
Copiar **só** a pasta/arquivo novo para dentro do repositório — nunca uma cópia inteira do site por cima (isso já apagou o `CNAME` e desfez alterações uma vez). Antes do commit, conferir no GitHub Desktop que só aparecem os arquivos esperados.

## Domínio
Domínio principal: `https://www.consultoriavmc.com.br` (o domínio sem www redireciona para ele). Usado em `index.html` (canonical, og:url, og:image, JSON-LD), `robots.txt`, `sitemap.xml` e no arquivo `CNAME`. Se mudar, trocar em todos.

## Deploy
Hospedado no **GitHub Pages** do repositório público **`vinirdc/consultoria-vmc`** (branch `main`, pasta `/ (root)`). É o **único** repositório do site — o antigo `vinirdc/vmc-site` (privado) não publica nada e não deve receber alterações. Não há etapa de build. O arquivo `CNAME` define o domínio próprio — não apagar. DNS no Registro.br: 4 registros A + 4 AAAA no domínio raiz apontando para os IPs do GitHub Pages, e CNAME `www` → `vinirdc.github.io`.
