---
tags: [MP08, RA2, A10, Moodle, XAMPP, php.ini]
created: [DATA D'AVUI]
status: completat
---

# A10 -- Instal·lació de Moodle sobre XAMPP

> [!INFO] Enunciat
> Construeix un prompt per preparar php.ini per a Moodle. Prepara la
> BD i el directori moodledata (fora de htdocs), configura php.ini,
> i completa la instal·lació. Documenta config.php (anonimitzat) i
> qualsevol error trobat.
>
> **Criteris d'avaluació:**
> - Excel·lent (9-10): Moodle accessible sense avisos crítics + totes
>   les extensions PHP actives + BD i moodledata correctes + nota
>   completa amb config.php i errors documentats.
> - Suficient (5-8): falta alguna extensió, o moodledata mal ubicat,
>   o errors sense documentar.
> - Insuficient (0-4): Moodle no instal·lat, o php.ini no modificat,
>   o BD/directori no creats.

> [!QUOTE] El prompt que he construït
>Actua com un administrador de servidors PHP expert en Moodle i XAMPP sobre Windows. Estic instal·lant Moodle sobre XAMPP a Windows 11 (màquina virtual) amb PHP 8.5.12 i MariaDB 10.11.16, i l'instal·lador em marca que falten les extensions curl i sodium i que max_input_vars és massa baix. Digue'm exactament què he d'activar o canviar a php.ini i amb quins valors perquè Moodle passi la verificació de requisits. Dóna'm les línies exactes de php.ini en un bloc de codi, seguides dels passos per reiniciar Apache, sense explicacions llargues.
>

## Resposta de la IA

Configuració de PHP per instal·lar Moodle amb XAMPP a Windows 11
Per solucionar els errors que apareixen durant la instal·lació de Moodle, cal modificar el fitxer php.ini de XAMPP. Els problemes detectats són la falta de les extensions curl i sodium, i que el valor de max_input_vars és massa baix.
1. Obrir el fitxer php.ini
2. Obre el XAMPP Control Panel.
3. Busca Apache i prem el botó Config.
4. Selecciona PHP (php.ini).
5. S'obrirà el fitxer de configuració de PHP.
6. Activar les extensions necessàries
Dins del fitxer php.ini, busca les línies de les extensions curl i sodium.

Deixa-les configurades així:
; Directori de les extensions PHP
extension_dir="C:\xampp\php\ext"

; Activar extensions necessàries per Moodle
extension=curl
extension=sodium

Si les línies tenen un punt i coma (;) al principi, elimina'l perquè les extensions quedin activades.
3. Modificar el valor de max_input_vars
Busca la directiva max_input_vars dins del fitxer php.ini.

Canvia el valor actual per aquest:
max_input_vars=5000


Aquest valor permet que PHP pugui processar més variables en els formularis de Moodle i evita problemes quan es treballa amb formularis grans.
4. Comprovar que els fitxers existeixen
Abans de reiniciar Apache, comprova que les extensions estiguin disponibles a la carpeta:

C:\xampp\php\ext

Els fitxers que han d'existir són:
- php_curl.dll
- php_sodium.dll
Si no hi són, caldrà instal·lar una versió de PHP que inclogui aquestes extensions i que sigui compatible amb XAMPP.
5. Guardar els canvis i reiniciar Apache
Quan hagis acabat de modificar el fitxer:
6. Desa els canvis amb Ctrl + S.
7. Tanca el fitxer php.ini.
8. Obre el XAMPP Control Panel.
9. Prem Stop a Apache.
10. Espera que Apache s'aturi completament.
11. Prem Start per tornar-lo a iniciar.
12. Tornar a comprovar els requisits de Moodle
Finalment, torna al navegador on tens oberta la instal·lació de Moodle i actualitza la pàgina de verificació dels requisits.

Comprova que:
- curl aparegui com a instal·lat i activat.
- sodium aparegui com a instal·lat i activat.
- max_input_vars tingui un valor de 5000.
Objectiu
 Els tres requisits han d'aparèixer correctament perquè puguis continuar amb la instal·lació.

Nota: Si encara apareixen errors, comprova que estàs modificant el php.ini que utilitza Apache i no un altre fitxer de configuració de PHP. També comprova la compatibilitat de la versió de PHP amb la versió concreta de Moodle que estàs instal·lant.

## config.php (versió anonimitzada)

```php
[<?php  // Moodle configuration file

  

unset($CFG);

global $CFG;

$CFG = new stdClass();

  

$CFG->dbtype    = 'mariadb';

$CFG->dblibrary = 'native';

$CFG->dbhost    = 'localhost';

$CFG->dbname    = 'moodle_db';

$CFG->dbuser    = 'xxxx';

$CFG->dbpass    = '';

$CFG->prefix    = 'mdl_';

$CFG->dboptions = array (

  'dbpersist' => 0,

  'dbport' => '',

  'dbsocket' => '',

  'dbcollation' => 'utf8mb4_unicode_ci',

);

  

$CFG->wwwroot   = 'http://localhost/moodle';

$CFG->dataroot  = 'C:\\moodledata';

$CFG->admin     = 'admin';

  

$CFG->directorypermissions = 0777;

  

require_once(__DIR__ . '/lib/setup.php');

  

// There is no php closing tag in this file,

// it is intentional because it prevents trailing whitespace problems!]
```

![[moodle-admin-sense-avisos.png]]

> [!WARNING] Error trobat durant la instal·lació
> **Símptoma:** [Cap error]

