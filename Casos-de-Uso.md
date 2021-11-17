## Fluxograma
![Fluxograma](https://lh3.googleusercontent.com/pw/AM-JKLUaAezfcpnB7WNyu6e17T6TnXj6jtvak8RX6-jvfuuXBxNuVnBjTT2HvCtcfG197wI-QZVk_fdElI1eahS37gcxAW-KAwO8A4aYN5iq3AUHHFUJWu1wFHECD7IVk-ckcVqhj7oALIVdoVsvPBKkxSO6=w1043-h909-no?authuser=0) 
## Diagrama de Caso de Uso
![Diagrama]
(https://lh3.googleusercontent.com/dQMJBI7g_GKVIhlpV9f62NwfxCJUobK11N-hWnspqK2M8JXl90UfwASreKeOe8kjepQbscLvCo0q8Zwtw42y56dzWKpPlQxlsxRH0E70Lj7rzz1wEdllKtwLNsQiNrSIY4TuaXRxrMLQ_ZImAQi6b5Zcmz0s0u4bwCDmw-G_xKoI_GOWsCj-0VrBMYfARRyJbmHieR9cU7zevPdGrUIISZK9NHNahzOslCLLTaQuPoaVsZFxn9iwOXU3s1ilCc2zMIhvknw1ICE5_WwJ-pFzlZk1cxtdYyvyJ9NTc7xlbDc-bvnp1WPOPdU2f_3faVpAg0uKJUQSIbZ6z6u7vcBxk77uXSbwvZ5LQxKl5ft_XNa1rSuTvKyOw2s_GbcXSCIuBBy7KX7evbUHaA5-fOgl0x6wUrpT9J7ABPX8ZinUT9aJA_-sK49P5iJW3PLegK0GJHpL1g51C0wVE2lVchAV1HBkZgvF9vLnVeLI5MjI2_E11qhO27udOmZfTJABMIW7DElz7BxOFUJafPj7vvg_8Se7mnQeOemJSN516BDPjhhSdLNgXz-oO2OjyiYmFFOA5MOyqk08g25ekfT-cItTJVzsQSfPQYzpVF-krqlp7PlsLbEgMqtW-TpWOxn1O81U3ypABV3kqCEoEL5D3-wCsIypSKgo2rxC3elgW3qRTlNlzbrG67_lJ4dNKc3N7L3F-m71vPaPUXvEH_uK1wssa-4=w554-h569-no?authuser=0)
## Dicionário de Dados
# Atores
* **_Cliente:_** Seleciona o produto e realiza o pagamento deste.
* **_Empresa:_** Verifica o pagamento do produto, aprova ou não este pagamento. Se aprovado, o produto é encaminhado à transportadora. 
* **_Transportadora:_** Recebe o produto selecionado e envia ao Cliente no prazo estipulado. 
# Usos
* _**Escolhe o Produto:**_ Cliente seleciona o produto desejado, o produto é adicionado ao carrinho pessoal. 
* _**Realiza o Pedido:**_ Cliente realiza o pedido do produto que estava em seu carrinho.
* _**Realiza o Pagamento:**_ Cliente realiza o pagamento do pedido
* _**Verifica o Pagamento:**_ A empresa verifica se o pagamento foi aprovado ou não, para continuar com o processo.
* _**Separa o Produto Solicitado:**_ Após aprovação do pagamento, o produto é separado do estoque.
* _**Envia o Produto para a Transportadora:**_ Após ser separado do estoque, o produto é encaminhado à transportadora.
* _**Cadastra para Rastreamento:**_ Ao enviar o produto para a transportadora, a empresa gera um código de rastreamento para o Cliente saber onde seu pedido está.
* _**Recebe o Produto:**_ O produto é recebido nas instalações da transportadora, e esta verifica se o produto está correto.
* _**Encaminha o Produto:**_ O produto é encaminhado ao Cliente e entregue no prazo estipulado.
## Diagrama de Classe de Domínio
![classedominio](https://lh3.googleusercontent.com/pw/AM-JKLWDjvLURW1vkGpbO1ysxbkCWT9CI7bxk2DCNbW5Ym-P9xK8Kwd5tfswkODitACRalRPtcZZDjDJGkxmE990bmMbOe6WyRLjhFbV0PFfc4e6ul_go4B25YgXZ0R_iaVY_U0ZYZoUrpOW8U9miAD58em-=w1280-h700-no?authuser=0)
# Dicionário de Dados
## Cliente
* _**Atributos:**_ Cadastro, composto por: E-mail, senha e CPF.
* _**Associação:**_ Cliente realiza o Pedido
## Pedido
* _**Atributos:**_ Preço; Quantidade; Tipo de Pagamento; Disponibilidade no Estoque.
* _**Associação:**_ Pedido é realizado pelo Cliente; Pedido possui Produto; Pedido finaliza o Pagamento.
* _**Composição:**_ Pedido é composto pelo Produto.
## Produto
* _**Atributo:**_ Estoque.
* _**Associação:**_ Pagamento finalizado e encaminhado para a transportadora. 
## Pagamento
* _**Atributos:**_ Valor; Tipo de Pagamento; Frete; Aprovação.
* _**Associação:**_ Pagamento é finalizado pelo Pedido.
* _**Generalização:**_ Cartão de crédito; Boleto; Pix; Cartão de débito.
# Transportadora
* _**Atributos:**_ Entrega na data prevista; Código de Rastreio.
* _**Associação:**_ Entrega o produto para o Cliente