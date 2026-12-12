# Doceria Viva a Diabete

App para quem vende doces: cadastro de clientes, receitas e vendas.

## O que faz

- **Clientes:** nome, WhatsApp, endereço, aniversário, doces preferidos, restrições (sem lactose, sem açúcar, vegano…) e histórico de compras.
- **Receitas:** ingredientes com custo, rendimento, embalagem e preço de venda. Calcula o custo por unidade, o lucro e a margem.
- **Estoque:** quantidade pronta de cada doce, botão de lote produzido, aviso de estoque baixo e baixa automática nas vendas.
- **Vendas:** escolhe o cliente e os doces da receita; calcula o total e o lucro e marca o que já foi pago. Mostra o resumo do mês e os doces que mais vendem.

## Como rodar

É uma página só: `index.html`. Abra no navegador.

Publicado como artifact no Claude, os dados ficam salvos na nuvem (capability `db`, coleções `clientes`, `receitas` e `vendas`). Aberto fora do Claude, salva no navegador (`localStorage`).
