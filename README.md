# Links dos QR codes da Jogaleria

Cada pasta é um endereço fixo impresso num QR code. O QR nunca muda: para mandar as pessoas para outro lugar, muda só o link dentro da página.

| Endereço impresso | Arquivo | Para onde vai hoje |
|---|---|---|
| https://jogaleria.com.br/ministopmanual | `ministopmanual/index.html` | Instagram @jogaleria.oficial (QR do manual do Mini Stop) |
| https://jogaleria.com.br/ministop | `ministop/index.html` | Instagram @jogaleria.oficial (reserva, não impresso) |
| https://jogaleria.com.br | `index.html` | Instagram @jogaleria.oficial |

## Como trocar o destino

1. Abra o arquivo aqui no GitHub (por exemplo `ministopmanual/index.html`) e clique no lápis.
2. Troque o link antigo pelo novo nas 3 linhas marcadas com `DESTINO`.
3. Clique em **Commit changes**. Em 1 ou 2 minutos o QR já leva ao link novo.

Para um QR novo, copie a pasta `ministopmanual` com outro nome, só letras minúsculas (por exemplo `teste`): o endereço fica `jogaleria.com.br/teste`.

O domínio `jogaleria.com.br` aponta para cá pelo DNS da GoDaddy:
- 4 registros **A** em `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
- 1 registro **CNAME** em `www` → `vanessatrugilio.github.io`

Se um dia a loja ganhar site próprio no domínio, recrie os mesmos endereços (`/ministopmanual` etc.) como redirecionamento na plataforma da loja, para os QR impressos continuarem funcionando.
