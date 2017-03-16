# Projeto de Estudo JavaServer Faces.

**Requisitos:**

Maven instalado e configurado.
Eclipse com plugin para GIT ou o GIT Client.

Banco de dados MySQL.

1. Logar com o root: 
$ mysql -u root
2. Criar um banco grrecurso:
mysql> create database grrecurso;

3. Criar um usuário e dar todos os direitos no esquema grrecurso:

mysql> create user 'grrecurso'@'localhost' identified by 'welcome1';

mysql> grant all on grrecurso.* to 'grrecurso'@'localhost';

Servidor de aplicação: Wildfly 9 ou superior.

1. Configurar o módulo para o driver MySQL (utilizar o próprio driver que se encontra em WEB-INF/lib).

2. Criar um datasource para o banco grrecurso no arquivo standalone.xml

3. Importar o banco de dados a partir do script grrecurso.sql

4. Para logar no sistema GRRecurso utilizar:
   Login: developer@test.com
   Senha: welcome1

