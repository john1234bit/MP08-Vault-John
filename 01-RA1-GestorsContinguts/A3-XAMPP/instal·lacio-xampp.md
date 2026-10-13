---
tags: [MP08, RA1, A3, XAMPP, Apache, MySQL]
created: [DATA D'AVUI]
status: completat
---

# A3 -- Instal·lació XAMPP

> [!INFO] Enunciat
> Demana a la IA una guia d'instal·lació de XAMPP i guarda-la sense
> seguir-la encara. Instal·la XAMPP seguint el procés oficial de
> l'activitat, documentant cada pas amb una captura de ShareX.
> Acaba comparant la resposta de la IA amb el que realment has fet.
>
> **Criteris d'avaluació:**
> - Excel·lent (9-10): procés real documentat amb captures a cada pas
>   clau + comparativa que identifica correctament si la IA s'ha
>   equivocat o ha inventat algun pas.
> - Suficient (5-8): captures presents però comparativa superficial
>   o inexistent.
> - Insuficient (0-4): sense captures, o la resposta de la IA es
>   presenta com si fos el procés real.

## Resposta de la IA (guia d'instal·lació)

1. Inicia els serveis de XAMPP
Obre el XAMPP Control Panel a Windows i assegura't de fer clic a Start tant al mòdul Apache com al mòdul MySQL (o MariaDB). Tots dos han de mostrar el fons verd.

2. Obre phpMyAdmin al teu navegador
Obre el teu navegador web preferit (Chrome, Firefox, Edge...) i escriu la següent URL a la barra d'adreces:

http://localhost/phpmyadmin/

3. Accedir a la pestanya de Base de dades
Un cop dins de phpMyAdmin, veuràs el panell de control principal. Fes clic a la pestanya superior anomenada Bases de dades (Databases).

4. Crear la base de dades amb la codificació correcta
Veuràs un formulari anomenat Crear una base de dades. Omple'l de la manera següent:

A la casella Nom de la base de dades, escriu: wordpress

Al menú desplegable de la dreta (on posa Col·lació o Collation), busca i selecciona: utf8mb4_unicode_ci.

Fes clic al botó Crear (Create).

## Procés real (captures ShareX)

### 1. Descàrrega
![[Pasted image 20261013050254.png]]

### 2. Selecció de components
![[Pasted image 20261013050540.png]]

### 3. Control Panel amb Apache i MySQL actius
![[Pasted image 20261013050625.png]]

### 4. localhost funcionant
![[xampp-04-localhost.png]]

### 5. phpMyAdmin i base de dades creada
![[Pasted image 20261013050741.png]]

## Versió instal·lada
- **XAMPP**: 8.2.12
- **PHP**: 8.2.12
- **SO**: ![[Pasted image 20261013050901.png]]

> [!WARNING] Error trobat
> **Símptoma:** [descriu l'error, o escriu "cap error"]
> **Causa:** [per què passa, si n'hi ha]
> **Solució aplicada:** [què has fet exactament]

> [!TIP] Comparativa: IA vs. procés real
> [Ha explicat la IA algun pas de manera diferent al que realment has
> fet? S'ha inventat o saltat algun pas? Ha estat útil o l'has hagut
> de corregir? **La ia ha estat precisa.Tant les comandes SQL com la navegacio per la interficie de phpMyAdmin en la versio actual de XAMPP es corresponen amb la meva explicacio**
