# PostgreSQL
## install postgres
    $ sudo apt update
    $ sudo apt install postgresql postgresql-contrib
    $ sudo systemctl start postgresql.service
    $ sudo passwd postgres
## set up keycloak user and database
    $ sudo su - postgres
    postgres@ubuntu-s-1vcpu-2gb-01:~$ psql
    psql (12.9 (Ubuntu 12.9-0ubuntu0.20.04.1))
    Type "help" for help.
    
    postgres=# CREATE DATABASE keycloak;
    CREATE DATABASE
    postgres=# create user keycloak with encrypted password '<your-password>';
    CREATE ROLE
    postgres=# GRANT ALL PRIVILEGES ON keycloak.* TO keycloak
