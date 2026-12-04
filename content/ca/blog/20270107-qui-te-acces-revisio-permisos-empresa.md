---
title: "Qui té accés a què a la teva empresa? Com revisar permisos i comptes oblidats"
seoTitle: "Revisió d'accessos i permisos a l'empresa: guia per a pimes"
author: "GuardianHubX"
date: 2027-01-07T08:00:00+00:00
draft: false
slug: "qui-te-acces-revisio-permisos-empresa"
url: "/blog/ca/qui-te-acces-revisio-permisos-empresa/"
layout: "blog"
translationKey: "quien-tiene-acceso-revision-permisos-empresa"
categories:
  - ciberseguretat
tags:
  - gestió-d-identitats
  - contrasenyes
  - autenticació-multifactor
  - bones-pràctiques
  - pimes
keywords:
  - "revisió d'accessos empresa"
  - "principi de mínim privilegi"
  - "gestió de permisos usuaris"
description: "Permisos que s'acumulen, comptes d'antics treballadors i enllaços compartits que ningú no tanca: com revisar qui té accés a què a la teva empresa en cinc passos."
cover:
  image: "uploads/quien-tiene-acceso-revision-permisos-empresa.webp"
  width: 1600
  height: 1067
  alt: "Cadenat sobre un teclat d'ordinador, símbol del control d'accessos"
  caption: "Foto: Sasun Bughdaryan / Unsplash"
---

Comença l'any i és un bon moment per fer-se una pregunta incòmoda: **saps exactament qui té accés a què a la teva empresa?**

No parlem només de qui té un compte de correu corporatiu. Parlem de qui pot consultar dades de clients, modificar documents, descarregar informació confidencial, entrar en aplicacions externes o administrar els sistemes.

Durant l'any l'empresa canvia: entren persones, d'altres se'n van, apareixen proveïdors nous, es contracten eines i canvien les responsabilitats. Però els permisos associats a aquests canvis no sempre es revisen. I així, gairebé sense adonar-nos-en, acabem amb una estructura d'accessos que ningú no controla del tot.

## Els permisos que s'acumulen

Imagina una treballadora que comença a administració. Rep accés a les eines de facturació i a la documentació comptable. Dos anys després passa al departament comercial i obté accés al CRM i a altres aplicacions. Ningú no li retira els permisos anteriors.

Amb el temps acumula accessos que ja no necessita. És el que es coneix com a **acumulació de privilegis**. No vol dir que els hagi de fer servir malament. El problema apareix quan el seu compte queda compromès, per exemple amb una contrasenya robada mitjançant [phishing](/ca/phishing-que-es-i-com-evitar/): l'atacant hereta tot el que aquell compte pot fer. Com més permisos, més dany possible.

## El principi de mínim privilegi

Una de les mesures més eficaces en la gestió d'identitats és també una de les més senzilles: donar a cada persona **només els permisos que necessita per a la feina que fa ara**.

- Si algú només necessita consultar informació, potser no l'hauria de poder modificar.
- Si fa servir una aplicació, probablement no la necessita administrar.
- Si una tasca exigeix privilegis elevats, convé fer-la amb un compte específic i fer-lo servir només per a això.

L'objectiu no és posar entrebancs a la feina, sinó evitar que un error, un compte compromès o un clic accidental afecti tota l'organització. És un dels pilars dels [objectius de la ciberseguretat](/ca/objectius-ciberseguretat/): la confidencialitat i la integritat comencen per saber qui pot tocar què.

## Els comptes oblidats

Moltes empreses tenen ben resolt el procés d'alta: es lliura el portàtil, es crea el correu, es donen els accessos. El procés de baixa rep molta menys atenció, i aquí apareixen els problemes:

- Es desactiva el correu, però continuen actius comptes en aplicacions externes (CRM, emmagatzematge, xarxes socials de l'empresa, eines de disseny).
- Un proveïdor conserva un accés que només necessitava durant un projecte.
- Hi ha comptes compartits la contrasenya dels quals coneixen persones que ja no treballen aquí.

A més d'augmentar l'exposició, aquestes situacions dificulten saber qui ha fet què. Gestionar bé les baixes és tan important com controlar les altes.

## El risc també és fora de l'oficina

Cada cop treballem més amb aplicacions al núvol: gestió comercial, emmagatzematge, facturació, recursos humans, col·laboració. Gairebé totes permeten compartir informació amb usuaris externs, cosa que facilita molt la feina però obliga a revisar qui hi té accés i durant quant de temps.

Dos exemples habituals: un enllaç creat per compartir documentació amb un proveïdor que continua funcionant mesos després d'acabar el projecte, o una aplicació de tercers connectada al compte corporatiu que conserva permisos per llegir el correu o els fitxers. La revisió d'accessos ha d'incloure tant els sistemes interns com els serveis externs.

## Cinc passos per revisar els accessos

### 1. Fer inventari d'usuaris i aplicacions

Abans de revisar permisos cal saber quins sistemes fa servir l'empresa i qui hi entra. L'inventari hauria d'incloure les aplicacions crítiques, els comptes d'administrador, els proveïdors amb accés i els serveis al núvol. Per començar, n'hi ha prou amb un full de càlcul.

### 2. Revisar els permisos segons la funció actual

Comprovar que cada persona té els accessos que corresponen al lloc de treball d'avui, no al de fa tres anys. El que sobra es retira seguint un procediment controlat, per no deixar ningú sense poder treballar.

### 3. Protegir especialment els comptes d'administrador

Els comptes amb privilegis elevats necessiten mesures addicionals: que n'hi hagi pocs, que tinguin [autenticació multifactor](/ca/diccionari-ciberseguretat/) i que no es facin servir per al dia a dia (llegir el correu, navegar).

### 4. Sistematitzar altes, canvis i baixes

Una llista de comprovació per a cada canvi de lloc de treball i cada sortida evita oblits. Si l'empresa fa servir un directori centralitzat (com Microsoft 365 o Google Workspace), millor gestionar els accessos des d'allà que aplicació per aplicació.

### 5. Revisar periòdicament

No n'hi ha prou de fer-ho un cop. Una revisió trimestral o semestral, amb un responsable assignat, manté l'ordre sense convertir-se en una càrrega.

## I les contrasenyes?

Un compte amb els permisos justos continua sent vulnerable si fa servir una contrasenya feble, repetida o filtrada. Per això la revisió d'accessos ha d'anar acompanyada de:

- Un [gestor de contrasenyes](/ca/nordsecurity/) perquè cada servei tingui una contrasenya única.
- Doble autenticació a tots els comptes que ho permetin.
- Evitar els comptes compartits: quan diverses persones fan servir les mateixes credencials, és impossible saber qui ha fet què.
- Vigilar si les credencials de l'empresa apareixen en filtracions. És el que fa [GuardianRadar](/ca/guardianradar/): avisa quan un correu corporatiu apareix exposat, per canviar la contrasenya abans que algú la faci servir.

## Preguntes freqüents

**Què és el principi de mínim privilegi?** Donar a cada usuari només els permisos imprescindibles per a la seva feina, de manera que si el seu compte queda compromès el dany quedi limitat.

**Cada quant cal revisar els accessos?** Com a mínim un cop l'any, i a més en cada canvi de lloc de treball o sortida d'un treballador. Els comptes d'administrador i els proveïdors amb accés mereixen una revisió més freqüent.

**Què faig amb els comptes compartits?** Substituir-los per comptes individuals sempre que es pugui. Si no és possible, desar la contrasenya en un gestor amb accés controlat i canviar-la cada cop que algú deixa l'empresa.

## Conclusió

La ciberseguretat no consisteix només a impedir que entrin des de fora. També cal controlar els accessos que ja existeixen. Revisar usuaris, permisos i comptes antics redueix riscos importants sense grans inversions, i deixa l'empresa en una posició millor per respondre si alguna cosa va malament. Si vols ajuda per fer aquesta revisió, [contacta amb nosaltres](/ca/#contact).

*Aquest article amplia un text del nostre butlletí setmanal [Tecnología Segura & IA](https://inogues.substack.com/), amb ciberseguretat i IA per a pimes, autònoms i centres educatius.*
