# Docker Run – Apache, PHP, MariaDB & phpMyAdmin

This project demonstrates how to run a simple web development environment using Docker Run without Docker Compose.

## Technologies

- Docker
- Apache with PHP 8.5
- MariaDB 12.3
- phpMyAdmin 5.2
- Docker Bridge Network

## 1. Create a Docker Network

```bash
docker network create dbe-netzwerk
```

## 2. Start MariaDB

```bash
docker run -d --name mariadb-run --network dbe-netzwerk -e MYSQL_ROOT_PASSWORD=geheim -e MYSQL_DATABASE=exampledb -e MYSQL_USER=webuser -e MYSQL_PASSWORD=webpass mariadb:12.3
```

**Note:** The passwords are for local testing only. Use secure secret management for production.

## 3. Start Apache with PHP

Create an `html` folder containing an `index.php` file:

```php
<?php
phpinfo();
?>
```

Run the container in Windows PowerShell from the project directory:

```powershell
docker run -d --name apache-run --network dbe-netzwerk -p 8080:80 -v "${PWD}/html:/var/www/html" php:8.5-apache
```

Open: http://localhost:8080

## 4. Start phpMyAdmin

```bash
docker run -d --name myadmin-run --network dbe-netzwerk -p 8081:80 -e PMA_HOST=mariadb-run phpmyadmin:5.2
```

Open: http://localhost:8081

Login credentials for local testing:

- Username: `webuser`
- Password: `webpass`
- Database: `exampledb`

## 5. Check Running Containers

```bash
docker ps
```

## Project Structure

```text
docker-run/
├── html/
│   └── index.php
└── README.md
```

## Learning Objectives

- Create a custom Docker network.
- Run containers using `docker run`.
- Connect multiple containers through a shared network.
- Configure environment variables and port mappings.
- Use bind mounts for local PHP development.
- Manage MariaDB with phpMyAdmin.

## Purpose

This project was created as part of the DBE Academy Full Stack Web Developer training.
