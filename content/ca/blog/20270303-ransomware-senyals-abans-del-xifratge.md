---
title: "El ransomware no comença amb una pantalla bloquejada: els senyals previs al xifratge"
seoTitle: "Fases d'un atac de ransomware i senyals per detectar-lo"
author: "GuardianHubX"
date: 2027-03-03T08:00:00+00:00
draft: false
slug: "ransomware-senyals-abans-del-xifratge"
url: "/blog/ca/ransomware-senyals-abans-del-xifratge/"
layout: "blog"
translationKey: "ransomware-senales-antes-del-cifrado"
categories:
  - ciberseguretat
tags:
  - ransomware
  - còpies-de-seguretat
  - autenticació-multifactor
  - resposta-a-incidents
  - pimes
keywords:
  - "fases atac ransomware"
  - "senyals ransomware"
  - "detectar ransomware abans del xifratge"
description: "Quan apareix la nota de rescat, l'atac fa dies o setmanes que dura. Les set fases d'un ransomware, els senyals que deixa cadascuna i com tallar-lo abans del xifratge."
cover:
  image: "uploads/ransomware-senales-antes-del-cifrado.webp"
  width: 1600
  height: 900
  alt: "Sala de servidors amb cables i llums dels equips"
  caption: "Foto: Taylor Vick / Unsplash"
---

Arribes a l'oficina, engegues l'ordinador i no pots obrir cap document. Les carpetes compartides tampoc no funcionen. Altres companys comencen a tenir el mateix problema. I apareix un missatge: els teus fitxers s'han xifrat i cal pagar un rescat.

Per a nosaltres, l'atac acaba de començar. Per al delinqüent, és el final d'una història que va començar molt abans, de vegades setmanes abans. **El [ransomware](/ca/ransomware-que-es-i-com-protegir-se/) no comença quan es bloquegen els ordinadors: aquest sol ser un dels últims passos.**

Entendre les fases prèvies és la millor manera de tallar-lo a temps.

## Fase 1: aconseguir una porta d'entrada

L'atacant necessita entrar. Les vies més habituals:

- **Credencials compromeses.** Una contrasenya corporativa apareix en una filtració i algú la prova contra Microsoft 365, la VPN o altres serveis.
- **[Phishing](/ca/phishing-que-es-i-com-evitar/).** Un treballador introdueix les seves credencials en una pàgina falsa o obre un adjunt maliciós.
- **Vulnerabilitats o configuracions insegures** en equips exposats a internet que no s'han actualitzat.

**Senyal:** un inici de sessió que ningú no reconeix, o una notificació de doble autenticació que ningú no ha demanat.

## Fase 2: reconèixer el terreny

No n'hi ha prou d'entrar en un compte. L'atacant necessita entendre on és: quins sistemes hi ha, quina informació és valuosa, quins permisos té el compte, a quins altres equips pot arribar i qui té privilegis d'administrador.

**Senyals:** accessos des d'ubicacions inusuals, activitat a hores estranyes, intents repetits d'autenticació, accés a carpetes o aplicacions poc habituals per a aquell usuari. Per separat semblen detalls; junts expliquen una altra història.

## Fase 3: aconseguir més privilegis

Un compte normal sol tenir accés limitat, així que l'atacant intenta arribar a comptes d'administrador i sistemes crítics. Aquí es veu la importància del principi de mínim privilegi: si tothom és administrador del seu equip, o si hi ha comptes amb més permisos dels necessaris, un sol accés compromès obre moltes més portes.

**Senyals:** comptes d'administrador nous, canvis de permisos que ningú no ha sol·licitat.

## Fase 4: moure's per l'organització

L'objectiu ja no és només l'ordinador inicial: són els servidors, els equips d'altres companys, l'emmagatzematge compartit, les aplicacions internes i els sistemes de còpia. Per això la protecció no es pot limitar al perímetre: cada equip necessita la seva pròpia defensa.

**Senyals:** connexions entre equips que normalment no es comuniquen, eines d'administració remota que apareixen on no haurien de ser, desactivació de l'antivirus o d'altres eines de seguretat.

## Fase 5: buscar les còpies de seguretat

Si l'objectiu és bloquejar l'empresa i cobrar, les còpies de seguretat són el gran problema de l'atacant: si pots restaurar ràpidament, perd capacitat de pressió. Per això les busca i, si pot, les esborra o les xifra també.

Protegir les [còpies de seguretat](/ca/copies-de-seguretat-empresa/) és tan important com fer-les: almenys una còpia aïllada o immutable, credencials d'accés diferents de les de la resta de sistemes i proves de restauració periòdiques.

**Senyals:** canvis en la configuració de les còpies, tasques de còpia que fallen o es desactiven, esborrat de versions anteriors.

## Fase 6: robar informació

El ransomware actual no sempre es limita a xifrar. Abans sol copiar informació per pressionar amb la seva publicació: és la **doble extorsió**. Encara que tinguis còpies i ho recuperis tot, continua el risc que les dades de clients o treballadors acabin exposades, amb les obligacions de notificació que això comporta.

**Senyals:** volums inusuals de dades que surten de la xarxa, pujades a serveis d'emmagatzematge que l'empresa no fa servir.

## Fase 7: el xifratge

I aleshores passa el que tots associem amb el ransomware: els fitxers deixen d'obrir-se, els sistemes es bloquegen i apareix la nota de rescat. Ara s'entén millor: **la pantalla bloquejada no era el principi de l'atac, era el final d'una cadena.**

## Els senyals que mereixen investigació

Cap senyal aïllat no garanteix que es tracti de ransomware, però tots aquests justifiquen mirar-s'ho amb atenció:

- Inicis de sessió desconeguts o des de països inesperats.
- Sol·licituds de doble autenticació que ningú no ha iniciat.
- Comptes d'administrador nous o canvis de permisos.
- Eines de seguretat desactivades.
- Activitat anòmala als equips fora d'horari.
- Credencials corporatives que apareixen en filtracions.
- Canvis sospitosos a les còpies de seguretat.

La clau és la visibilitat: algú (una persona o un servei) ha d'estar mirant. Si a la teva empresa ningú no revisa aquestes alertes, un servei gestionat de detecció i resposta pot cobrir aquest buit.

## Una defensa per capes

No hi ha cap eina que ho resolgui tot. La seguretat funciona millor per capes, i cada capa talla la cadena en un punt diferent:

- **Prevenció:** actualitzacions, doble autenticació, [formació contra el phishing](/ca/formacio-phishing-software/), contrasenyes úniques amb un [gestor de contrasenyes](/ca/nordsecurity/) i revisió d'accessos.
- **Protecció:** seguretat als equips i reducció de privilegis. [IronWall](/ca/ironwall/) protegeix els dispositius i els accessos de l'empresa.
- **Detecció:** vigilància de l'activitat i de l'exposició externa. [GuardianRadar](/ca/guardianradar/) avisa si credencials o dominis de l'empresa apareixen exposats, que és precisament la matèria primera de la fase 1.
- **Recuperació:** còpies aïllades i provades, i un pla de resposta que tothom conegui.

## Preguntes freqüents

**Quin és el primer senyal d'un ransomware?** No n'hi ha un de sol. Inicis de sessió anòmals, credencials compromeses, canvis de permisos o comportaments estranys als equips justifiquen una investigació.

**Una còpia de seguretat em protegeix del ransomware?** És una capa fonamental per recuperar-se, però no evita l'accés inicial ni el possible robatori d'informació. A més, ha d'estar aïllada: si l'atacant hi pot arribar, també la xifrarà.

**La doble autenticació evita el ransomware?** Dificulta molt els accessos amb contrasenyes robades, que són una de les portes d'entrada més habituals, però ha de formar part d'una estratègia més àmplia.

**Quant de temps passa entre l'entrada i el xifratge?** Varia molt: d'hores a setmanes. Com més temps passa, més oportunitats hi ha de detectar-lo si algú està mirant.

## Conclusió

Quan apareix la nota de rescat, ja estem veient una de les últimes fases del problema. Una bona estratègia no se centra només a respondre al ransomware: intenta detectar i aturar la cadena molt abans d'arribar al xifratge. Si vols revisar en quin punt de la cadena la teva empresa està més exposada, [contacta amb nosaltres](/ca/#contact).

*Aquest article amplia un text del nostre butlletí setmanal [Tecnología Segura & IA](https://inogues.substack.com/), amb ciberseguretat i IA per a pimes, autònoms i centres educatius.*
