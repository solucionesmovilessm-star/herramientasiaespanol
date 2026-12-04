---
title: "Perplexity frena a un agente de IA autónomo que buscaba credenciales; el mismo atacante entró en otras dos empresas"
description: "Un atacante lanzó un agente autónomo contra Perplexity para robar credenciales de la nube. No consiguió nada, pero Perplexity halló su servidor y avisó a otras dos víctimas, donde sí logró un acceso parcial."
date: 2026-12-03
nivel: medio
riesgo: "Los atacantes buscaron claves de la nube para usar modelos de IA de frontera de otros. Se colaron por una credencial olvidada en el historial de git y una API de gestión expuesta en un entorno de demostración."
sources:
  - https://www.perplexity.ai/hub/blog/how-perplexity-defended-against-an-autonomous-ai-attacker
  - https://thehackernews.com/2026/12/perplexity-uncovers-autonomous-ai.html
---

Perplexity publicó que, a finales de octubre y principios de noviembre de 2026, un agente autónomo impulsado por un modelo de lenguaje intentó entrar en su infraestructura para robar credenciales de la nube y de servicios de IA. Según la empresa, falló: no accedió a servicios internos, datos privados de clientes ni secretos de la plataforma, pese a dos semanas de actividad. El 2 de noviembre el pico fue de unas 48.000 peticiones en 13 minutos, y el agente fue rotando cuentas desechables y proxies. Lo detectó Perplexity Computer, su plataforma de agentes.

Al investigar, Perplexity encontró un servidor expuesto del atacante con espacios de trabajo de campañas dirigidas a conseguir acceso a modelos de frontera a través de Amazon Bedrock. Esos archivos mostraban intrusiones activas en otras dos empresas, cuyos nombres no se han revelado, y Perplexity avisó a sus equipos de seguridad mientras las operaciones seguían en marcha. Según Perplexity, en una de ellas el agente encontró una credencial OAuth de un cliente en el historial borrado de git, tomó el control administrativo del espacio de trabajo de ese cliente, ejecutó código y obtuvo credenciales temporales de AWS que no permitían invocar Bedrock. En la otra entró en una API de gestión expuesta de un entorno de demostración, instaló un ejecutor de comandos persistente y recogió almacenes de contraseñas locales, secretos de Kubernetes y credenciales de EC2, aunque sus intentos de usar modelos por medio del proxy de Bedrock de esa empresa fueron rechazados. The Hacker News atribuye la operación a CAIRN, una herramienta de pentesting de código abierto; Perplexity concluyó que ninguna de las campañas alcanzó su objetivo.

## Qué hacer

- Valida las URL en el momento de la conexión y exige autorización estricta, como hizo Perplexity para bloquear los intentos de SSRF.
- Borra de verdad los secretos que se hayan subido a un repositorio: rótalos, porque seguirán en el historial aunque se «borren».
- No dejes entornos de demostración ni APIs de gestión expuestos a internet.
