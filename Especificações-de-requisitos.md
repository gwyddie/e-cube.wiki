# Regras de Negócio de Caso de Uso

* **RN1:** As contas de acesso só serão criadas após a validação do e-mail do solicitante

* **RN2:** O link de validação de e-mail expira em 1 hora

* **RN3:** Solicitações de cancelamento de pedidos somente até 3 dias úteis

* **RN4:** Cliente precisa estar logado para realizar uma compra


## Caso de uso – UC-0001 - Finalizar compra

| **Complexidade**      | Alta |
|-----------------------|:---------:|
| **Regras de negócio** | RN1 e RN2 |
| **Pré-Condições**     | Cliente colocou os livros no carrinho e está na tela de _checkout_ |
| **Pós-Condições**     | - Liberar _e-book_ se pagamento estiver efetivado corretamente por cartão de crédito <br> - Aguardar confirmação de pagamento de boleto bancário para liberação do _e-book_ |


### Fluxo Principal

1. Cliente coloca livros no carrinho

1. Cliente clica em finalizar compra

1. Sistema verifica se o cliente está logado

1. Sistema solicita método de pagamento

1. Cliente seleciona método de pagamento

1. Sistema valida forma de pagamento

1. Sistema exibe número de protocolo de pedido e libera o _e-book_


### Fluxos Alternativos

1. **Fluxo alternativo (3):** Opção de escolha de _login_ (conforme RN4)

     1. Sistema informa que é necessário realizar _login_

     1. Cliente escolhe opção de realizar _login_

     1. Sistema valida dados de acesso, se dados estiverem corretos o sistema retorna ao fluxo principal.


1. **Fluxo alternativo (3):** Opção de escolha de registrar-se (conforme RN4)

     1. Sistema informa que é necessário realizar _login_

     1. Cliente escolhe opção de registrar

     1. Fluxo segue para o caso de uso UC-0002

     1. Retorno para o fluxo principal


1. **Fluxo alternativo (7):** Sistema exibe número do protocolo e libera o _e-book_

     1. Sistema verifica o método de pagamento. Se for boleto bancário, o sistema aguarda confirmação de pagamento do banco para realizar liberação do _e-book_ e apresenta somente o número de protocolo do pedido.


## Caso de uso – UC-0002 - Registro

| **Complexidade**      | Baixa |
|-----------------------|:-----:|
| **Regras de negócio** | RN1 e RN2 |
| **Pré-Condições**     | Cliente solicita registro no sistema |
| **Pós-Condições**     |  |


### Fluxo Principal

1. Cliente solicita registro

1. Sistema redireciona para página de registro

1. Cliente preenche dados solicitados

1. Sistema realiza validação de dados

1. Sistema envia e-mail para confirmação de registro

1. Cliente confirma validação de e-mail


### Fluxo Alternativos

1. **Fluxo alternativo (4):** Validação de e-mail e CPF

     1. Sistema informa que dados estão inválidos e solicita alteração

     1. Cliente preenche novos dados e solicita registro

     1. Sistema verifica dados novamente e, se houver dados inválidos ele retorna para o passo 4, ou caso tudo esteja preenchido corretamente, retorna-se ao fluxo principal.


## Caso de uso – UC-0003 - Solicitar cancelamento de pedido

| **Complexidade**      | Média |
|-----------------------|:-----:|
| **Regras de negócio** | RN3 |
| **Pré-Condições**     | Cliente solicita cancelamento de um pedido |
| **Pós-Condições**     |  |


### Fluxo Principal

1. Cliente realiza _login_ no sistema

1. Cliente visualiza todos os pedidos

1. Cliente seleciona pedido que deseja realizar cancelamento

1. Sistema abre _ticket_ para área de suporte

1. Sistema aguarda recebimento de status da área de suporte

1. Sistema solicita dados bancários para devolução de valores


### Fluxo Alternativos

1. **Fluxo alternativo (6):** Sistema aprova cancelamento

     1. Sistema reprova cancelamento e envia o porquê não foi possível atender à solicitação

     1. Sistema fecha _ticket_ e não prossegue com o fluxo principal
