---
title: "Tener MFA no significa que puedas aceptar cualquier notificación: la fatiga MFA"
seoTitle: "Fatiga MFA: por qué no aprobar notificaciones inesperadas"
author: "GuardianHubX"
date: 2027-02-03T08:00:00+00:00
draft: false
slug: "mfa-fatiga-notificaciones-ataque"
url: "/blog/mfa-fatiga-notificaciones-ataque/"
layout: "blog"
translationKey: "mfa-fatiga-notificaciones-ataque"
categories:
  - ciberseguridad
tags:
  - autenticación-multifactor
  - contraseñas
  - phishing
  - ingeniería-social
  - concienciación-y-formación
keywords:
  - "fatiga mfa"
  - "ataque mfa bombing"
  - "notificación doble factor no solicitada"
description: "Recibes una notificación de inicio de sesión que no has pedido. Luego otra. Qué es la fatiga MFA, cómo los atacantes intentan saltarse el doble factor y tres reglas para tu equipo."
cover:
  image: "uploads/mfa-fatiga-notificaciones-ataque.webp"
  width: 1600
  height: 1067
  alt: "Manos sosteniendo un móvil con una notificación en pantalla"
  caption: "Foto: freestocks / Unsplash"
---

«¿Estás intentando iniciar sesión?»

Aparece una notificación en el móvil. Pulsas *Aprobar* sin pensarlo y sigues trabajando. Dos minutos después aparece otra. *Aprobar*. Y otra más.

Algo aquí no funciona.

## El doble factor es de las mejores medidas que existen

Quede claro desde el principio: activar la autenticación multifactor (MFA o doble factor) es una de las decisiones de seguridad más rentables que puede tomar una empresa. Reduce enormemente el riesgo de que una contraseña robada se convierta en un acceso real.

Pero MFA no significa que podamos dejar de prestar atención. Precisamente porque funciona, los atacantes dedican cada vez más esfuerzo a engañar al segundo factor.

## Qué es la fatiga MFA

Si te llega una petición de aprobación que tú no has iniciado, alguien está intentando entrar en tu cuenta y **ya conoce tu contraseña**. Le falta tu confirmación.

La técnica más sencilla consiste en bombardear al usuario con solicitudes hasta que, por cansancio, por despiste o para que paren, pulse *Aprobar*. Es lo que se conoce como **fatiga MFA** o *MFA bombing*. A veces se combina con una llamada o un mensaje de alguien que se hace pasar por el soporte informático: «Estamos haciendo una actualización, te van a llegar varias notificaciones, acéptalas».

La notificación es una señal de alarma, no una molestia.

## Otras formas de saltarse el doble factor

No todos los ataques consisten en insistir. Hay variantes más sofisticadas:

- **Páginas de phishing en tiempo real.** Una web falsa que imita el inicio de sesión de Microsoft 365 o Google te pide la contraseña y el código, y los reenvía al instante al servicio real. El atacante entra contigo. Es una evolución del [phishing](/es/phishing-que-es-y-como-evitar/) clásico.
- **Petición del código.** Alguien llama o escribe haciéndose pasar por el banco, un proveedor o el propio departamento de IT y pide «el código que te acaba de llegar por SMS». Ningún servicio legítimo te lo pedirá nunca.
- **Robo de la sesión.** Si un malware roba las cookies de sesión del navegador, el atacante puede usar una sesión ya iniciada sin pasar de nuevo por el doble factor.

Todas son formas de [ingeniería social](/es/tipos-ataques-ciberneticos/): el sistema funciona, pero se busca que sea la persona quien abra la puerta.

## Tres reglas para todo el equipo

**1. Nunca apruebes una autenticación que no has iniciado.** Aunque llegue a una hora razonable, aunque sea una sola, aunque parezca un error.

**2. Si recibes solicitudes inesperadas, avisa.** No basta con rechazarlas: hay que comunicarlo a quien gestione la informática, porque significa que tu contraseña probablemente está comprometida.

**3. Usa el método más resistente que permita tu organización.** No todos los dobles factores protegen igual.

## No todos los métodos son iguales

<div class="table-responsive">
<table class="table table-bordered table-hover align-middle">
<thead class="table-success">
<tr><th scope="col">Método</th><th scope="col">Protección frente al phishing</th></tr>
</thead>
<tbody>
<tr><th scope="row">Código por SMS</th><td>Baja: se puede interceptar o pedir por teléfono</td></tr>
<tr><th scope="row">Notificación «Aprobar / Rechazar»</th><td>Media: vulnerable a la fatiga MFA</td></tr>
<tr><th scope="row">Notificación con número de verificación</th><td>Buena: hay que escribir el número que aparece en la pantalla de inicio</td></tr>
<tr><th scope="row">Llaves de seguridad (FIDO2) y <em>passkeys</em></th><td>Muy alta: solo funcionan en la web legítima</td></tr>
</tbody>
</table>
</div>

Cualquier doble factor es mejor que ninguno. Pero si tu empresa usa Microsoft 365 o Google Workspace, activar el número de verificación o las *passkeys* para las cuentas más sensibles (dirección, administración, finanzas, administradores) es un paso sencillo que elimina la fatiga MFA de raíz.

## Si alguien intenta superar el doble factor, la primera barrera ya ha caído

Una notificación no solicitada significa que alguien tiene tu contraseña. Rechazarla evita el acceso, pero el problema sigue ahí. Lo que hay que hacer:

1. Cambiar la contraseña de esa cuenta, desde el servicio oficial.
2. Cerrar las sesiones abiertas en otros dispositivos.
3. Revisar si esa misma contraseña se usa en otros servicios y cambiarla también. Un [gestor de contraseñas](/es/nordsecurity/) evita este problema desde el principio.
4. Revisar la actividad reciente de la cuenta: reglas de reenvío de correo nuevas, accesos desde ubicaciones extrañas, cambios de configuración.
5. Averiguar de dónde ha salido la contraseña: una filtración de otro servicio, un correo de phishing, un equipo infectado.

Para ese último punto, [GuardianRadar](/es/guardianradar/) vigila si los correos y contraseñas de tu empresa aparecen en filtraciones. Saberlo antes permite cambiar la contraseña antes de que alguien empiece a mandar notificaciones.

## La formación cierra el círculo

La tecnología puede reducir el riesgo, pero en última instancia es una persona quien decide si pulsa *Aprobar*. Explicar al equipo qué significa una notificación inesperada, con un ejemplo real, lleva cinco minutos y evita muchos sustos. Nuestra [formación contra el phishing](/es/formacion-phishing-software/) incluye este tipo de situaciones.

## Preguntas frecuentes

**¿Qué hago si he aprobado una notificación por error?** Avisar inmediatamente al responsable de informática, cambiar la contraseña y cerrar todas las sesiones activas de la cuenta. Cuanto antes se actúa, menos tiempo tiene el atacante.

**¿Es seguro el doble factor por SMS?** Es mucho mejor que no tener nada, pero es el método más débil: el código se puede pedir por teléfono con engaños o interceptar. Si el servicio permite una app de autenticación o *passkeys*, mejor.

**¿Qué es una *passkey*?** Una forma de iniciar sesión sin contraseña, ligada al dispositivo y a la web legítima. Como no funciona en una página falsa, es muy resistente al phishing.

## Conclusión

El doble factor no convierte una cuenta en invulnerable. Es una capa extraordinariamente importante dentro de una estrategia más amplia. Y una notificación inesperada no se aprueba para que desaparezca: se rechaza, se comunica y nos hace preguntar **¿quién está intentando entrar?**

*Este artículo amplía un texto de nuestra newsletter semanal [Tecnología Segura & IA](https://inogues.substack.com/), con ciberseguridad e IA para pymes, autónomos y centros educativos.*
