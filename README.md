# Servidor web interno para un instituto

Guía paso a paso para montar la intranet de un instituto con **Apache**, **WordPress**, una **aplicación Python (mod_wsgi)** protegida con autenticación, **AWStats** y un segundo servidor **Nginx** en el puerto 8080 con **PHP** y **phpMyAdmin**.

> Sistema de referencia: **Ubuntu 26.04 LTS** (PHP 8.5, MySQL 8.4).
> Si tu sistema trae otra versión de PHP (Ubuntu 24.04 → 8.3, Ubuntu 22.04 → 8.1, Debian 12 → 8.2), cambia `8.5` por la tuya en los comandos y ficheros. Puedes verla con `php -v`.

---

## Índice

- [0. Esquema final](#0-esquema-final)
- [1. Preparación del sistema y archivo hosts](#1-preparación-del-sistema-y-archivo-hosts)
   - [1.1 Actualizar el sistema](#11-actualizar-el-sistema)
   - [1.2 Resolver los dominios con el archivo hosts](#12-resolver-los-dominios-con-el-archivo-hosts)
- [2. Instalación de Apache](#2-instalación-de-apache)
- [3. Módulos para PHP y MySQL](#3-módulos-para-php-y-mysql)
   - [3.1 Instalar MySQL Server](#31-instalar-mysql-server)
   - [3.2 Instalar PHP, el módulo de Apache y la extensión de MySQL](#32-instalar-php-el-módulo-de-apache-y-la-extensión-de-mysql)
   - [3.3 Activar los módulos](#33-activar-los-módulos)
- [4. Instalación y configuración de WordPress (centro.intranet)](#4-instalación-y-configuración-de-wordpress-centrointranet)
   - [4.1 Crear la base de datos y el usuario](#41-crear-la-base-de-datos-y-el-usuario)
   - [4.2 Descargar WordPress](#42-descargar-wordpress)
   - [4.3 Configurar wp-config.php](#43-configurar-wp-configphp)
   - [4.4 Permisos](#44-permisos)
   - [4.5 VirtualHost de centro.intranet](#45-virtualhost-de-centrointranet)
   - [4.6 Asistente de instalación](#46-asistente-de-instalación)
- [5. Módulo WSGI y aplicación Python (departamentos.centro.intranet)](#5-módulo-wsgi-y-aplicación-python-departamentoscentrointranet)
   - [5.1 Instalar y activar mod_wsgi](#51-instalar-y-activar-mod_wsgi)
   - [5.2 Crear la aplicación Python](#52-crear-la-aplicación-python)
   - [5.3 VirtualHost de departamentos.centro.intranet](#53-virtualhost-de-departamentoscentrointranet)
- [6. Autenticación para la aplicación Python](#6-autenticación-para-la-aplicación-python)
   - [6.1 Crear usuarios](#61-crear-usuarios)
   - [6.2 Proteger el VirtualHost](#62-proteger-el-virtualhost)
- [7. Instalación y configuración de AWStats](#7-instalación-y-configuración-de-awstats)
   - [7.1 Instalar y activar CGI](#71-instalar-y-activar-cgi)
   - [7.2 Crear la configuración para centro.intranet](#72-crear-la-configuración-para-centrointranet)
   - [7.3 Generar las estadísticas por primera vez](#73-generar-las-estadísticas-por-primera-vez)
   - [7.4 Publicar AWStats en Apache (protegido con contraseña)](#74-publicar-awstats-en-apache-protegido-con-contraseña)
- [8. Segundo servidor: Nginx en el puerto 8080 + PHP + phpMyAdmin](#8-segundo-servidor-nginx-en-el-puerto-8080--php--phpmyadmin)
   - [8.1 Instalar Nginx y PHP-FPM](#81-instalar-nginx-y-php-fpm)
   - [8.2 Contenido de prueba](#82-contenido-de-prueba)
   - [8.3 Sitio de Nginx en el puerto 8080](#83-sitio-de-nginx-en-el-puerto-8080)
   - [8.4 Instalar phpMyAdmin](#84-instalar-phpmyadmin)
      - [Problema: error de contraseña al configurar la base de datos (ERROR 1819)](#problema-error-de-contraseña-al-configurar-la-base-de-datos-error-1819)
   - [8.5 Usuario administrador para phpMyAdmin](#85-usuario-administrador-para-phpmyadmin)
- [9. Solución de problemas](#9-solución-de-problemas)

---

## 0. Esquema final

| Dominio | Servidor | Puerto | Contenido | Raíz |
|---|---|---|---|---|
| `centro.intranet` | Apache | 80 | WordPress (+ AWStats en `/awstats/`) | `/var/www/centro` |
| `departamentos.centro.intranet` | Apache | 80 | Aplicación Python (mod_wsgi) con autenticación | `/var/www/departamentos` |
| `servidor2.centro.intranet` | Nginx | 8080 | PHP + phpMyAdmin en `/phpmyadmin` | `/var/www/servidor2` |

Base de datos: **MySQL Server**.

[⬆ Volver al índice](#índice)

---

## 1. Preparación del sistema y archivo hosts

### 1.1 Actualizar el sistema

```bash
sudo apt update && sudo apt upgrade -y
```

### 1.2 Resolver los dominios con el archivo `hosts`

Como no hay DNS, los nombres se resuelven con el archivo `hosts`.

Todas las pruebas se harán desde el propio servidor, así que basta con editar su `/etc/hosts` para que los tres dominios apunten a `127.0.0.1`:

```bash
sudo nano /etc/hosts
```

Añade al final:

```
127.0.0.1   centro.intranet
127.0.0.1   departamentos.centro.intranet
127.0.0.1   servidor2.centro.intranet
```

![prac1](IMG/prac1.png)

Comprobación:

```bash
ping -c 2 centro.intranet
```

![prac2](IMG/prac2.png)

[⬆ Volver al índice](#índice)

---

## 2. Instalación de Apache

```bash
sudo apt install -y apache2
sudo systemctl enable --now apache2
systemctl status apache2
```

![prac3](IMG/prac3.png)

Comprueba que responde abriendo `http://localhost` en el navegador del servidor (debe salir la página por defecto de Apache) o, si no tiene entorno gráfico, con:

```bash
curl -I http://localhost
```

![prac4](IMG/prac4.png)

> Todas las URL de esta guía se abren en el navegador del propio servidor. Si el servidor no tiene entorno gráfico, puedes comprobarlas con `curl` (por ejemplo `curl http://centro.intranet`). El asistente de instalación de WordPress (apartado 4.6) sí necesita navegador; si no lo tienes, instala uno, por ejemplo `sudo apt install -y firefox`.

Deshabilitamos el sitio por defecto, ya que usaremos nuestros propios VirtualHost:

```bash
sudo a2dissite 000-default.conf
```

![prac5](IMG/prac5.png)

[⬆ Volver al índice](#índice)

---

## 3. Módulos para PHP y MySQL

### 3.1 Instalar MySQL Server

```bash
sudo apt install -y mysql-server
sudo systemctl enable --now mysql
systemctl status mysql
mysql --version
```

![prac6](IMG/prac6.png)

Securizamos la instalación:

```bash
sudo mysql_secure_installation
```

Respuestas recomendadas:

| Pregunta | Respuesta |
|---|---|
| ¿Activar el componente VALIDATE PASSWORD? | `y` y nivel `1` (MEDIUM) |
| Cambiar la contraseña de root | Se omite: en Ubuntu `root` usa `auth_socket` y entra con `sudo mysql` |
| ¿Eliminar usuarios anónimos? | `y` |
| ¿Impedir el login remoto de root? | `y` |
| ¿Eliminar la base de datos `test`? | `y` |
| ¿Recargar las tablas de privilegios? | `y` |

> Con el nivel MEDIUM, todas las contraseñas que crees deben tener **8 caracteres o más, mayúsculas, minúsculas, números y algún símbolo**. Las contraseñas de ejemplo de esta guía ya lo cumplen.

![prac7](IMG/prac7.png)

![prac8](IMG/prac8.png)

Comprueba que puedes entrar:

```bash
sudo mysql -e "SELECT VERSION();"
```

![prac9](IMG/prac9.png)

### 3.2 Instalar PHP, el módulo de Apache y la extensión de MySQL

```bash
sudo apt install -y php libapache2-mod-php php-mysql php-curl php-gd php-mbstring php-xml php-zip php-intl php-soap php-imagick
```

![prac10](IMG/prac10.png)

- `libapache2-mod-php` → módulo de Apache que ejecuta PHP.
- `php-mysql` → extensiones `mysqli` y `pdo_mysql` para acceder a MySQL.
- El resto son extensiones que necesita WordPress.

### 3.3 Activar los módulos

```bash
# Módulo PHP de Apache (requiere mpm_prefork)
sudo a2dismod mpm_event
sudo a2enmod mpm_prefork
sudo a2enmod php8.5

# Extensiones PHP para MySQL
sudo phpenmod mysqli pdo_mysql

# Módulo rewrite (enlaces permanentes de WordPress)
sudo a2enmod rewrite

sudo systemctl restart apache2
```

![prac11](IMG/prac11.png)

Comprobaciones:

```bash
apache2ctl -M | grep -E 'php|rewrite'
php -m | grep -i mysql
```

Deberías ver `php_module`, `rewrite_module`, `mysqli`, `mysqlnd` y `pdo_mysql`.

![prac12](IMG/prac12.png)

[⬆ Volver al índice](#índice)

---

## 4. Instalación y configuración de WordPress (centro.intranet)

### 4.1 Crear la base de datos y el usuario

```bash
sudo mysql
```

```sql
CREATE DATABASE wordpress CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'wpuser'@'localhost' IDENTIFIED BY 'Miyabi-nangong1!';
GRANT ALL PRIVILEGES ON wordpress.* TO 'wpuser'@'localhost';
FLUSH PRIVILEGES;
EXIT;
```

![prac13](IMG/prac13.png)

### 4.2 Descargar WordPress

```bash
cd /tmp
wget https://es.wordpress.org/latest-es_ES.tar.gz
tar -xzf latest-es_ES.tar.gz
sudo mkdir -p /var/www/centro
sudo cp -a /tmp/wordpress/. /var/www/centro/
```

![prac14](IMG/prac14.png)

### 4.3 Configurar `wp-config.php`

```bash
cd /var/www/centro
sudo cp wp-config-sample.php wp-config.php
sudo nano wp-config.php
```

![prac15](IMG/prac15.png)

Modifica estas líneas:

```php
define( 'DB_NAME', 'wordpress' );
define( 'DB_USER', 'wpuser' );
define( 'DB_PASSWORD', 'Miyabi-nangong1!' );
define( 'DB_HOST', 'localhost' );
```

![prac16](IMG/prac16.png)

Sustituye el bloque de claves (`AUTH_KEY`, `SECURE_AUTH_KEY`…) por unas generadas:

```bash
curl -s https://api.wordpress.org/secret-key/1.1/salt/
```

![prac17](IMG/prac17.png)

![prac18](IMG/prac18.png)

Para que WordPress pueda instalar plugins/temas sin pedir FTP, añade antes de `/* That's all, stop editing! */`:

```php
define( 'FS_METHOD', 'direct' );
```

![prac19](IMG/prac19.png)

### 4.4 Permisos

```bash
sudo chown -R www-data:www-data /var/www/centro
sudo find /var/www/centro -type d -exec chmod 755 {} \;
sudo find /var/www/centro -type f -exec chmod 644 {} \;
sudo chmod 640 /var/www/centro/wp-config.php
```

![prac20](IMG/prac20.png)

### 4.5 VirtualHost de `centro.intranet`

```bash
sudo nano /etc/apache2/sites-available/centro.intranet.conf
```

```apache
<VirtualHost *:80>
    ServerName centro.intranet
    ServerAdmin webmaster@centro.intranet
    DocumentRoot /var/www/centro

    <Directory /var/www/centro>
        Options FollowSymLinks
        AllowOverride All
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/centro_error.log
    CustomLog ${APACHE_LOG_DIR}/centro_access.log combined
</VirtualHost>
```

![prac21](IMG/prac21.png)

```bash
sudo a2ensite centro.intranet.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

![prac22](IMG/prac22.png)

### 4.6 Asistente de instalación

Abre `http://centro.intranet` en el navegador y completa el asistente: título del sitio (p. ej. *Intranet del Instituto*), usuario administrador, contraseña y correo(El correo no es necesario).

![prac23](IMG/prac23.png)

Después, en **Ajustes → Enlaces permanentes**, elige *Nombre de la entrada* y guarda (WordPress creará el `.htaccess`).

![prac24](IMG/prac24.png)

[⬆ Volver al índice](#índice)

---

## 5. Módulo WSGI y aplicación Python (departamentos.centro.intranet)

### 5.1 Instalar y activar mod_wsgi

```bash
sudo apt install -y python3 libapache2-mod-wsgi-py3
sudo a2enmod wsgi
sudo systemctl restart apache2
apache2ctl -M | grep wsgi
```

Debe aparecer `wsgi_module (shared)`.

![prac25](IMG/prac25.png)

### 5.2 Crear la aplicación Python

```bash
sudo mkdir -p /var/www/departamentos
sudo nano /var/www/departamentos/app.wsgi
```

```python
# /var/www/departamentos/app.wsgi
import sys
import datetime
import html

DEPARTAMENTOS = [
    ("Informática", "Aula 2.04", "informatica@centro.intranet"),
    ("Matemáticas", "Aula 1.10", "matematicas@centro.intranet"),
    ("Lengua", "Aula 1.02", "lengua@centro.intranet"),
    ("Inglés", "Aula 0.08", "ingles@centro.intranet"),
]


def application(environ, start_response):
    usuario = environ.get("REMOTE_USER", "anónimo")
    ruta = environ.get("PATH_INFO", "/")

    filas = "".join(
        f"<tr><td>{html.escape(n)}</td><td>{html.escape(a)}</td><td>{html.escape(c)}</td></tr>"
        for n, a, c in DEPARTAMENTOS
    )

    cuerpo = f"""<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>Departamentos - Intranet</title>
  <style>
    body {{ font-family: sans-serif; margin: 2em; }}
    table {{ border-collapse: collapse; }}
    td, th {{ border: 1px solid #999; padding: .4em .8em; }}
    th {{ background: #ddd; }}
  </style>
</head>
<body>
  <h1>Departamentos del centro</h1>
  <p>Aplicación Python funcionando con <strong>mod_wsgi</strong>.</p>
  <p>Usuario autenticado: <strong>{html.escape(usuario)}</strong></p>
  <table>
    <tr><th>Departamento</th><th>Ubicación</th><th>Correo</th></tr>
    {filas}
  </table>
  <hr>
  <ul>
    <li>Versión de Python: {html.escape(sys.version.split()[0])}</li>
    <li>Ruta solicitada: {html.escape(ruta)}</li>
    <li>Fecha y hora del servidor: {datetime.datetime.now():%d/%m/%Y %H:%M:%S}</li>
  </ul>
</body>
</html>"""

    datos = cuerpo.encode("utf-8")
    start_response("200 OK", [
        ("Content-Type", "text/html; charset=utf-8"),
        ("Content-Length", str(len(datos))),
    ])
    return [datos]
```

![prac26](IMG/prac26.png)

```bash
sudo chown -R www-data:www-data /var/www/departamentos
```

![prac27](IMG/prac27.png)

### 5.3 VirtualHost de `departamentos.centro.intranet`

```bash
sudo nano /etc/apache2/sites-available/departamentos.centro.intranet.conf
```

```apache
<VirtualHost *:80>
    ServerName departamentos.centro.intranet
    ServerAdmin webmaster@centro.intranet
    DocumentRoot /var/www/departamentos

    WSGIDaemonProcess departamentos user=www-data group=www-data processes=1 threads=5
    WSGIProcessGroup departamentos
    WSGIScriptAlias / /var/www/departamentos/app.wsgi

    <Directory /var/www/departamentos>
        Require all granted
    </Directory>

    ErrorLog ${APACHE_LOG_DIR}/departamentos_error.log
    CustomLog ${APACHE_LOG_DIR}/departamentos_access.log combined
</VirtualHost>
```

![prac28](IMG/prac28.png)

```bash
sudo a2ensite departamentos.centro.intranet.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

![prac29](IMG/prac29.png)

Comprueba en `http://departamentos.centro.intranet` (de momento sin contraseña; el usuario aparecerá como *anónimo*).

![prac30](IMG/prac30.png)


[⬆ Volver al índice](#índice)

---

## 6. Autenticación para la aplicación Python

Usaremos autenticación **Basic** con un fichero de contraseñas (`htpasswd`).

### 6.1 Crear usuarios

```bash
sudo apt install -y apache2-utils
# -c crea el fichero (solo la primera vez)
sudo htpasswd -c /etc/apache2/.htpasswd_departamentos profesor1
# Para añadir más usuarios, SIN -c
sudo htpasswd /etc/apache2/.htpasswd_departamentos profesor2

sudo chown root:www-data /etc/apache2/.htpasswd_departamentos
sudo chmod 640 /etc/apache2/.htpasswd_departamentos
```

![prac31](IMG/prac31.png)

### 6.2 Proteger el VirtualHost

Edita `/etc/apache2/sites-available/departamentos.centro.intranet.conf` y cambia el bloque `<Directory>` por:

```apache
    <Directory /var/www/departamentos>
        AuthType Basic
        AuthName "Acceso restringido - Departamentos"
        AuthUserFile /etc/apache2/.htpasswd_departamentos
        Require valid-user
    </Directory>
```

![prac32](IMG/prac32.png)

```bash
sudo a2enmod auth_basic authn_file authz_user
sudo apache2ctl configtest
sudo systemctl reload apache2
```

![prac33](IMG/prac33.png)

Al entrar en `http://departamentos.centro.intranet` el navegador pedirá usuario y contraseña, y la página mostrará el usuario autenticado (variable `REMOTE_USER`).

![prac34](IMG/prac34.png)

Comprobación por consola:

```bash
curl -I http://departamentos.centro.intranet                       # 401 Unauthorized
curl -u profesor1:SU_CLAVE http://departamentos.centro.intranet    # 200 OK + HTML
```

> **Nota:** la autenticación Basic envía la contraseña codificada en Base64, no cifrada. En producción debería combinarse con HTTPS (`a2enmod ssl` + certificado).

[⬆ Volver al índice](#índice)

---

## 7. Instalación y configuración de AWStats

AWStats analiza los logs de Apache y genera estadísticas de visitas.

### 7.1 Instalar y activar CGI

```bash
sudo apt install -y awstats libgeo-ip-perl
sudo a2enmod cgi
sudo systemctl restart apache2
```

![prac35](IMG/prac35.png)

### 7.2 Crear la configuración para `centro.intranet`

```bash
sudo cp /etc/awstats/awstats.conf /etc/awstats/awstats.centro.intranet.conf
sudo nano /etc/awstats/awstats.centro.intranet.conf
```

Modifica estos parámetros:

```
LogFile="/var/log/apache2/centro_access.log"
LogFormat=1
SiteDomain="centro.intranet"
HostAliases="centro.intranet www.centro.intranet localhost 127.0.0.1"
DNSLookup=0
DirData="/var/lib/awstats"
AllowToUpdateStatsFromBrowser=0
```

![prac36](IMG/prac36.png)

![prac37](IMG/prac37.png)

![prac38](IMG/prac38.png)

![prac39](IMG/prac39.png)

![prac40](IMG/prac40.png)

> (Opcional) Para tener también estadísticas de la aplicación Python, repite el proceso creando `awstats.departamentos.centro.intranet.conf` con `LogFile="/var/log/apache2/departamentos_access.log"` y `SiteDomain="departamentos.centro.intranet"`.

### 7.3 Generar las estadísticas por primera vez

Navega un poco por `http://centro.intranet` para generar entradas en el log y después:

![prac41](IMG/prac41.png)

```bash
sudo /usr/lib/cgi-bin/awstats.pl -config=centro.intranet -update
```

![prac42](IMG/prac42.png)

### 7.4 Publicar AWStats en Apache (protegido con contraseña)

```bash
sudo htpasswd -c /etc/apache2/.htpasswd_awstats admin
sudo chown root:www-data /etc/apache2/.htpasswd_awstats
sudo chmod 640 /etc/apache2/.htpasswd_awstats
```
![prac43](IMG/prac43.png)

```bash
sudo nano /etc/apache2/conf-available/awstats.conf
```

```apache
Alias /awstatsclasses "/usr/share/awstats/lib/"
Alias /awstats-icon   "/usr/share/awstats/icon/"
Alias /awstatscss     "/usr/share/doc/awstats/examples/css"
ScriptAlias /awstats/ /usr/lib/cgi-bin/

<Directory "/usr/share/awstats">
    Require all granted
</Directory>

<Directory "/usr/share/doc/awstats/examples/css">
    Require all granted
</Directory>

<Location /awstats/>
    Options +ExecCGI
    AuthType Basic
    AuthName "Estadisticas AWStats"
    AuthUserFile /etc/apache2/.htpasswd_awstats
    Require valid-user
</Location>
```

![prac44](IMG/prac44.png)

```bash
sudo a2enconf awstats
sudo apache2ctl configtest
sudo systemctl reload apache2
```

![prac45](IMG/prac45.png)

Accede a:

```
http://centro.intranet/awstats/awstats.pl?config=centro.intranet
```
Antes de esta imagen me pedía usuario y contraseña, el usuario es admin que lo creamos antes

![prac46](IMG/prac46.png)

[⬆ Volver al índice](#índice)

---

## 8. Segundo servidor: Nginx en el puerto 8080 + PHP + phpMyAdmin

Apache ya ocupa el puerto 80, así que Nginx escuchará en el **8080**. Nginx no ejecuta PHP por sí mismo: lo hace a través de **PHP-FPM**.

### 8.1 Instalar Nginx y PHP-FPM

```bash
sudo apt install -y nginx php8.5-fpm
```

![prac47](IMG/prac47.png)

> Es normal que Nginx falle al arrancar en este momento: su sitio por defecto intenta usar el puerto 80, que ya usa Apache. Lo arreglamos a continuación.

Eliminamos el sitio por defecto de Nginx:

```bash
sudo rm /etc/nginx/sites-enabled/default
```

![prac48](IMG/prac48.png)

### 8.2 Contenido de prueba

```bash
sudo mkdir -p /var/www/servidor2
echo '<h1>servidor2.centro.intranet funcionando con Nginx</h1>' | sudo tee /var/www/servidor2/index.html
echo '<?php phpinfo(); ?>' | sudo tee /var/www/servidor2/info.php
sudo chown -R www-data:www-data /var/www/servidor2
```

![prac49](IMG/prac49.png)

### 8.3 Sitio de Nginx en el puerto 8080

```bash
sudo nano /etc/nginx/sites-available/servidor2.centro.intranet
```

```nginx
server {
    listen 8080;
    listen [::]:8080;
    server_name servidor2.centro.intranet;

    root /var/www/servidor2;
    index index.php index.html;

    access_log /var/log/nginx/servidor2_access.log;
    error_log  /var/log/nginx/servidor2_error.log;

    location / {
        try_files $uri $uri/ =404;
    }

    # Ejecución de PHP mediante PHP-FPM
    location ~ \.php$ {
        include snippets/fastcgi-php.conf;
        fastcgi_pass unix:/run/php/php8.5-fpm.sock;
    }

    # Denegar acceso a ficheros ocultos (.htaccess, .git...)
    location ~ /\. {
        deny all;
    }
}
```

![prac50](IMG/prac50.png)

```bash
sudo ln -s /etc/nginx/sites-available/servidor2.centro.intranet /etc/nginx/sites-enabled/
sudo nginx -t
sudo systemctl enable --now php8.5-fpm
sudo systemctl enable nginx
sudo systemctl restart nginx
```

![prac51](IMG/prac51.png)

Comprueba:

- `http://servidor2.centro.intranet:8080` → página HTML
- `http://servidor2.centro.intranet:8080/info.php` → `phpinfo()` con *Server API: FPM/FastCGI*

![prac52](IMG/prac52.png)

![prac53](IMG/prac53.png)

> Una vez comprobado, borra `info.php` (muestra información sensible): `sudo rm /var/www/servidor2/info.php`

### 8.4 Instalar phpMyAdmin

```bash
sudo apt install -y phpmyadmin php8.5-mbstring php8.5-zip php8.5-gd php8.5-curl
```

Durante la instalación:

1. **Servidor web a configurar automáticamente**: *no marques ninguno* (pulsa `Tab` y `Enter` sin seleccionar con la barra espaciadora). Lo configuraremos a mano en Nginx.
2. **¿Configurar la base de datos con dbconfig-common?** → *Sí*, e introduce una contraseña para el usuario interno `phpmyadmin`.

![prac54](IMG/prac54.png)

![prac55](IMG/prac55.png)

![prac56](IMG/prac56.png)

#### Problema: error de contraseña al configurar la base de datos (ERROR 1819)

Al configurar la base de datos de phpMyAdmin aparece este error y el instalador entra en bucle, aunque la contraseña sea fuerte:

```
mysql said: ERROR 1819 (HY000) at line 1: Your password does not satisfy the current policy requirements
```

**Causa:** la política de contraseñas de MySQL (componente `validate_password`, que activamos en `mysql_secure_installation`) rechaza la contraseña que usa el instalador. Al elegir *reintentar*, el instalador puede seguir usando la contraseña del intento anterior, por eso falla una y otra vez.

**Solución:** desactivar la política un momento, desinstalar y volver a instalar phpMyAdmin, y activar la política de nuevo.

1. Si el instalador sigue abierto, en la pantalla de error elige **ignorar** para que termine.

2. Desactivar la política de contraseñas:

```bash
sudo mysql -e "UNINSTALL COMPONENT 'file://component_validate_password';"
```

3. Desinstalar phpMyAdmin por completo (si pregunta si quieres eliminar la base de datos, responde **Sí**):

```bash
sudo apt purge -y phpmyadmin
```

> Si da error porque la instalación quedó a medias, ejecuta antes `sudo dpkg --configure -a` y después repite el `purge`.

4. Borrar lo que haya quedado en MySQL:

```bash
sudo mysql -e "DROP DATABASE IF EXISTS phpmyadmin; DROP USER IF EXISTS 'phpmyadmin'@'localhost';"
```

5. Volver a instalar phpMyAdmin:

```bash
sudo apt install -y phpmyadmin
```

| Pantalla | Respuesta |
|---|---|
| Servidor web a configurar | Ninguno marcado y `<Aceptar>` |
| ¿Configurar la base de datos con dbconfig-common? | `Sí` |
| Método de conexión (si aparece) | `socket Unix` |
| Complemento de autenticación (si aparece) | `default` |
| Contraseña de aplicación MySQL para phpmyadmin | Una contraseña fuerte, por ejemplo `PhpMyAdm1n!` (dos veces) |

6. Volver a activar la política de contraseñas:

```bash
sudo mysql -e "INSTALL COMPONENT 'file://component_validate_password';"
```

7. Comprobar que se ha creado la base de datos `phpmyadmin`:

```bash
sudo mysql -e "SHOW DATABASES;"
```

![prac57](IMG/prac57.png)

Publicamos phpMyAdmin dentro de servidor2 con un enlace simbólico:

```bash
sudo ln -s /usr/share/phpmyadmin /var/www/servidor2/phpmyadmin
sudo systemctl restart php8.5-fpm nginx
```

![prac58](IMG/prac58.png)

### 8.5 Usuario administrador para phpMyAdmin

En MySQL de Ubuntu, `root` usa autenticación `auth_socket` (`sudo mysql`), por lo que no puede iniciar sesión desde phpMyAdmin. Creamos un usuario administrador:

```bash
sudo mysql
```

```sql
CREATE USER 'admin'@'localhost' IDENTIFIED BY 'Otra_Clave_Segura1!';
GRANT ALL PRIVILEGES ON *.* TO 'admin'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;
EXIT;
```

![prac59](IMG/prac59.png)

![prac60](IMG/prac60.png)

Accede a:

```
http://servidor2.centro.intranet:8080/phpmyadmin
```

![prac61](IMG/prac61.png)

e inicia sesión con `admin` (o con `wpuser` para ver solo la base de datos de WordPress).

[⬆ Volver al índice](#índice)

---

## 9. Solución de problemas

| Problema | Causa probable / solución |
|---|---|
| El navegador no encuentra el dominio | Revisa que el dominio esté en `/etc/hosts` del servidor apuntando a `127.0.0.1`. |
| Al abrir un dominio sale otro sitio | Comprueba `ServerName` en el VirtualHost y ejecuta `sudo apache2ctl -S`. |
| WordPress: "Error al establecer una conexión con la base de datos" | Revisa usuario, contraseña y nombre de la BD en `wp-config.php`. |
| WordPress descarga el `.php` en vez de ejecutarlo | El módulo PHP no está activo: `sudo a2enmod php8.5 && sudo systemctl restart apache2`. |
| Enlaces permanentes dan error 404 | Falta `a2enmod rewrite` o `AllowOverride All` en el VirtualHost. |
| App Python: *500 Internal Server Error* | Mira `sudo tail /var/log/apache2/departamentos_error.log` (errores de sintaxis en `app.wsgi`). |
| AWStats sin datos | Ejecuta el `-update` manualmente y verifica `LogFile` y `LogFormat=1`. |
| AWStats descarga `awstats.pl` | Falta `sudo a2enmod cgi`. |
| Nginx no arranca | `sudo nginx -t`. Suele ser que el sitio `default` sigue activo e intenta usar el puerto 80. |
| Nginx: *502 Bad Gateway* en PHP | PHP-FPM parado o socket incorrecto: `ls /run/php/` y `sudo systemctl status php8.5-fpm`. |
| phpMyAdmin: "Access denied for user root" | Usa el usuario `admin` creado en el apartado 8.5. |
| `mysql_secure_installation` repite sin parar el error *"SET PASSWORD has no significance for user root"* | Pulsa `Ctrl+C`, entra con `sudo mysql` y ejecuta `ALTER USER 'root'@'localhost' IDENTIFIED WITH caching_sha2_password BY 'Clave_Root1!';`. Vuelve a lanzar `sudo mysql_secure_installation` y, al terminar, devuelve root a su estado: `mysql -u root -p` → `ALTER USER 'root'@'localhost' IDENTIFIED WITH auth_socket;` |
| Error *"Your password does not satisfy the current policy requirements"* | La contraseña no cumple la política de VALIDATE PASSWORD. Usa una más fuerte (8+ caracteres, mayúsculas, minúsculas, números y símbolos). |
| Falla la configuración de la BD al instalar phpMyAdmin (ERROR 1819, bucle) | Es la política de contraseñas de MySQL. Sigue los pasos de [Problema: error de contraseña al configurar la base de datos](#problema-error-de-contraseña-al-configurar-la-base-de-datos-error-1819). |

Ficheros de log útiles:

```bash
sudo tail -f /var/log/apache2/centro_error.log
sudo tail -f /var/log/apache2/departamentos_error.log
sudo tail -f /var/log/nginx/servidor2_error.log
```

[⬆ Volver al índice](#índice)
sudo tail -f /var/log/apache2/departamentos_error.log
sudo tail -f /var/log/nginx/servidor2_error.log
```

[⬆ Volver al índice](#índice)
sudo tail -f /var/log/apache2/departamentos_error.log
sudo tail -f /var/log/nginx/servidor2_error.log
```
