# VMC Consultoria em Leilões — site (consultoriavmc.com.br)

Site estático (HTML + CSS), pronto para publicar. Não precisa instalar nada nem rodar build.

## Páginas
| URL | Arquivo |
|-----|---------|
| `consultoriavmc.com.br/` | `index.html` — apresentação da consultoria |
| `consultoriavmc.com.br/planos` | `planos/index.html` — planos e investimento |

As duas páginas se ligam pelo menu: "Planos" na página inicial e "Conheça a consultoria" na página de planos.

## Ver no computador
Como a página de planos usa caminhos a partir da raiz (`/assets/...`), abra com um servidor local:

```
npx serve .
```

e acesse `http://localhost:3000` e `http://localhost:3000/planos`.

## Publicar com o Claude Code

1. Descompacte esta pasta no seu computador (ex.: `C:\Projetos\vmc-site`).
2. Abra o terminal nessa pasta e rode `claude`.
3. Cole o prompt abaixo:

```
Este é o site estático da VMC Consultoria em Leilões (leia o CLAUDE.md).
O domínio é consultoriavmc.com.br e ele tem duas páginas: / e /planos.

1. Inicialize um repositório git, faça o primeiro commit, crie um repositório
   privado no meu GitHub chamado vmc-site (use o gh CLI) e faça o push.
2. Publique na Vercel (npx vercel --prod) como site estático, sem build.
   Confirme que /planos e /planos/ abrem a página planos/index.html.
3. Adicione consultoriavmc.com.br e www.consultoriavmc.com.br ao projeto na Vercel,
   com o www redirecionando para o domínio sem www.
4. Me diga exatamente quais registros DNS (tipo, nome e valor) eu preciso criar no Registro.br.
```

Se o site já estiver publicado, peça só: "atualize o deploy na Vercel com a nova página /planos".

## Apontar o domínio (DNS no Registro.br)
A Vercel mostra os registros exatos depois que você adiciona o domínio. Normalmente são:

| Tipo  | Nome | Valor |
|-------|------|-------|
| A     | @    | 76.76.21.21 |
| CNAME | www  | cname.vercel-dns.com |

No Registro.br: Painel › consultoriavmc.com.br › DNS › Editar zona. A propagação leva de minutos a algumas horas, e o HTTPS é ativado automaticamente pela Vercel.

## Antes de publicar
- [ ] Abrir as duas páginas no `npx serve .` e conferir no celular
- [ ] Conferir telefone, e-mail, LinkedIn e preços
