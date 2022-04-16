# install Keycloak
    $ mkdir keycloak
    $ cd keycloak/
    $ wget https://github.com/keycloak/keycloak/releases/download/17.0.1/keycloak-17.0.1.zip
    $ unzip keycloak-17.0.1.zip
# start Keycloak
    $ cd keycloak-17.0.1/
    $ bin/kc.sh start-dev
    ... works only for localhost URLs
    $ bin/kc.sh start
    ERROR: You can not 'start' the server in development mode. Please re-build the server first, using 'kc.sh build' for the default production mode.
    $ bin/kc.sh build
    Updating the configuration and installing your custom providers, if any. Please wait.
    2022-04-15 22:29:56,612 INFO  [io.quarkus.deployment.QuarkusAugmentor] (main) Quarkus augmentation completed in 16936ms
    Server configuration updated and persisted. Run the following command to review the configuration:
    
    	kc.sh show-config
    
    $ bin/kc.sh show-config
    ...
    $ bin/kc.sh build --db postgres
    "postgres must already be set up as described in earlier steps"
    $ bin/kc.sh start --hostname=mydomain.com --db-url-host localhost --db-username keycloak --db-password <my-password> --proxy=edge
# use Keycloak
According to needs, follow one the guides at keycloak.org to further configure Keycloak.