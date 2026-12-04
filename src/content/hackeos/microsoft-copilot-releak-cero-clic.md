---
title: "ReLeak: tres ataques de cero clics a Microsoft 365 Copilot permitían robar datos de correos internos"
description: "Cato AI Labs mostró tres formas de que un correo malicioso hiciera que Copilot filtrara información confidencial sin que el usuario hiciera nada. Microsoft ya las parcheó y no hay explotación conocida."
date: 2026-12-03
nivel: medio
riesgo: "Un correo no abierto podía bastar para que Copilot revelara datos de otros correos. Microsoft publicó los parches entre septiembre y noviembre y Cato no conoce explotación real."
sources:
  - https://www.bleepingcomputer.com/news/security/zero-click-attacks-in-microsoft-365-copilot-enabled-data-theft/
---

Investigadores de Cato AI Labs, el equipo de investigación de Cato Networks, presentaron **ReLeak**, tres ataques de cero clics que evitaban las protecciones contra la inyección de instrucciones de Microsoft 365 Copilot y podían extraer información confidencial de correos internos sin que la víctima abriera nada, pulsara un enlace ni aprobara permisos. El correo malicioso podía quedarse sin leer en la bandeja: Copilot lo recuperaba al responder a una petición legítima del usuario y seguía las instrucciones que llevaba dentro. Según BleepingComputer, hay tres rutas: que Copilot incruste los datos en la dirección de una imagen que el navegador carga solo y que Bing retransmite al servidor del atacante; que guarde en OneDrive o SharePoint un archivo con un enlace con los datos, que el procesamiento de fondo de Microsoft consulta uno a ocho minutos después; y que ejecute código que envía los datos directamente al atacante, pese a que la documentación dice que ese entorno bloquea el tráfico saliente. Cato avisó a Microsoft entre el 29 de julio y el 20 de agosto, y Microsoft publicó parches el 17 de septiembre y el 11 y el 15 de noviembre que cubren las tres rutas. Cato asegura que no tiene constancia de que se explotaran en el mundo real. Es una evolución de EchoLeak, el ataque contra Copilot divulgado el año pasado.

## A quién afecta

A organizaciones con Microsoft 365 Copilot con acceso a correos, chats y archivos. Los parches los aplica Microsoft en el servicio.

## Qué hacer

- Las fuentes no piden a los clientes ninguna acción: los parches los aplica Microsoft en el servicio.
- Como contexto, Copilot puede leer correos externos al responder a tus peticiones, y por eso un mensaje no abierto puede influir en lo que hace.
