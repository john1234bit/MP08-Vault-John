---
tags:
  - MP08
  - RA1
  - A4
  - WordPress
  - wp-config
  - XAMPP
created:
  - 10\19\2026
status: completat
---

# A4 -- Instal·lació de WordPress sobre XAMPP

> [!INFO] Enunciat
> Construeix el teu propi prompt (R-C-T-F) per demanar a la IA una
> guia pràctica d'instal·lació de WordPress sobre XAMPP. Segueix el
> procés oficial d'aquesta activitat mentre compares cada pas amb el
> que et diu la IA. Documenta wp-config.php (anonimitzat), l'estructura
> de directoris que et doni la IA, i la comparativa amb el que trobis
> realment al teu ordinador.
>
> **Criteris d'avaluació:**
> - Excel·lent (9-10): WordPress accessible i wp-admin operatiu +
>   comparativa detallada IA vs. realitat, amb errors detectats si
>   n'hi ha.
> - Suficient (5-8): WordPress instal·lat però comparativa superficial
>   o wp-config.php amb constants sense explicar.
> - Insuficient (0-4): WordPress no accessible, o la guia de la IA es
>   presenta com si fos el procés seguit sense verificar-la.

> [!QUOTE] El prompt que he construït
> Actua com a expert en WordPress i XAMPP. Tinc XAMPP instal·lat i funcionant, amb Apache i MySQL actius, i una base de dades anomenada wordpress_db amb acarament utf8mb4_unicode_ci. Explica'm com instal·lar WordPress pas a pas, configurar el fitxer wp-config.php i solucionar errors comuns. Presenta la resposta amb passos numerats, ordres i exemples de codi, i indica com comprovar que funciona correctament.
> 
## Resposta de la IA (guia d'instal·lació)

1. Comprueba XAMPP
2. Abre XAMPP Control Panel.
3. Pulsa Start en Apache.
4. Pulsa Start en MySQL.
5. Comprueba que ambos están en verde y muestran Running.
6. Descarga WordPress
Entra en el enlace oficial:

Descargar WordPress en catalán
1. Abre la carpeta Descargas.
2. Haz clic derecho en latest-ca.zip.
3. Selecciona Extraer todo.
4. Copia la carpeta a XAMPP
Copia la carpeta wordpress extraída y pégala en:

C:\xampp\htdocs\wordpress

Comprueba que dentro están las carpetas wp-admin, wp-content y wp-includes.
4. Comprueba tu base de datos
Entra en phpMyAdmin.

En la columna izquierda, selecciona wordpress_db. En tu captura anterior ya existía, así que no necesitas crear otra ni añadir tablas manualmente.
5. Corrige el error de conexión
Abre esta carpeta:

C:\xampp\htdocs\wordpress

Busca wp-config.php.
- Si existe, ábrelo con el Bloc de notas.
- Si no existe, copia wp-config-sample.php y cambia el nombre de la copia a wp-config.php.
Busca los datos de conexión y comprueba que sean estos, si utilizas la configuración predeterminada de XAMPP:
define( 'DB_NAME', 'wordpress_db' );
define( 'DB_USER', 'root' );
define( 'DB_PASSWORD', '' );
define( 'DB_HOST', 'localhost' );
define( 'DB_CHARSET', 'utf8mb4' );
define( 'DB_COLLATE', 'utf8mb4_unicode_ci' );


La contraseña vacía solo es correcta si tu usuario root no tiene contraseña. No cambies otros valores sin necesidad. Guarda el archivo.

Estos son los parámetros que WordPress utiliza para conectarse a la base de datos. 

WordPress Developer Resources
+1



6. Inicia el instalador
Abre esta dirección:

http://localhost/wordpress/wp-admin/install.php

Si Apache utiliza el puerto 8080, prueba:

http://localhost:8080/wordpress/wp-admin/install.php

Cuando aparezca el asistente:
1. Selecciona el idioma.
2. Introduce el título de la web.
3. Crea un usuario administrador.
4. Elige una contraseña segura.
5. Introduce tu correo electrónico.
6. Pulsa Instalar WordPress.
7. Comprueba que funciona
Abre:

http://localhost/wordpress/wp-admin

Inicia sesión con las credenciales que acabas de crear.

Si vuelve a aparecer el error de conexión, no reinstales todo todavía. Comprueba primero los datos de wp-config.php y que MySQL siga funcionando. 

WordPress Developer Resources
+1




Ahora haz el paso 5 y dime una cosa: ¿en tu carpeta C:\xampp\htdocs\wordpress existe wp-config.php o solamente wp-config-sample.php? Así te digo qué hacer exactamente para solucionar el error.

## wp-config.php (versió anonimitzada)

```php
define( 'DB_NAME', 'wordpress_db' );

define( 'DB_USER', 'root' );

define( 'DB_PASSWORD', '' );        // buida per defecte a XAMPP local

define( 'DB_HOST', 'localhost' );

define( 'DB_CHARSET', 'utf8mb4' );  // ha de coincidir amb la BD

define( 'DB_COLLATE', 'utf8mb4_unicode_ci' );

define('AUTH_KEY',         'XXXXXXXXXXXXXX');

define('SECURE_AUTH_KEY',  '|XXXXXXXXXXXXXX');

define('LOGGED_IN_KEY',    'XXXXXXXXXXXXXX);

define('NONCE_KEY',        'XXXXXXXXXXXXXX

define('AUTH_SALT',        'XXXXXXXXXXXXXX`');

define('XXXXXXXXXXXXXX');

define('XXXXXXXXXXXXXX');

define('XXXXXXXXXXXXXX);

  

define( 'WP_DEBUG', true );          // activat en desenvolupament

define( 'WP_DEBUG_LOG', true );      // guarda errors a wp-content/debug.log

define( 'WP_DEBUG_DISPLAY', false ); // no mostris errors al frontend
```

## Estructura de directoris segons la IA

C:\
└── xampp\
    └── htdocs\
        └── wordpress\
            ├── wp-admin\
            ├── wp-content\
            ├── wp-includes\
            ├── index.php
            ├── wp-config.php
            ├── wp-config-sample.php
            ├── wp-load.php
            ├── wp-login.php
            └── altres fitxers PHP

## Estructura real (observada al teu ordinador)

```text
C:\
└── xampp\
    └── htdocs\
        └── wordpress\
            ├── wp-admin\
            ├── wp-content\
            ├── wp-includes\
            ├── index.php
            ├── license.txt
            ├── readme.html
            ├── wp-activate.php
            ├── wp-blog-header.php
            ├── wp-comments-post.php
            ├── wp-config-sample.php
            ├── wp-config.php
            └── altres fitxers de WordPress
```



> [!WARNING] Error trobat durant la instal·lació
> **Símptoma:** Cap error
> **Causa:** Cap error
> **Solució aplicada:** Cap error

> [!TIP] Comparativa: IA vs. realitat
> [La guia de la IA tenia algun pas equivocat, desactualitzat o
> la ia ha fet tot be i perfecte
