# Diagrama de Classe de Domínio

![Diagrama de Classe de Domínio do Sistema e-cube](imgs/diagramaumlv2.svg)


## Dicionário de dados

**Customer**

***

| Fields| Description                 	|
|--------------------------------------------------------------	|:--------------------------------------------------------------:	|
|Name | Nome do Cliente |
|Cpf      | Cpf do cliente             |
|Gender | Gênero do cliente |
|Birthday | Data de nascimento do cliente |
<br/>

**Pedido**

***

| Fields| Description                 	|
|--------------------------------------------------------------	|:--------------------------------------------------------------:	|
|CreatedDate | Data de criação do registro |
|Status      | Status da order: Cancelado, Em aberto e Entregue             |
<br/>

**Pagamento**

***


| Fields| Description                 	|
|--------------------------------------------------------------	|:--------------------------------------------------------------:	|
|Type | Tipos: 1- Boleto Bancário e 2- Cartão de crédito |
|DatePayment      | Data do pagamento|
|Value | Valor do pagamento

<br/>



**Produto**

***

| Fields| Description                 	|
|--------------------------------------------------------------	|:--------------------------------------------------------------:	|
| Name      | Nome do produto                  |
|Value      | Valor do produto                 |
|Description | Descrição do produto            |
|Quantity | Quantidade do produto em estoque   |

**CupomDesconto**

***

| Fields| Description                 	|
|--------------------------------------------------------------	|:--------------------------------------------------------------:	|
|Value      | Valor do desconto em porcentagem                 |
|

**Promoção**

***

| Fields| Description                 	|
|--------------------------------------------------------------	|:--------------------------------------------------------------:	|
|Value      | Valor da promoção em porcentagem                 |
|

