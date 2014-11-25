## Tecnologias utilizadas

* Servidor Wildfly 8.1.0
* Java 8
* PostgreSQL 9.3.4

## Configurações

#### Módulo JDBC

Primeiramente baixe o driver do postgres: [postgres](https://github.com/prodigasistemas/gsan-persistence/tree/master/migracoes-operacional/drivers)

Agora você precisa subir o seu wildfly, para isso entre no diretório $WILDFLY_HOME/bin e execute o arquivo standalone.sh.

Depois que o wildfly estiver rodando abra um novo terminal neste mesmo diretório e execute os comandos a seguir:

https://github.com/prodigasistemas/gsan-operacional/blob/master/scripts/datasource-config.sh

## Deploy do projeto

Essa parte é simples:

* Clone o projeto
* Crie o pacote war (mvn package) ou adicione pela IDE ao servidor
* Inicie o servidor

Observações: O [gsan-persistence](https://github.com/prodigasistemas/gsan-persistence) é quem possui as configurações de banco de dados.

E o arquivo [persistence.xml](https://github.com/prodigasistemas/gsan-persistence/blob/master/src/main/resources/META-INF/persistence.xml) é quem aponta para o datasource configurado anteriormente (java:jboss/datasources/GsanDS)