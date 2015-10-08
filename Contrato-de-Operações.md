!https://github.com/sushizuki/main-project/blob/master/WebContent/img/sushi/sushizuki-logo.png!

h1. Contrato de Operações

h2. Histórico de Revisões

|_.Versão|_.Data|_.Descrição|_.Autor|
|1.0|25/08/2015|Criação do documento|Jessica Suzuki|
|1.1|10/09/2015|Adição de operações do sistema|Guilherme da Luz|
|1.2|08/10/2015|Formatação na WIKI|Jessica Suzuki|

h2. 1. Operações

h3. 1.1 Realizar Login

Nome: realizarLogin()
Responsabilidades: Identificar Usuário
Tipo: Sistema
Referências cruzadas: Funções do sistema: UC03.
Anotações:
Exceções: Se usuário não existir, indicar erro de usuário não cadastrado; se senha for incorreta, indicar erro de senha incorreta
Saída: Autentica usuário.
Pré-condições: Usuário deverá ter sido cadastrado previamente
Pós-condições: Usuário foi identificado pelo sistema.

h3. 1.2 Emitir Confirmação

Nome: emitirConfirmação()
Responsabilidades: Enviar e-mail e SMS ao usuário e ao administrador a cada novo pedido gerado
Tipo: Sistema
Referências cruzadas: Funções do sistema: UC08, UC05.
Anotações: Adicionais de item: Cream cheese,sushi hot; adicionais de pedido: hashi, sachê de molho shoyu, gengibre e wasabi
Exceções: 
Saída: Envia e-mail ao cliente e SMS ao administrador com dados do pedido.
Pré-condições: Um pedido deve ter sido feito.
Pós-condições: Sistema enviou email ao cliente e SMS ao administrador com dados do pedido.

h3. 1.3 Agendar Recebimento

Nome: agendarRecebimento()
Responsabilidades: Permitir que o cliente selecione a forma de recebimento do seu pedido entre receber em casa ou retirar o pedido.
Tipo: Sistema
Referências cruzadas: Funções do sistema: UC07
Anotações:
Exceções: Se não houver endereço cadastrado, mostrar mensagem de erro;
Saída: Autentica usuário.
Pré-condições: O usuário deverá ter adicionado itens ao pedido
Pós-condições: O sistema persistiu os dados para recebimento do pedido: Dados de entrega (nome, endereço e telefone) ou Dados de busca (nome, telefone) no banco de dados.
