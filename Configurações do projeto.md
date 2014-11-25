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