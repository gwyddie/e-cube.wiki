# Regras de Negócio de Caso de Uso 

* RN1 - As contas de acesso só serão criadas após a validação do e-mail do solicitante
* RN2 - O link de validação de e-mail expira em 1 hora
* RN3 - Solicitações de cancelamento de pedidos somente até 3 dias úteis


## Caso de uso – UC-0001 - Finalizar compra


| **Complexidade**      |                                                    Alta                                                   |
|-------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| **Regras de negócio** |                                                                               RN1 e RN2                                                                               |
| **Pré-Condições**     | Cliente colocou os livros no carrinho e está na tela de checkout                                                                                                      |
| **Pós-Condições**     | Liberar e-book se pagamento estiver efetivado corretamente por cartão de crédito; <br/> Aguardar confirmação de pagamento de boleto bancário para liberação do e-book |


### Fluxo Principal

| Ações do Ator                            	|                         Ações do Sistema                         	|
|------------------------------------------	|:----------------------------------------------------------------:	|
| 1- Cliente coloca livros no carrinho     	|           3- Sistema verifica se o cliente está logado           	|
| 2- Cliente clica em finalizar compra     	| 4-Sistema solicita método de pagamento                           	|
| 5- Cliente seleciona método de pagamento 	| 6-Sistema valida forma de pagamento                              	|
|                                          	| 7- Sistema exibe número de protocolo de pedido e libera o e-book 	|

### Fluxos Alternativos

1. Fluxo alternativo Passo 3 - Opção de escolha de login

| Ações do Ator                              	|                            Ações do Sistema                            	|
|--------------------------------------------	|:----------------------------------------------------------------------:	|
| 4- Cliente escolhe opção de realizar login 	|           3- Sistema informa que é necessário realizar login           	|
|                                            	| 5- Sistema valida dados de acesso                                      	|
|                                            	| 6- Sistema retorna ao fluxo principal 	                                |

2. Fluxo alternativo Passo 3 – Opção de escolha de registrar-se 

| Ações do Ator                         	|                  Ações do Sistema                  	|
|---------------------------------------	|:--------------------------------------------------:	|
| 4- Cliente escolhe opção de registrar 	| 3- Sistema informa que é necessário realizar login 	|
|                                       	| 5- Fluixo segue para o caso de uso UC-0002         	|
|                                       	| 6- Retorno para o caso de uso principal            	|

3. Fluxo alternativo Passo 7 – Sistema exibe número do protocolo e libera o e-book

| Ações do Ator 	|                                                                                                  Ações do Sistema                                                                                                 	|
|---------------	|:-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------:	|
|               	|                                                                                      7- Sistema verifica método de pagamento                                                                                      	|
|               	| 8- Sistema verifica se método de pagamento for cartão de crédito, se sim, então o sistema libera o e-book e fluxo alternativo é encerrado                                                                         	|
|               	| 9- Sistema verifica se método de pagamento é boleto bancário, se sim, então sistema aguarda confirmação de pagamento do banco para realizar liberação do e-book e retorna somente o número de protocolo do pedido 	|


## Caso de uso – UC-0002 - Finalizar compra

| **Complexidade**      | Baixa                                                  |
|-------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| **Regras de negócio** |                                                                               RN1 e RN2                                                                               |
| **Pré-Condições**     | Cliente solicita registro no sistema                                                                                                      |
| **Pós-Condições**     |  |


### Fluxo Principal
| Ações do Ator                           	|                   Ações do Sistema                   	|
|-----------------------------------------	|:----------------------------------------------------:	|
| 1- Cliente solicita registro            	|    2- Sistema redireciona para página de registro    	|
| 3- Cliente preenche dados solicitados   	| 4- Sistema realiza validação de dados                	|
| 6- Cliente confirma validação de e-mail 	| 5- Sistema envia e-mail para confirmação de registro 	|

### Fluxo Alternativos

1. Fluxo alternativo Passo 4 – Validação de e-mail e CPF

| Ações do Ator                                       	|                                                                          Ações do Sistema                                                                          	|
|-----------------------------------------------------	|:------------------------------------------------------------------------------------------------------------------------------------------------------------------:	|
| 5- Cliente preenche novos dados e solicita registro 	|                                                  4- Sistema informa que dados estão inválidos e solicita alteração                                                 	|
|                                                     	| 6- Sistema verifica dados novamente, se houver dados inválidos ele retorna para o passo 4, se tudo estiver preenchido corretamente, retorna-se ao fluxo principal. 	|

## Caso de uso – UC-0003 - Solicitar cancelamento de pedido


| **Complexidade**      | Média|
|-------------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------------:|
| **Regras de negócio** |                                                           RN3                                                                              |
| **Pré-Condições**     | Cliente solicita cancelamento de um pedido                                                                                                    |
| **Pós-Condições**     |  |


### Fluxo Principal

| Ações do Ator                                                	|                        Ações do Sistema                        	|
|--------------------------------------------------------------	|:--------------------------------------------------------------:	|
| 1- Cliente realiza login no sistema                          	|           4- Sistema abre ticket para área de suporte          	|
| 2- Cliente visualiza todos os pedidos                        	| 5- Sistema aguarda recebimento de status da área de suporte    	|
| 3- Cliente seleciona pedido que deseja realizar cancelamento 	| 7- Sistema solicita dados bancários para devolução de valores. 	|

### Fluxo Alternativos

1. Fluxo alternativo Passo 6 – Sistema aprova cancelamento

| Ações do Ator 	|                                     Ações do Sistema                                    	|
|---------------	|:---------------------------------------------------------------------------------------:	|
|               	| 6- Sistema reprova cancelamento e envia o porquê não foi possível atender à solicitação 	|
|               	| 7- Sistema fecha ticket e não prossegue com o fluxo principal.                          	|

