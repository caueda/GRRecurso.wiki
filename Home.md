# Projeto de Estudo JavaServer Faces.

Projeto criado para estudos e avaliações de frameworks.
A ultima atualização incorporou algumas telas para listagem e pequenas edições na tabela de usuários construídas com a tecnologia Angular 2. A funcionalidade está disponível logo que se loga na aplicação, através de um botão "Go Angular".
Nos testes iniciais, a página se encontra liberada (não precisa de login), para tanto, basta acessar a URL:
http://host:port/<contexto da aplicação>/angular/usuario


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
   Login: admin@admin.com
   Senha: welcome1

