---
title: "Tenir MFA no vol dir que puguis acceptar qualsevol notificació: la fatiga MFA"
seoTitle: "Fatiga MFA: per què no aprovar notificacions inesperades"
author: "GuardianHubX"
date: 2027-02-03T08:00:00+00:00
draft: false
slug: "mfa-fatiga-notificacions-atac"
url: "/blog/ca/mfa-fatiga-notificacions-atac/"
layout: "blog"
translationKey: "mfa-fatiga-notificaciones-ataque"
categories:
  - ciberseguretat
tags:
  - autenticació-multifactor
  - contrasenyes
  - phishing
  - enginyeria-social
  - conscienciació-i-formació
keywords:
  - "fatiga mfa"
  - "atac mfa bombing"
  - "notificació doble factor no sol·licitada"
description: "Reps una notificació d'inici de sessió que no has demanat. Després una altra. Què és la fatiga MFA, com els atacants intenten saltar-se la doble autenticació i tres regles per al teu equip."
cover:
  image: "uploads/mfa-fatiga-notificaciones-ataque.webp"
  width: 1600
  height: 1067
  alt: "Mans que sostenen un mòbil amb una notificació a la pantalla"
  caption: "Foto: freestocks / Unsplash"
---

«Estàs intentant iniciar sessió?»

Apareix una notificació al mòbil. Prems *Aprovar* sense pensar-hi i continues treballant. Dos minuts després n'apareix una altra. *Aprovar*. I una altra.

Aquí hi ha alguna cosa que no funciona.

## La doble autenticació és de les millors mesures que hi ha

Que quedi clar des del principi: activar l'autenticació multifactor (MFA o doble factor) és una de les decisions de seguretat més rendibles que pot prendre una empresa. Redueix moltíssim el risc que una contrasenya robada es converteixi en un accés real.

Però MFA no vol dir que puguem deixar de parar atenció. Precisament perquè funciona, els atacants dediquen cada cop més esforç a enganyar el segon factor.

## Què és la fatiga MFA

Si t'arriba una petició d'aprovació que tu no has iniciat, algú està intentant entrar al teu compte i **ja coneix la teva contrasenya**. Li falta la teva confirmació.

La tècnica més senzilla consisteix a bombardejar l'usuari amb sol·licituds fins que, per cansament, per distracció o perquè s'aturin, premi *Aprovar*. És el que es coneix com a **fatiga MFA** o *MFA bombing*. De vegades es combina amb una trucada o un missatge d'algú que es fa passar pel suport informàtic: «Estem fent una actualització, t'arribaran diverses notificacions, accepta-les».

La notificació és un senyal d'alarma, no una molèstia.

## Altres maneres de saltar-se la doble autenticació

No tots els atacs consisteixen a insistir. Hi ha variants més sofisticades:

- **Pàgines de phishing en temps real.** Un web fals que imita l'inici de sessió de Microsoft 365 o Google et demana la contrasenya i el codi, i els reenvia a l'instant al servei real. L'atacant entra amb tu. És una evolució del [phishing](/ca/phishing-que-es-i-com-evitar/) clàssic.
- **Petició del codi.** Algú truca o escriu fent-se passar pel banc, un proveïdor o el mateix departament d'informàtica i demana «el codi que t'acaba d'arribar per SMS». Cap servei legítim no te'l demanarà mai.
- **Robatori de la sessió.** Si un programari maliciós roba les galetes de sessió del navegador, l'atacant pot fer servir una sessió ja iniciada sense tornar a passar per la doble autenticació.

Totes són formes d'[enginyeria social](/ca/tipus-atacs-cibernetics/): el sistema funciona, però es busca que sigui la persona qui obri la porta.

## Tres regles per a tot l'equip

**1. No aprovis mai una autenticació que no has iniciat tu.** Encara que arribi a una hora raonable, encara que sigui només una, encara que sembli un error.

**2. Si reps sol·licituds inesperades, avisa.** No n'hi ha prou de rebutjar-les: cal comunicar-ho a qui porti la informàtica, perquè vol dir que probablement la teva contrasenya està compromesa.

**3. Fes servir el mètode més resistent que permeti la teva organització.** No totes les dobles autenticacions protegeixen igual.

## No tots els mètodes són iguals

<div class="table-responsive">
<table class="table table-bordered table-hover align-middle">
<thead class="table-success">
<tr><th scope="col">Mètode</th><th scope="col">Protecció davant el phishing</th></tr>
</thead>
<tbody>
<tr><th scope="row">Codi per SMS</th><td>Baixa: es pot interceptar o demanar per telèfon</td></tr>
<tr><th scope="row">Notificació «Aprovar / Rebutjar»</th><td>Mitjana: vulnerable a la fatiga MFA</td></tr>
<tr><th scope="row">Notificació amb número de verificació</th><td>Bona: cal escriure el número que apareix a la pantalla d'inici</td></tr>
<tr><th scope="row">Claus de seguretat (FIDO2) i <em>passkeys</em></th><td>Molt alta: només funcionen al web legítim</td></tr>
</tbody>
</table>
</div>

Qualsevol doble factor és millor que cap. Però si la teva empresa fa servir Microsoft 365 o Google Workspace, activar el número de verificació o les *passkeys* per als comptes més sensibles (direcció, administració, finances, administradors) és un pas senzill que elimina la fatiga MFA d'arrel.

## Si algú intenta superar la doble autenticació, la primera barrera ja ha caigut

Una notificació no sol·licitada vol dir que algú té la teva contrasenya. Rebutjar-la evita l'accés, però el problema continua. Què cal fer:

1. Canviar la contrasenya d'aquest compte, des del servei oficial.
2. Tancar les sessions obertes en altres dispositius.
3. Revisar si aquesta mateixa contrasenya es fa servir en altres serveis i canviar-la també. Un [gestor de contrasenyes](/ca/nordsecurity/) evita aquest problema des del principi.
4. Revisar l'activitat recent del compte: regles noves de reenviament de correu, accessos des d'ubicacions estranyes, canvis de configuració.
5. Esbrinar d'on ha sortit la contrasenya: una filtració d'un altre servei, un correu de phishing, un equip infectat.

Per a aquest darrer punt, [GuardianRadar](/ca/guardianradar/) vigila si els correus i les contrasenyes de la teva empresa apareixen en filtracions. Saber-ho abans permet canviar la contrasenya abans que algú comenci a enviar notificacions.

## La formació tanca el cercle

La tecnologia pot reduir el risc, però en última instància és una persona qui decideix si prem *Aprovar*. Explicar a l'equip què vol dir una notificació inesperada, amb un exemple real, només requereix cinc minuts i evita molts ensurts. La nostra [formació contra el phishing](/ca/formacio-phishing-software/) inclou aquest tipus de situacions.

## Preguntes freqüents

**Què faig si he aprovat una notificació per error?** Avisar immediatament el responsable d'informàtica, canviar la contrasenya i tancar totes les sessions actives del compte. Com més aviat s'actua, menys temps té l'atacant.

**És segura la doble autenticació per SMS?** És molt millor que no tenir-ne cap, però és el mètode més feble: el codi es pot demanar per telèfon amb enganys o interceptar. Si el servei permet una aplicació d'autenticació o *passkeys*, millor.

**Què és una *passkey*?** Una manera d'iniciar sessió sense contrasenya, lligada al dispositiu i al web legítim. Com que no funciona en una pàgina falsa, és molt resistent al phishing.

## Conclusió

La doble autenticació no converteix un compte en invulnerable. És una capa extraordinàriament important dins d'una estratègia més àmplia. I una notificació inesperada no s'aprova perquè desaparegui: es rebutja, es comunica i ens fa preguntar **qui està intentant entrar?**

*Aquest article amplia un text del nostre butlletí setmanal [Tecnología Segura & IA](https://inogues.substack.com/), amb ciberseguretat i IA per a pimes, autònoms i centres educatius.*
