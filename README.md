# Empório Lume — site demonstrativo

Site institucional e comercial de um empório fictício: catálogo, ofertas, lista de compras, finalização de pedido, avaliações, contato, FAQ, privacidade e créditos das fotos.

> **Tudo aqui é demonstrativo.** Marca, endereço, telefones, preços e avaliações são fictícios. Nenhum pedido, pagamento, mensagem ou e-mail é enviado.

## Como rodar

```sh
bun install
bun run dev      # site em http://localhost:8080
bunx vitest run  # testes das regras de preço, frete, troco e mensagem do pedido
```

## Onde alterar cada coisa

| O que | Arquivo |
| --- | --- |
| Marca, contatos, horários, frete, formas de pagamento, modo demonstrativo | `src/config/site.ts` |
| Produtos e preços (sempre em centavos) | `src/data/products.ts` |
| Categorias | `src/data/categories.ts` |
| Avaliações | `src/data/reviews.ts` |
| Fotos e créditos | `src/data/images.ts` (ponteiros em `src/assets/photos/`) |
| Cores e fontes | `src/styles.css` |
| Texto do pedido e link do WhatsApp | `src/lib/order-message.ts` |
| Páginas | `src/routes/` |

## Regras do site

- Produtos por peso são vendidos em passos de 0,5 kg; os demais, por unidade inteira.
- O desconto é calculado a partir do preço anterior e arredondado para o inteiro mais próximo.
- Frete: valor fixo por modalidade em `delivery.shippingCents`; `null` exibe "Frete a combinar".
- Troco: quando informado, precisa ser igual ou maior que o total estimado.
- O texto do pedido nunca inclui CPF, e-mail, telefone ou dados de pagamento.
- No navegador fica salva apenas a lista de compras (identificador do produto e quantidade).

## Do modelo demonstrativo ao site comercial

Só desative o modo demonstrativo depois de concluir **todos** os itens:

1. Em `src/config/site.ts`, substitua marca, endereço, telefones, e-mails e horários pelos dados reais.
2. Informe `whatsappNumber` (só dígitos, com DDI e DDD) e marque `whatsappAuthorized: true` apenas com autorização do estabelecimento.
3. Revise produtos, preços, frete e formas de pagamento reais.
4. Remova as avaliações fictícias (`features.showReviews: false`) até existirem depoimentos legítimos.
5. Decida se o CPF será pedido (`features.showCpfField`) e ligue o formulário de contato a um destino real.
6. Substitua a política de privacidade pela política real da loja.
7. Troque as fotos ilustrativas por fotos próprias e atualize a página de créditos.
8. Defina `demoMode: false` e `seo.allowIndexing: true`, e libere os buscadores em `public/robots.txt`.

## Fotografias

Somente fotografias reais com licença livre (Wikimedia Commons e Openverse), sem imagens geradas por IA. Autoria e licença de cada uma estão na página `/creditos`.
