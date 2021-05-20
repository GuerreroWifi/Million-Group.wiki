Diagrama de caso de uso:

![](https://i.imgur.com/uDYP7sX.png)

Dicionário de dados:

* **Cliente** - Descrição do ator: ( atividade de médio nível ), este ator é responsável pela ação de ver e comprar os produtos no sistema da Million Group. 
   * Usos: Adiciona e remove produtos que queira comprar; Finalizar o pedido; Rastrear o pedido quando for mandado o código de rastreio; Receber o pedido quando ele chegar até o local do cliente.

* **Million Group** - Descrição do ator: ( atividade de alto nível ), este ator é responsável pela maioria do processo, é responsável por vender os produtos, por embalar os produtos e contratar a transportadora para encaminhar o produto ao cliente. 
   * Usos: Manuseio dos produtos no sistema de vendas; Receber as informações do pagamento do cliente; Confirmar o pedido do cliente; Preparar pedido do cliente; Enviar para a Transportadora; Transferir código de rastreio.

* **Transportadora** - Descrição do ator: ( atividade de baixo nível ), este ator é responsável para a parte final do processo, responsável por transportar todo os pacotes que foram produzidos pela compra dos clientes e preparados pela Million, para a residência onde o cliente está. 
   * Usos: Receber os pacotes com os produtos; Calcular rota até o endereço do cliente; Emitir o código de rastreio e mandar para a Million; Transportar o pedido para a residência do cliente.
