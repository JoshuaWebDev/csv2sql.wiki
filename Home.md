# Bem vindo ao Wiki do **csv2sql**!

O **CSV2SQL** é uma ferramenta criada para automatizar tarefas de migração de um banco de dados de um SGBD qualquer para outro.

## Pré-requisitos

* É necessário ter o PHP instalado **a partir** da versão 4.3.0
* O programa roda no terminal, então é importante que o CLI SAPI esteja habilitado. Em caso de dúvidas sobre o que é o CLI SAPI consulte:
  * http://php.net/manual/pt_BR/features.commandline.php
  * https://joshuawebdev.wordpress.com/2018/12/10/escrevendo-codigo-php-no-terminal/
* É importante que o arquivo csv a ser manipulado esteja na mesma pasta do csv2sql

## Sintaxe

`php csv2sql.php <nome_do_arquivo>.csv <nome_da_tabela_que_será_criada>`

Onde:

* **<nome_do_arquivo>.csv** é o nome do arquivo que será convertido para scripts em sql
* **<nome_da_tabela>** é o nome que receberá a tabela que será criada a partir do arquivo csv

### Nota
A strings geradas por **csv2sql** serão exibidas na tela do terminal, porém é possível enviá-las para um arquivo de texto através do seguinte comando:

`php csv2sql.php <nome_do_arquivo>.csv <nome_da_tabela_que_será_criada> > <nome_do_arquivo>.sql`

onde **<nome_do_arquivo>.sql** é o aquivo que conterá as queries geradas por **csv2sql**

## Exemplos

### Execução padrão

`php csv2sql.php dados.csv tab_clientes`

Isso exibirá na tela as queries que foram geradas para criar a tabela tab_clientes a partir do arquivo dados.csv

### Escrevendo em arquivo

`php csv2sql.php dados.csv tab_clientes > queries.sql`

Isso criará um arquivo de texto chamado queries.sql contendo a saída gerada por csv2sql