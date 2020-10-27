# Diagrama de Classe de Domínio

![Diagrama de Classe de Domínio do Sistema e-cube](imgs/diagram-domain.png)


## Dicionário de dados

**Order**

***

| Fields| Description                 	|
|--------------------------------------------------------------	|:--------------------------------------------------------------:	|
| IdOrder    | Identificação da Order      |
| IdCustomer | Id do Customer              |
|CreatedDate | Data de criação do registro |
|Status      | Status da order: Cancelado, Em aberto e Entregue             |
<br/>

**Payment**

***


| Fields| Description                 	|
|--------------------------------------------------------------	|:--------------------------------------------------------------:	|
| IdPayment    | Identificação do Payment      |
| IdOrder | Id da Order                     |
|Type | Tipos: 1- Boleto Bancário e 2- Cartão de crédito |
|DatePayment      | Data do pagamento|
|Value | Valor do pagamento

<br/>

**Items Order**
***


| Fields| Description                 	|
|--------------------------------------------------------------	|:--------------------------------------------------------------:	|
| IdItemsOrder    | Identificação do Item      |
| IdOrder | Id do da Order                     |
| IdProduct | Id do product                    |
|Value | Valor do produto                    |
|Description | Descrição do produto |
|Quantity | Quantidade do produto que foi adquirida |

<br/>

**Product**

***

| Fields| Description                 	|
|--------------------------------------------------------------	|:--------------------------------------------------------------:	|
| IdProduct | Id do product                    |
| Name      | Nome do produto                  |
|Value      | Valor do produto                 |
|Description | Descrição do produto            |
|Quantity | Quantidade do produto em estoque   |

