!https://github.com/sushizuki/main-project/blob/master/WebContent/img/sushi/sushizuki-logo.png!

h1. Especificação Suplementar

h2. Histórico de Revisões

|_.Versão|_.Data|_.Descrição|_.Autor|
|1.0|01/08/2015|Criação do documento|Jessica Suzuki|
|1.1|03/09/2015|Preenchimento do Documento|Átilla Galilo|
|1.2|08/10/2015|Adição de descrição das especificações|Átilla Gallio|
|1.4|08/10/2015|Formatação na WIKI|Jessica Suzuki|

h2. 1. Introdução

h3. 1.1. Finalidade

Este documento tem como finalidade mostrar uma visão geral de todos os requisitos do projeto,  que não não se encaixam nos casos de uso e em seu modelo.

h3. 1.2. Escopo

Essa especificação suplementar foi feita para auxiliar o desenvolvimento do projeto Sushizuki, um sistema web para fazer encomendas de tipos específicos de comida japonesa.

h3. 1.3. Visão Geral

O documento está organizado de acordo com as convenções de requisitos do FURPS+, dividindo-os em tópicos distintos onde, dentro deles, estão listados todos os requisitos daquele determinado tipo.

h2. 2. Funcionalidade

*2.1 O usuário pode ver a localização de busca do pedido, através de um mapa.*
O mapa será importado através da API do google maps e nele será plotado a localização do sushizuki.

*2.2 A senha, quando digitada pelo usuário, deve aparecer com asteriscos (*) no lugar dos caracteres.*
Será feita através de uma simples classe de substituição de caracteres por asteriscos.

*2.3 Cada pedido deve ser associado a um identificador único.*
Ao ser guardado no banco, o pedido irá possuir um atributo único chamado id. Através dele o pedido poderá ser localizado.

*2.4 O usuário deve ser notificado quando o pedido for confirmado.*
O usuário será notificado no email já previamente registrado por ele.

*2.5 O usuário poderá escolher formas de pagamento diferentes.*
Um campo de seleção de forma de pagamento será mostrado quando o usuário estiver fazendo o pedido.

*2.6 O usuário poderá escolher se vai agendar o pedido ou pedir entrega.*
No momento do pedido existirá um campo exclusivo de escolha de entrega ou agendamento de pedido. O usuário também deverá informar o horário de agendamento.

h2. 3. Usabilidade

*3.1 O sistema deverá mostrar quando o usuário errar seus dados.*
Através de validação dos dados de login, o sistema irá mostrar quando o usuário digitar login ou senha de forma errônea.

*3.2 O sistema apresentará uma tela de confirmação de pedido.*
Após a realização do pedido, o sistema irá mostrar uma tela de confirmação, mostando todas as informações do pedido realizado, funcionando como um resumo.

*3.3 Todas as páginas do website utilizarão o mesmo padrão de cores da homepage.*
As cores do website serão vermelho e branco, todas as paginas obrigatoriamente possuirão elementos nessas cores.

h2. 4. Desempenho

*4.1 O sistema deverá responder à uma transação de informações em, no máximo, 1 minuto.*
O timeout da requisição http será setado para 1 minuto, mostrando assim uma página de erro se o tempo for ultrapassado.

h2. 5. Desempenho

*5.1 O sistema deverá ser compatível com os navegadores Mozilla Firefox e Google Chrome.*
O sistema será testado nesses dois navegadores para que possa ser feito uma checagem para ver se o sistema está funcionando em ambos.

*5.2 O layout deverá ser responsivo para atender interfaces menores.*
A responsividade do sistema será desenvolvida com o auxilio do bootstrap. 

h2. 6. Restrições de Design

* O sistema deverá ser implementado em JSP.
* O frontend deverá utilizar bootstrap para sua composição.
* O processo a ser seguido deverá ser o RUP ágil.

