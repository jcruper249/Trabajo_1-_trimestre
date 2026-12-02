# Trabajo_1-_trimestre
## Paso 1: Configuración de dominios locales
Primero, añadimos los dominios solicitados para que apunten a la IP local de nuestra maquina para ello abrimos el fichero hosts
```
sudo nano /etc/hosts
```
Y añadimos las siguientes lineas
```
127.0.0.1 centro.intranet
127.0.0.1 departamentos.centro.intranet
127.0.0.1 servidor2.centro.intranet
```
## Paso 2: Instalación de Apache, PHP, MySQL y módulos necesarios
Actualizamos los repositorios e instalamos Apache, el servidor de base de datos MariaDB y PHP junto con los módulos necesarios para WordPress y MySQL:
```
sudo apt update
sudo apt install apache2 mariadb-server php libapache2-mod-php php-mysql php-cli php-curl php-gd php-mbstring php-xml php-zip -y
```
Ahora comprobamos que este activo
```
sudo systemctl enable --now apache2
```

## Paso 3: Configuración del sitio 1 (centro.intranet con WordPress)
**1. Crear la base de datos para WordPress:**
```
sudo mysql -u root
```
Dentro de la consola de MySQL, ejecuta:
```mysql
CREATE DATABASE wordpress_db;
CREATE USER 'jesus'@'localhost' IDENTIFIED BY 'contraseña_segur';
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'jesus'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```
**2. Descargar y configurar WordPress:**
```bash
cd /var/www/
sudo wget https://wordpress.org/latest.tar.gz
sudo tar -xzvf latest.tar.gz
sudo mv wordpress html_wordpress
sudo chown -R www-data:www-data /var/www/html_wordpress
sudo chmod -R 755 /var/www/html_wordpress
```
**3. Crear el archivo VirtualHost para Apache:**
Crea el archivo de configuración:
```bash
sudo nano /etc/apache2/sites-available/centro-intranet.conf
```
Añade el siguiente contenido:
```
<VirtualHost *:80>
    ServerName centro.intranet
    DocumentRoot /var/www/html_wordpress

    <Directory /var/www/html_wordpress>
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/wordpress_error.log
    CustomLog ${APACHE_LOG_DIR}/wordpress_access.log combined
</VirtualHost>
```


