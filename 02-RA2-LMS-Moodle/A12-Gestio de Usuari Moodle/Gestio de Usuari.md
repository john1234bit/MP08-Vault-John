---
tags: [MP08, RA2, A12, Moodle, usuaris, rols, CSV]
created: [DATA D'AVUI]
status: completat
---

# A12 -- Gestió d'Usuaris i Rols a Moodle

> [!INFO] Enunciat
> Crea els usuaris professor (rol de curs) i gestor (rol de lloc).
> Construeix un prompt per generar un CSV amb 5 estudiants ficticis,
> importa'l, matricula'ls, crea un grup, i verifica empíricament els
> permisos amb un compte d'estudiant.
>
> **Criteris d'avaluació:**
> - Excel·lent (9-10): professor i gestor amb rols correctes + 5
>   estudiants importats i matriculats + grup amb 3 estudiants +
>   verificació de permisos documentada.
> - Suficient (5-8): 3-4 estudiants importats, o grup sense prou
>   estudiants, o verificació sense documentar.
> - Insuficient (0-4): usuaris no creats, CSV no importat, o sense
>   grup creat.

## Usuaris de lloc/curs creats
- **professor**: rol Professor al curs [nom curt del curs]
- **gestor-smx**: rol Gestor a nivell de lloc

> [!QUOTE] El prompt que he construït
> **ROL:** Actúa como un administrador experto de Moodle especializado en centros de Formación Profesional (SMX/DAW).  
**CONTEXTO:** Quiero importar en bloque 5 estudiantes ficticios a mi curso de Moodle (nombre corto `MP08`) mediante un archivo CSV para simular un entorno real de FP.  
**TAREA:** Genera el contenido completo del CSV con los 5 estudiantes ficticios (con contraseñas que cumplan la política de seguridad de Moodle) y explica brevemente cuáles son los campos obligatorios y qué valores deben llevar `course1` y `role1`.  
**FORMATO:** Devuelve únicamente el bloque CSV limpio, separado por comas, listo para guardar en codificación UTF-8, seguido de la breve explicación de los campos.


## CSV generat (sense les contrasenyes reals si les has canviat)

```csv
username,password,firstname,lastname,email,course1,role1
clara.soler,Smx@2024!,Clara,Soler Prat,clara.soler@fp-smx.local,MP08,student
arnau.serra,Smx@2024!,Arnau,Serra Pons,arnau.serra@fp-smx.local,MP08,student
nuria.marti,Smx@2024!,Nuria,Marti Bosch,nuria.marti@fp-smx.local,MP08,student
pol.garcia,Smx@2024!,Pol,Garcia Rius,pol.garcia@fp-smx.local,MP08,student
mireia.tomas,Smx@2024!,Mireia,Tomas Grau,mireia.tomas@fp-smx.local,MP08,student
```

![[Captura de pantalla 2026-12-09 123420.png]]

![[Captura de pantalla 2026-12-09 125414.png]]

## Verificació de permisos (compte estudiant)

| Rol / Usuari                      | Àmbit d'aplicació       | Gestió d'usuaris i cursos                         | Edició de continguts (`MP08`)                | Accés a `Site administration`                                      |
| :-------------------------------- | :---------------------- | :------------------------------------------------ | :------------------------------------------- | :----------------------------------------------------------------- |
| **System Manager** (`gestor-smx`) | Tot el sistema (Global) | Sí (crear, editar i matricular usuaris/cursos)    | Sí                                           | Sí (gestió de plataforma, sense configuració tècnica del servidor) |
| **Teacher** (`professor`)         | Curs `MP08`             | Només gestionar participants/grups dins de `MP08` | Sí (`Edit mode` disponible)                  | No                                                                 |
| **Student** (`clara.soler`, etc.) | Curs `MP08`             | No                                                | No (només lectura i lliurament d'activitats) | No                                                                 |
|                                   |                         |                                                   |                                              |                                                                    |

> [!TIP] Reflexió
> [!tip] Reflexió
> No hi ha hagut cap sorpresa en la verificació: cada rol té exactament els permisos previstos. El CSV generat per la IA ha funcionat tal qual a la primera, sense haver de corregir cap camp, cosa que demostra que l'estructura amb `course1` i `role1` estalvia molta feina manual.
