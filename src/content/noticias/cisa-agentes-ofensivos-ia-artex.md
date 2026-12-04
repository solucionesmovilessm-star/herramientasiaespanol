---
title: "CISA alerta del uso de agentes de IA ofensivos: Sophos cifra en más de 100 las víctimas de una campaña con ARTEX"
date: 2026-12-02
summary: "CISA dice que ha respondido a numerosos incidentes con «marcos ofensivos agénticos» como ARTEX en agencias federales y servicios críticos de EE. UU. Sophos y Microsoft describen campañas reales. La clave, según CISA: ataques más rápidos y masivos, pero con las mismas técnicas de siempre."
sources:
  - https://www.cisa.gov/news-events/alerts/2026/11/30/defending-against-malicious-use-agentic-offensive-frameworks
  - https://www.bleepingcomputer.com/news/security/cisa-warns-of-hackers-using-ai-tools-to-target-federal-agencies/
  - https://www.sophos.com/en-us/blog/backstage-at-an-artex-financial-campaign
  - https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/
---

## Qué ha pasado

El 30 de noviembre de 2026, la agencia de ciberseguridad de EE. UU. (CISA) publicó una alerta sobre los **marcos ofensivos agénticos** (AOF, por sus siglas en inglés). Son herramientas impulsadas por modelos de lenguaje que automatizan fases de un ciberataque. CISA cita ARTEX, Cairn, PentAGI, HexStrike y Cyber Strike AI.

Según la agencia, hasta noviembre de 2026 ha observado y respondido a **numerosos incidentes** con estas herramientas en agencias federales civiles, gobiernos estatales y locales e infraestructuras críticas de EE. UU. Su mensaje central: los AOF **no cambian las técnicas ni las vulnerabilidades** que usan los atacantes, pero les permiten operar **con más velocidad y a mayor escala**, contra más organizaciones y por más vías.

## Lo que han documentado las empresas de seguridad

- **Sophos (2 de diciembre).** Sus investigadores encontraron un servidor expuesto con datos de una campaña activa con ARTEX. Afectó a **unas 100 organizaciones** entre el 9 de octubre y el 11 de noviembre, con hasta 16 tareas de intrusión en paralelo. Alrededor del **80 %** de los objetivos nombrados son del sector financiero, con concentración de pagos y banca en el sudeste asiático. Sophos señala que ARTEX no es un programa malicioso en sí, sino un marco que dirige agentes de IA que ejecutan herramientas convencionales de reconocimiento y explotación.
- **Microsoft (1 de diciembre).** Investigó la intrusión en un proveedor de internet cuya actividad en servidores Linux era coherente con una orquestación asistida por IA. Siete minutos después del primer comando recuperado ya se consultaban registros de abonados, y en 13 minutos se subieron *web shells* a tres servidores vecinos. Microsoft vinculó la infraestructura a una consola de CyberStrikeAI y observó otras siete intrusiones con patrones parecidos, aunque no pudo asociarlas a una herramienta concreta. La empresa precisa que las pruebas **no demuestran autonomía total** ni un control continuo de principio a fin.
- **BleepingComputer** recuerda que el FBI advirtió en noviembre de que ARTEX puede llevar a algunos ataques desde el objetivo inicial hasta el acceso privilegiado en menos de tres horas, y que se han vinculado a esa herramienta brechas en la CIA, la ODNI y la Agencia Nacional de Inteligencia Geoespacial, así como en la plataforma EU Academy de la Comisión Europea. En el caso de la CIA y la ODNI, la atribución no está confirmada por la fuente original ([ver nuestra nota](https://herramientasiaespanol.com/hackeo-del-dia/cia-odni-sistema-osint/)).

## Qué recomienda CISA

Las medidas son las de siempre, aplicadas con más urgencia: reducir los activos expuestos a internet, parchear primero lo más arriesgado, usar autenticación multifactor resistente al *phishing*, aplicar el mínimo privilegio, segmentar la red, centralizar los registros fuera de los equipos y detectar ráfagas de actividad de alto volumen o herramientas de seguridad desactivadas. También pide ensayar planes de respuesta que incluyan la explotación de servicios públicos, el robo de identidad, el abuso de APIs y la exposición de secretos.

## Qué significa para ti

Si gestionas una web, una API o un servidor, esto refuerza lo básico: lo que antes tardaba semanas en descubrirse ahora puede probarse en horas. Cierra lo que no tenga que estar en internet, aplica los parches, no dejes credenciales en repositorios ni en entornos de demostración y activa la verificación en dos pasos.
