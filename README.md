# 🍕 Pizzaria Sabor da Praia | Cardápio Digital

Cardápio digital mobile-first para uma pizzaria de Praia Grande - SP. O cliente escolhe os itens, monta o pedido e o envia **já formatado pelo WhatsApp**, sem precisar de backend.

🔗 **Site no ar:** [COLE AQUI O LINK DO VERCEL](https://seu-link.vercel.app)

![Prévia do cardápio](img/previa.png)

## ✨ Funcionalidades

- 📱 Layout responsivo, pensado primeiro para o celular
- 🗂 Categorias com filtro sem recarregar a página (Pizzas Salgadas, Pizzas Doces, Bebidas e Sobremesas)
- 🔍 Busca por nome ou ingrediente
- 📏 Escolha de tamanho nas pizzas (Média e Grande) com preço atualizado
- 🛒 Carrinho lateral com quantidade, remoção de itens, subtotal, taxa de entrega e total
- 🛵 Entrega com **taxa por bairro** ou retirada no local
- 💳 Pagamento em Pix, dinheiro (com campo de troco) ou cartão
- 💬 Finalização do pedido pelo **WhatsApp**, com mensagem automática formatada
- 🟢 Status "Aberto agora / Fechado" calculado pelo horário de funcionamento
- 💾 Carrinho salvo no navegador (não se perde ao fechar a página)
- ❓ Seções de como funciona, entrega e pagamento, perguntas frequentes e rodapé

## 🛠 Tecnologias

- HTML5
- CSS3 + [Tailwind CSS](https://tailwindcss.com/) (via CDN)
- JavaScript puro (sem frameworks e sem backend)
- Hospedagem: [Vercel](https://vercel.com/)

## 💬 Exemplo da mensagem enviada ao WhatsApp

```
Olá! Quero fazer um pedido:
*1x Pizza Calabresa (Grande) - R$ 59,90*
*1x Coca-Cola 2L - R$ 14,90*

Subtotal: R$ 74,80
Entrega: R$ 5,00
Total: R$ 79,80

Nome: João
Endereço: Rua X, 123 - Boqueirão
Pagamento: Pix
Obs: Sem cebola
```

## ⚙️ Como personalizar

Abra o `index.html` e edite o bloco de configurações no início do `<script>`:

| O que mudar | Onde |
|---|---|
| Número do WhatsApp | `WHATSAPP_NUMERO` |
| Horário de funcionamento | `DIAS_ABERTO`, `HORA_ABRE`, `HORA_FECHA` |
| Bairros e taxas de entrega | `BAIRROS` |
| Produtos, preços e fotos | `PRODUTOS` |
| Avaliações de clientes reais | `AVALIACOES` |

## ▶️ Como rodar localmente

Não precisa instalar nada. Baixe o projeto e abra o arquivo `index.html` no navegador.

## 🚀 Como publicar

1. Suba o projeto em um repositório do GitHub.
2. No [Vercel](https://vercel.com/), clique em **Add New → Project**, importe o repositório e clique em **Deploy**.

## 👤 Autor

Desenvolvido por **T. Ramos** · [GitHub](https://github.com/tramosanalista-debug)

> Projeto de portfólio. Preços, endereço e telefone de exemplo devem ser trocados pelos dados reais antes do uso.
