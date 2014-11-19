## Tecnologias utilizadas

* Servidor Wildfly 8.1.0
* Java 8
* PostgreSQL 9.3.4

## Configurações

#### Módulo JDBC

Primeiramente baixe o driver do postgres: [postgres](https://github.com/prodigasistemas/gsan-persistence/tree/master/migracoes-operacional/drivers)

Agora você precisa subir o seu wildfly, para isso entre no diretório $WILDFLY_HOME/bin e execute o arquivo standalone.sh.

Depois que o wildfly estiver rodando abra um novo terminal neste mesmo diretório e execute os comandos a seguir:

# Adiciona o modulo do postgres no wildfly
./jboss-cli.sh --connect --commands='module add --name=org.postgresql --resources=<caminho_arquivo>/<nome_arquivo>.jar --dependencies=javax.api'

# Cria o pool de conexões
./jboss-cli.sh --connect --commands='./subsystem=datasources/jdbc-driver=postgres:add(driver-name="postgres", driver-module-name="org.postgresql", driver-xa-datasource-class-name="org.postgresql.xa.PGXADataSource")'

# Cria o datasource
./jboss-cli.sh --connect --commands='./subsystem=datasources/data-source=GsanDS:add(jndi-name=java:/jboss/datasources/GsanDS,connection-url= jdbc:postgresql://<ip_server>:5432/<database>,  driver-name=postgres, user-name=<usuer> , password=<passowrd>)'