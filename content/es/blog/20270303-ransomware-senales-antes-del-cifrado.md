---
title: "El ransomware no empieza con una pantalla bloqueada: las señales previas al cifrado"
seoTitle: "Fases de un ataque de ransomware y señales para detectarlo"
author: "GuardianHubX"
date: 2027-03-03T08:00:00+00:00
draft: false
slug: "ransomware-senales-antes-del-cifrado"
url: "/blog/ransomware-senales-antes-del-cifrado/"
layout: "blog"
translationKey: "ransomware-senales-antes-del-cifrado"
categories:
  - ciberseguridad
tags:
  - ransomware
  - copias-de-seguridad
  - autenticación-multifactor
  - respuesta-incidentes
  - pymes
keywords:
  - "fases ataque ransomware"
  - "señales ransomware"
  - "detectar ransomware antes del cifrado"
description: "Cuando aparece la nota de rescate, el ataque lleva días o semanas en marcha. Las siete fases de un ransomware, las señales que deja cada una y cómo cortarlo antes del cifrado."
cover:
  image: "uploads/ransomware-senales-antes-del-cifrado.webp"
  width: 1600
  height: 900
  alt: "Sala de servidores con cables y luces de los equipos"
  caption: "Foto: Taylor Vick / Unsplash"
---

Llegas a la oficina, enciendes el ordenador y no puedes abrir ningún documento. Las carpetas compartidas tampoco funcionan. Otros compañeros empiezan a tener el mismo problema. Y aparece un mensaje: tus archivos han sido cifrados y hay que pagar un rescate.

Para nosotros, el ataque acaba de empezar. Para el delincuente, es el final de una historia que comenzó mucho antes, a veces semanas antes. **El [ransomware](/es/ransomware-que-es-y-como-protegerse/) no empieza cuando se bloquean los ordenadores: ese suele ser uno de los últimos pasos.**

Entender las fases previas es la mejor manera de cortarlo a tiempo.

## Fase 1: conseguir una puerta de entrada

El atacante necesita entrar. Las vías más habituales:

- **Credenciales comprometidas.** Una contraseña corporativa aparece en una filtración y alguien la prueba contra Microsoft 365, la VPN u otros servicios.
- **[Phishing](/es/phishing-que-es-y-como-evitar/).** Un empleado introduce sus credenciales en una página falsa o abre un adjunto malicioso.
- **Vulnerabilidades o configuraciones inseguras** en equipos expuestos a internet que no se han actualizado.

**Señal:** un inicio de sesión que nadie reconoce, o una notificación de doble factor que nadie ha pedido.

## Fase 2: reconocer el terreno

Entrar en una cuenta no basta. El atacante necesita entender dónde está: qué sistemas hay, qué información es valiosa, qué permisos tiene la cuenta, qué otros equipos puede alcanzar y quién tiene privilegios de administrador.

**Señales:** accesos desde ubicaciones inusuales, actividad a horas extrañas, intentos repetidos de autenticación, acceso a carpetas o aplicaciones poco habituales para ese usuario. Por separado parecen detalles; juntos cuentan otra historia.

## Fase 3: conseguir más privilegios

Una cuenta normal suele tener acceso limitado, así que el atacante intenta llegar a cuentas de administrador y sistemas críticos. Aquí se ve la importancia del principio de mínimo privilegio: si todo el mundo es administrador de su equipo, o si hay cuentas con más permisos de los necesarios, un solo acceso comprometido abre muchas más puertas.

**Señales:** nuevas cuentas de administrador, cambios de permisos que nadie ha solicitado.

## Fase 4: moverse por la organización

El objetivo ya no es solo el ordenador inicial: son los servidores, los equipos de otros compañeros, el almacenamiento compartido, las aplicaciones internas y los sistemas de copia. Por eso la protección no puede limitarse al perímetro: cada equipo necesita su propia defensa.

**Señales:** conexiones entre equipos que normalmente no se comunican, herramientas de administración remota que aparecen donde no deberían, desactivación del antivirus o de otras herramientas de seguridad.

## Fase 5: buscar las copias de seguridad

Si el objetivo es bloquear la empresa y cobrar, las copias de seguridad son el gran problema del atacante: si puedes restaurar rápido, pierde capacidad de presión. Por eso las busca y, si puede, las borra o las cifra también.

Proteger las [copias de seguridad](/es/copias-de-seguridad-empresa/) es tan importante como hacerlas: al menos una copia aislada o inmutable, credenciales de acceso distintas a las del resto de sistemas y pruebas de restauración periódicas.

**Señales:** cambios en la configuración de las copias, tareas de copia que fallan o se desactivan, borrado de versiones anteriores.

## Fase 6: robar información

El ransomware actual no siempre se limita a cifrar. Antes suele copiar información para presionar con su publicación: es la **doble extorsión**. Aunque tengas copias y recuperes todo, sigue el riesgo de que los datos de clientes o empleados acaben expuestos, con las obligaciones de notificación que eso implica.

**Señales:** volúmenes inusuales de datos saliendo de la red, subidas a servicios de almacenamiento que la empresa no usa.

## Fase 7: el cifrado

Y entonces pasa lo que todos asociamos con el ransomware: los archivos dejan de abrirse, los sistemas se bloquean y aparece la nota de rescate. Ahora se entiende mejor: **la pantalla bloqueada no era el principio del ataque, era el final de una cadena.**

## Las señales que merecen investigación

Ninguna señal aislada garantiza que se trate de ransomware, pero todas estas justifican mirar con atención:

- Inicios de sesión desconocidos o desde países inesperados.
- Solicitudes de doble factor que nadie ha iniciado.
- Nuevas cuentas de administrador o cambios de permisos.
- Herramientas de seguridad desactivadas.
- Actividad anómala en los equipos fuera de horario.
- Credenciales corporativas que aparecen en filtraciones.
- Cambios sospechosos en las copias de seguridad.

La clave es la visibilidad: alguien (una persona o un servicio) tiene que estar mirando. Si en tu empresa nadie revisa estas alertas, un servicio gestionado de detección y respuesta puede cubrir ese hueco.

## Una defensa por capas

No existe una herramienta que resuelva todo. La seguridad funciona mejor por capas, y cada capa corta la cadena en un punto distinto:

- **Prevención:** actualizaciones, doble factor, [formación contra el phishing](/es/formacion-phishing-software/), contraseñas únicas con un [gestor de contraseñas](/es/nordsecurity/) y revisión de accesos.
- **Protección:** seguridad en los equipos y reducción de privilegios. [IronWall](/es/ironwall/) protege los dispositivos y los accesos de la empresa.
- **Detección:** vigilancia de la actividad y de la exposición externa. [GuardianRadar](/es/guardianradar/) avisa si credenciales o dominios de la empresa aparecen expuestos, que es justo la materia prima de la fase 1.
- **Recuperación:** copias aisladas y probadas, y un plan de respuesta que todos conozcan.

## Preguntas frecuentes

**¿Cuál es la primera señal de un ransomware?** No hay una única señal. Inicios de sesión anómalos, credenciales comprometidas, cambios de permisos o comportamientos extraños en los equipos justifican una investigación.

**¿Una copia de seguridad me protege del ransomware?** Es una capa fundamental para recuperarse, pero no evita el acceso inicial ni el posible robo de información. Además, tiene que estar aislada: si el atacante puede llegar a ella, la cifrará también.

**¿El doble factor evita el ransomware?** Dificulta mucho los accesos con contraseñas robadas, que son una de las puertas de entrada más comunes, pero debe formar parte de una estrategia más amplia.

**¿Cuánto tiempo pasa entre la entrada y el cifrado?** Varía mucho: de horas a semanas. Cuanto más tiempo pasa, más oportunidades hay de detectarlo si alguien está mirando.

## Conclusión

Cuando aparece la nota de rescate, ya estamos viendo una de las últimas fases del problema. Una buena estrategia no se centra solo en responder al ransomware: intenta detectar y detener la cadena mucho antes de llegar al cifrado. Si quieres revisar en qué punto de la cadena está tu empresa más expuesta, [contacta con nosotros](/es/#contact).

*Este artículo amplía un texto de nuestra newsletter semanal [Tecnología Segura & IA](https://inogues.substack.com/), con ciberseguridad e IA para pymes, autónomos y centros educativos.*
