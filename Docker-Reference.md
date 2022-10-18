

   # Docker Quick sample web-application with mysql using bridge network 

 
    docker network ls

    docker network create --driver bridge --subnet 182.18.0.1/24 --gateway 182.18.0.1 wp-mysql-network

    docker run -d -e MYSQL_ROOT_PASSWORD=db_pass123 --name=mysql-db --network=wp-mysql-network mysql:5.6

    docker run --network=wp-mysql-network -e DB_Host=mysql-db -e DB_Password=db_pass123 -p 38080:8080 --name webapp --link mysql-db:mysql-db -d kodekloud/simple-webapp-mysql
`