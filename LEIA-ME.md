# Laúka's Burguers · no padrão Top Lanche (17/12/2026)

Feito a partir da referência `_Referencia Top Lanche` (GitHub `meucardapiodigital/toplanche`, commit `15defd353c35e34c825eb6867ecc8df629295375`, o último no ar em 17/12), seguindo o `MODELO - como criar um projeto novo.md`.

Funciona igual ao Top Lanche. Mudam só a identidade e os dados:
- **Visual "vitrine" do Laúka's:** fundo preto quente com luz de palco dourada, selo da marca em dourado com raios girando, slogan "Mais do que um hambúrguer, *uma experiência!*" em letra cursiva com a faixa amarela do Instagram. Letras: Oswald (títulos), Kaushan Script (cursiva), Manrope (texto). Cada seção abre num **pedestal com holofote**, com as fotos girando em pratos redondos de borda dourada. Itens em cartões de vidro escuro com foto e preço em pílula dourada. Combos em vitrine de cartões grandes. Abertura com o holofote acendendo sobre os pratos.
- **Plaquinha da mesa** redesenhada no mesmo estilo: preto, moldura dourada, selo, "FAÇA SEU PEDIDO / direto da mesa!", QR em caixa dourada e "MESA N" em vermelho.
- **Painel:** nome, cores (vermelho do Laúka's), categorias e logo trocados. `TURBINE` vazio, `APELIDO` refeito.
- **Logo e ícones** (`img\logo.png`, `logo-ouro.png`, `logo.jpg`, `icone-192.png`, `laukas.ico`) feitos a partir da logo do CardápioWeb. Fotos do Top Lanche removidas; `img\lima-tech.jpg` mantida.

## Cardápio
Tirado do CardápioWeb (`app.cardapioweb.com/laukas_burguer`) em 17/12/2026, com os **preços promocionais que estavam valendo** nesse dia. As **96 fotos foram baixadas para `img\`** (`p-<id>.jpg/png`), então não dependem mais do servidor do CardápioWeb.

| Seção | Itens |
|---|---|
| Combos (inclui os 2 combos de pizza) | 13 |
| Laúka's | 11 |
| Na brasa | 3 |
| Artesanais | 5 |
| Tradicionais | 9 |
| Kikão | 4 |
| Carne na pedra | 4 |
| Espetos completos | 4 |
| Espetos simples | 4 |
| Executivos | 4 |
| Pizzas tradicionais / especiais / super / doces | 5 / 9 / 4 / 4 |
| Entradas | 7 |
| Caldos | 2 |
| Sucos | 8 |
| Sobremesas | 7 |
| Refrigerantes e água | 13 |
| Chopp | 5 |

Adicionais pagos (vira combo, turbinar, guarnições, etc.) viraram "Adicional". Pizza: escolha de até 2 sabores (meio a meio). Combos com troca de item mais caro (Galera, Tripla Fome) usam escolha + adicional "(diferença)".

`LOJA_ID = "laukas"` · **Online** desde 17/12/2026 (`MODO_DEMO = false`): pedidos no Firebase `meucardapiodigital-ce935`, em `lojas/laukas` (`admins: ["laukas@gmail.com"]`). O login `laukas@gmail.com` em Authentication é criado pelo Lucas (a senha é dele).

## Publicado
Repositório `meucardapiodigital/laukas` (Pages em `main` / root), com `img\` e `lib\leaflet\`. Cardápio: https://meucardapiodigital.github.io/laukas/ · Painel: https://meucardapiodigital.github.io/laukas/painel.html · Instalar o painel no PC da loja com `Instalar-Painel-Laukas.bat`.
Cadastrado no Sistema Lima Tech em "Em análise" (Prospecção) em 17/12/2026. Excluir pedido continua liberado só para toplanche e vickburger.

## Confirmar com o dono
- **Bairros e taxas:** os 5 do `LOCAIS` são **exemplo** (Cidade Nova R$ 5, Nova Cidade R$ 6, Novo Aleixo R$ 7, Cidade de Deus R$ 8, Santa Etelvina R$ 8). O CardápioWeb não mostra a tabela.
- **Mapa de entrega** (`area.js`) chega **desligado**. Ponto da loja tirado do link `2256+5M` (-2.99206, -59.98831), bate com o CardápioWeb. Liga em Dados da loja › Área de entrega e taxas quando o dono passar a área.
- **Endereço:** R. 243, 51 · Cidade Nova (do CardápioWeb).
- **Entrega grátis acima de R$ 200** e **pedido mínimo R$ 25** estão no CardápioWeb, mas não foram configurados aqui.
- **Taxa de cartão:** o CardápioWeb cobra R$ 1 fixo; aqui está 0%. **Crediário BEMOL (6%)** não existe no padrão.
- **Horário:** CardápioWeb diz todo dia 11h–14h30 e 17h30–01h45; Instagram fala 17h30–01h45. Aberto/fechado é controlado no painel.
- **Preços promocionais** de 17/12 foram usados como preço normal. Conferir se a promoção continua.
- **Pix:** chave CNPJ `53.826.637/0001-06` (LAUKAS HAMBURGUERIA), tirada do CardápioWeb.
- **WhatsApp:** (92) 99351-0951.
- **Login do painel:** `laukas@gmail.com` é provisório; pegar o e-mail real do dono.
- **Combos** com "escolha até N": conferir se as quantidades batem com o que a cozinha faz.
- **Embalagem da garrafa de suco** (R$ 1,20 no CardápioWeb) não foi incluída.
- **Pizza meio a meio** cobra o sabor mais caro.
- **Sem foto** (mostra a logo): Pizza Milho, Pizza Frango, Queijo Coalho, Banana, sucos de graviola, X-Maionese, Pão com carne.

## Testado aqui (17/12)
Pedido delivery em demonstração: Laúka's Burguer com Vira combo (Coca) + Bacon = R$ 49,97, Pizza meio a meio ½ Calabresa + ½ Frango com Catupiry R$ 49,90, Coca-Cola 1 L R$ 12 e entrega Nova Cidade R$ 6 = **R$ 117,87** no Pix. Chegou no painel (#2721) com itens, endereço, taxa e total certos. Plaquinha da mesa gerada. Cardápio conferido no celular (375 px): corrigida a linha "Hamburgueria ★ Pizzaria ★ Churrascaria" que cortava.
