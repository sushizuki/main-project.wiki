!https://github.com/sushizuki/main-project/blob/master/WebContent/img/sushi/sushizuki-logo.png!

h1. Summary
 
* "1. Convenções Gerais":#1-convenções-gerais
** "1.1. Nomenclatura de arquivos":#11-nomenclatura-de-arquivos
** "1.2. Localização de arquivos e obediência ao padrão arquitetural":#12-localização-de-arquivos-e-obediência-ao-padrão-arquitetural
*** "1.2.1. Localização de arquivos Java":#121-localização-de-arquivos-java
*** "1.2.2. Localização de arquivos JSP":#122-localização-de-arquivos-jsp
*** "1.2.3. Localização de arquivos CSS":#123-localização-de-arquivos-css
*** "1.2.4. Localização de arquivos JS":#124-localização-de-arquivos-js
** "1.3. Indentação":#13-indentação
** "1.4. Comentários":#14-comentários
*** "1.4.1. Comentários Java":#141-comentários-java
**** "1.4.1.1. Comentários de cabeçalho (Classes e Interfaces)":#1411-comentários-de-cabeçalho-classes-e-interfaces
**** "1.4.1.2. Comentários de Métodos e Construtores":#1412-comentários-de-métodos-e-construtores
**** "1.4.1.3. Comentários de Atributos":#1413-comentários-de-atributos
*** "1.4.2. Comentários HTML, XML":#142-comentários-html-xml
*** "1.4.3. Comentários CSS":#143-comentários-css
*** "1.4.4. Comentários Javascript":#144-comentários-javascript
** "1.5. Statements (Declarações)":#15-statements-declarações
*** "1.5.1. Número por linha":#151-número-por-linha
*** "1.5.2. Inicialização":#152-inicialização
*** "1.5.3. Localização":#153-localização
*** "1.5.4. Declarações de Classes e Interfaces":#154-declarações-de-classes-e-interfaces
** "1.6. Práticas de Programação":#16-práticas-de-programação
*** "1.6.1. Java":#161-java
**** "1.6.1.1. Permitindo acesso a Instâncias e Variáveis de Classes":#1611-permitindo-acesso-a-instâncias-e-variáveis-de-classes
**** "1.6.1.2. Constantes":#1612-constantes
**** "1.6.1.3. Atribuições de Variáveis":#1613-atribuições-de-variáveis
**** "1.6.1.4. Valores de Retorno":#1614-valores-de-retorno
** "1.6. Práticas de Commit":#16-práticas-de-commit
* "2. Convenções Java .java":#2-convenções-java-java
** "2.1. Nomenclatura":#21-nomenclatura
* "3. Convenções Java Server Pages .jsp":#3-convenções-java-server-pages-jsp
** "3.1. Convenções Hypertext Markup Language HTML (inerentes a JSP)":#31-convenções-hypertext-markup-language-html-inerentes-a-jsp
** "3.2 Convenções Java Server Pages Standard Tag Library (JSTL)":#32-convenções-java-server-pages-standard-tag-library-jstl 
* "4. Convenções Cascading Style Sheets .css":#4-convenções-cascading-style-sheets-css
* "5. Convenções Javascript .js":#5-convenções-javascript-js
** "5.1. Nomenclatura":#51-nomenclatura
** "5.2. Formatação de Código":#52-formatação-de-código

h1. Style Sheet

This document describes standards, conventions, practices and coding techniques for developing Sushizuki project.

Any topic not covered in this document should be checked at the following sources:
* "Java Coding Conventions":http://www.oracle.com/technetwork/java/javase/documentation/codeconvtoc-136057.html
* "Java Server Pages Conventions":http://www.oracle.com/technetwork/articles/javase/code-convention-138726.html
* "Web Conventions by W3C":https://www.w3.org/standards/
* "Web Conventions by Mozilla Development Network":https://developer.mozilla.org/en-US/docs/Web_Standards

h2. 1. General Conventions

h3. 1.1. File naming

Every file name must be written in English and be nouns, preferably. Try to keep simple and descritive file names, avoid using prepositions and conjunctions (like of, that, in...), usually nouns and verbs are enough to keep it clear and concise. 

Space, symbols, punctuation (except dot .) and any other special character (like ç), are forbidden in any file name. It's only allowed letters, numbers, hifens and underscores. The following table adds up the file naming rules:

|_.File type|_.Extension|_.Naming rule|
|Java code| .java|Follow Java conventions. First letter of every word must be uppercase. Use whole words, avoid acronyms and abreviations (unless the abbreviation is much more widely used than the long form, such as URL or HTML).|
|Java Server Page code| .jsp|First letter must be lowercase and every other following word must start uppercase. Use whole words, avoid acronyms and abreviations (unless the abbreviation is much more widely used than the long form, such as URL or HTML).|
|Stylesheet| .css|Use only lowercase letters. Separate words using hyphen. Versions must be suppressed in the file name, if needed be, use a descriptive comment inside the file at the beginning of it. The expression '.min', if existing, must be kept, as it indicates that it's a minified version (compressed for size improvement)|
|Javascript| .js|Use only lowercase letters. Separate words using hyphen. Versions must be kept in the file name, put them at the end of the file name using dots.  The expression '.min', if existing, must be kept, as it indicates that it's a minified version (compressed for size improvement). E.g.: jquery-1.9.1.min.js|
|Image| .png, .jpg, .gif|Preferably use .png images and avoid other image file types. Use only lowercase letters, be concise abreviating when necessary, keep a meaningful name. Use hyphen to separate words.|
|Markup language| .html, .xml|Use the same rule of .jsp files, never use .htm extension file.|
|Java libs| .jar|Use same rule of .js files (Javascript)|

h3. 1.2. File location and Architechtural Pattern pursue

!https://raw.githubusercontent.com/sushizuki/main-project/master/ImagesWIKI/dir.PNG!

The above image describes the project's file tree, built in order to make it easier to code a MVC (_Model View Controller_) software architectural pattern. Obviously a component of MVC is not only represented by a folder in a directory, but it must be made clear the three different components throughout a well defined file structure to be consistent.

The component _View_ is mainly under WebContent. _Model_ and _Controller_ under the directory **src**. _Controller_ is better specified in a folder of same name under src.

h4. 1.2.1. Java files location

Every Java file must be located under **src** in which we have 3 folders, said as packages, controller, dao and domain. _Model_ e _Controller_ must be coded there.

All **Java Servlets**, basically coding the Controller component, are responsable for forms and redirections, also to manage success, error and general infos resulted from internal processing. These files must be under **src > controller**.

Libraries must be under **WebContent > WEB-INF > lib**

h4. 1.2.2. JSP files location

JSP files, coding the View component, must be under **WebContent** and 
**WebContent > adm**, the last one only the administrator has access after logging in.

h4. 1.2.3. CSS files location

CSS files will be put in **WebContent > css**.

h4. 1.2.4. Localização de arquivos JS

Javascript (.js) files will be put in **WebContent > js**.

h3. 1.3. Indentation

Default indenting (a TAB) is equal to 4 simple spaces, except for HTML and XML code, in which a tab must be equivalent to 2 simple spaces, as they usually form longer nested structures. 

h3. 1.4. Comments

h4. 1.4.1. Java comments

_Doc Comments_ must be used in order to Javadoc to generate API documentation in the future. With that said, comments must preceed classes, interfaces, attributes, constructors and methods. It has two parts: **description** followed by **tags** like @param, @return, @see.

h5. 1.4.1.1. Header comments (Classes and Interfaces)

Must preceed the package declaration and describe briefly the class purpose. E.g.:

<pre>
  /**
   * Client.java to define Client 
   * Used for client users objects.
   *
   */

    package domain;

    public class Client extends User {
    ...
</pre>

DO NOT use @author and @version tags.

h5. 1.4.1.2. Methods and constructors comments

Devem anteceder a declaração do método ou construtor. A primeira linha deve conter o nome do método e uma breve descrição de sua funcionalidade. Caso o método contenha parâmetros, valor de retorno ou lance exceção deverão obrigatoriamente ser utilizadas a tags @param, @return, @throws respectivamente descrevendo os parâmetros, o valor de retorno e os tipos de exceções que podem ocorrer.

<pre>
    ...
    /**
     * getAdministratorById to get an Administrator User with a provided id
     * @param id an integer number representing the administrator id
     * @return the administrator object
     * @throws UserNotFoundException if the method can't find an administrator 
     *                               with the provided id
     */

   private Administrator getAdministratorById(int id) throws UserNotFoundException{
        ...
        return administrator;
    }
</pre>

h5. 1.4.1.3. Comentários de Atributos

Não são obrigatórios e devem somente ser utilizados quando necessário maior esclarecimento a respeito do atributo.

h4. 1.4.2. Comentários HTML, XML

A não ser que se esteja extremamente claro e visível seu início e fim, blocos de fechamento de @<div>@ devem ser seguidos na mesma linha de um comentário indicando qual @<div>@ está sendo fechada. Exemplo:

<pre>
    <div class="content">
        ...
    </div><!-- End content--!>
</pre>

Começo e fim de seções, div ou qualquer bloco lógico-semântico também devem ser descritas, com um comentário visível acima do bloco. Exemplo:

<pre>
    <!--Navigation bar--!>
    <nav id="mainmenu" class="mainmenu">
        ...
    </nav><!--End navigation bar --!>
</pre> 

h4. 1.4.3. Comentários CSS

Agrupe seções por um comentário com o nome da seção. 
Separe seções com nova linha. 
Por exemplo : 

<pre>
    
    /* Header */

    #adw-header {}

    /* Footer */

   #adw-footer {}

  /* Gallery */

  .adw-gallery {}

</pre>
h4. 1.4.4. Comentários Javascript

Precisam anteceder funções, variáveis, e blocos de código funcionais (quando necessário) informando brevemente o propósito e/ou como é utilizado. Exemplo:

<pre>
    //Check if input's content is a valid email
    function isEmail(email) {
        var pattern = new RegExp(/^([\w-\.]+@([\w-]+\.)+[\w-]{2,4})?$/);
        return pattern.test(email);
    }
</pre>

Quando uma variável ou função não é extremamente clara sobre seu propósito, deve-se obrigatoriamente utilizar um comentário descritivo.

<pre>
    // construct a Date from relative date, and offset's time
    var time = new Date(relative_date);
</pre>

h3. 1.5. _Statements_ (Declarações)

h4. 1.5.1. Número por linha

Faça uma declaração por linha para facilitar quando for necessário comentar. 
Como por exemplo: 

<pre>
   private int id; // product code 
   private String name; // name of the product
   private String description; // description of the product
</pre>

Não faça isso:

<pre>
   private String name, description; // WRONG! 
</pre>

h4. 1.5.2. Inicialização

Sempre inicialize variáveis quando declaradas.

<pre>
   private int id = 0; // product code 
   private String name =  null; // name of the product
   private String description = null; // description of the product
   
</pre>

h4. 1.5.3. Localização

Todas as declarações devam ser feitas no início dos blocos em que serão utilizadas. 

<pre>
   void doGet(HttpServletRequest request, HttpServletResponse response){
		
     RequestDispatcher view = null; // beginning of method block
     HttpSession session = request.getSession(true);
     String action = request.getParameter("action");
			
       if(action == null || action.isEmpty()){
         action = "getOrder"; // beginning of "if" block
         ...
       }
  }
</pre>


A única exceção para regra acima são índices de for loops, que em Java podem ser declarados dentro do próprio for: 


<pre>
    for (int i = 0; i < maxLoops; i++) { ... }
</pre>


h4. 1.5.4. Declarações de Classes e Interfaces

Ao codificar as classes e interfaces Java, as seguintes regras de formatação devem ser seguidas:

   * 1. Não há espaço entre um nome do método e o parêntese"(" para começar sua lista de parâmetros. 

   * 2. Abrir chaves "{" aparece no final da mesma linha que o comando de declaração da classe. 

   * 3. Chave de fechamento "}" inicia uma linha por si só recuado para coincidir com a sua declaração de abertura correspondente, exceto quando é uma declaração nula a "}" deve aparecer imediatamente após o "{"

<pre>
        public Client(Address address){
		this.setAddress(address);
	}
	
	public int getId(){
		return id;
	}

	public void setId(int id){
		this.id = id;
	}

</pre>


Os métodos são separados por uma linha em branco


h3. 1.6. Práticas de Programação

h4. 1.6.1. Java
 
h5. 1.6.1.1. Permitindo acesso a instâncias e variáveis de classes

Não faça nenhuma instância ou variáveis de classes publicas sem um bom motivo.  

Um exemplo do uso apropriado  de  variáveis públicas é o caso em que a classe é essencialmente uma estrutura de dados, sem comportamento. Em outras palavras, se você teria usado uma struct em vez de uma classe, então é apropriado fazer variáveis públicas.

h5. 1.6.1.2. Constantes

Constantes numéricas não devem ser codificadas diretamente, com exceção de -1, 0, e 1. Estes podem aparecer dentro em foor loops como valores de contagem.   

h5. 1.6.1.3. Atribuições de variáveis

Evite atribuir o mesmo valor para várias variáveis em uma mesma instrução. Isso dificulta legibilidade do código.

Não use o operador de atribuição em um lugar onde ele pode ser facilmente confundido com o operador de igualdade.


h5. 1.6.1.4. Valores de retorno

Toda função deve conter apenas um retorno no final do seu escopo.
Não faça o exemplo a seguir:

<pre>
  public Command getCommand(String name) {
    if (this.commands.containsKey(name)) {
      return this.commands.get(name);
    }
    return null;
  }
</pre>          

O correto é: 

<pre>
  public Command getCommand(String name) {
    Command command = null;   
    if (this.commands.containsKey(name)) {
      command = this.commands.get(name);
    }
    return command;
  }
</pre>
         

h3. 1.7. Práticas de _commit_

Todos os commits devem ser escritos em inglês com um comentário sucinto informando o que foi alterado.

h2. 2. Convenções Java .java

h3. 2.1. Nomenclatura

|Tipo|Descrição|Exemplo|
|Classe|O nome deve ser significativo. A primeira letra da palavra deve ser maiúscula, caso haja mais de uma palavra a primeira letra da palavra seguinte também deve ser maiúscula. Não utilizar underline e abreviações.|<pre>class ProductController{}</pre>|
|Atributo|O nome deve ser significativo. A primeira letra da palavra deve ser minúscula, caso haja mais de uma palavra a primeira letra da palavra seguinte deve ser maiúscula. Não utilizar underline e abreviações.|@private User user;@|
|Método|O nome deve ser significativo. A primeira letra da palavra deve ser minúscula, caso haja mais de uma palavra a primeira letra da palavra seguinte deve ser maiúscula. Não utilizar underline e abreviações.|<pre>public HttpSession getSession(){}</pre>|

h2. 3. Convenções _Java Server Pages_ .jsp

h3. 3.1. Convenções _Hypertext Markup Language HTML_ (inerentes a JSP) 

Utilizar sempre a tag DOCTYPE (tipo do documento) na primeira linha.

@<!DOCTYPE HTML>@

As tags devem ser escritas em letras minúsculas, com exceção da tag DOCTYPE, que por convenção geral utiliza-se maiúscula.

@<button>Confirmar Pedido</button>@

Todas as tags devem ser fechadas (</>), inclusive meta tags e outras tags compostas somente de uma única combinação de <>.

@<p>Informe a data e horário para coleta do seu pedido.</p>@

@<meta charset="utf-8" />@

Linhas em branco devem ser utilizadas apenas para separar blocos lógicos. 

!https://github.com/sushizuki/main-project/blob/master/ImagesWIKI/blocosHTML.png!

Tentar ao máximo abrir e fechar os elementos na mesma linha, caso não caiba em uma única linha na tela, é preciso quebrar em mais linhas e abrir o elemento na mesma linha em que se inicia e fechar o elemento na mesma linha que se encerra o elemento. Exceto quando há dentro do elemento, mais de um elemento. Fazer da legibilidade uma regra.

* Elemento abrindo e fechando na mesma linha
@<p>Telefone: 88485738</p>@
* Elemento em mais de uma linha

!https://github.com/sushizuki/main-project/blob/master/ImagesWIKI/elementoGrande.png!

* Elemento com mais de um elemento dentro

!https://github.com/sushizuki/main-project/blob/master/ImagesWIKI/muitosElemento.png!

Agrupar com um comentário a inserção dos arquivos Javascript ao final do documento antes da tag de fechamento de body @</body>@. Caso não esteja explícito a funcionalidade que o arquivo javascript inserido produz, utilizar um comentário para informação. Exemplo:

<pre>
    <!-- Javascripts -->
    <script src="js/jquery-1.9.1.min.js"></script>
    <script src="js/bootstrap.min.js"></script>
    <script src="js/jquery.sequence-min.js"></script> <!-- Slider -->
</pre>

h3. 3.2. Convenções _Java Server Pages Standard Tag Library_ (JSTL)  

Tag libs devem sempre ser declaradas no início do arquivo, após a tag de encoding do JSP:

<pre>
    <%@page contentType="text/html; charset=UTF-8" %>
    <%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>
</pre>

h2. 4. Convenções _Cascading Style Sheets_ .css

Deve-se sempre fazer uso da estrutura de colunas do bootstrap, implementada através das classes "col-md-_colunas_", "col-sm-_colunas_", "col-xs-_colunas_" em divs, em que _colunas_ é um inteiro entre 1 e 12 representando quantas colunas serão utilizadas em uma tela desktop convencional (md), tablet (sm), celular (xs), respectivamente. Ver: "http://getbootstrap.com/css/#grid-options":Bootstrap CSS Grids

É preferível agrupar todo o código CSS em áreas relacionadas, de forma a centralizar os estilos para facilitar manutenção. Por exemplo, não espalhar pelo começo, meio e fim do arquivo css códigos que modificam o menu, o apropriado é reunir todo o código semelhante, fazer um agrupamento semântico e devidamente comentar o bloco.


h2. 5. Convenções Javascript .js

h3. 5.1. Nomenclatura

|Tipo|Descrição|Exemplo|
|Funções|O nome deve ser significativo. A primeira letra da palavra deve ser minúscula, caso haja mais de uma palavra a primeira letra da palavra seguinte deve ser maiúscula. Não utilizar underline e abreviações.|<pre>function setHookCallBack(){}</pre>|
|Variáveis|O nome deve ser significativo. A primeira letra da palavra deve ser minúscula, caso haja mais de uma palavra a primeira letra da palavra seguinte deve ser maiúscula. Não utilizar underline e abreviações.|var hookCallBack|
|Constantes|O nome deve ser significativo.Todas as letras devem ser maiúsculas,caso haja mais de uma palavra, elas devem ser separadas por underline |<pre> CONST_VALUE</pre>|
|Nomes de Arquivos|O nome deve sempre ser minúsculo para evitar confusões em plataformas case-sensitive, caso haja mais de uma palavra, elas devem ser separadas por um hífen "-" |<pre> main-menu.js </pre>|


h3. 5.2. Formatação de Código

- Chaves: Sempre abra chaves "{" na mesma linha que o comando de declaração da classe ou função. Faça como o exemplo: 

<pre>
   function isDate(){
   }

</pre> 

- Parênteses: Devem ser usados com moderação e apenas quando requerido pela sintaxe e semântica, e nunca use parênteses para operadores unários, como delete, typeof e void. 

- Strings: Para consistência use aspas simples (') em vez de aspas duplas (").