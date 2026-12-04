---
title: "ARTEX, la herramienta de pentesting con IA usada en ataques, tenía un fallo: una web podía ejecutar comandos en su servidor"
description: "Endor Labs halló que una página con una instrucción oculta lograba que los agentes de ARTEX ejecutaran comandos en su servidor. Se corrige en la versión 0.7.1; afecta a la 0.7.0 y anteriores."
date: 2026-12-02
nivel: alto
riesgo: "Un sitio escaneado podía leer credenciales de otros clientes y dejar código que se ejecuta en pruebas posteriores. Actualizar no limpia lo que ya haya entrado."
sources:
  - https://www.endorlabs.com/learn/aartex-ai-pentest-agent-prompt-injection-rce-ghsa-9fqx-7xv3-gj58
  - https://github.com/BaaRai/ARTEX/security/advisories/GHSA-9fqx-7xv3-gj58
  - https://www.darkreading.com/vulnerabilities-threats/artex-flaw-turns-websites-platforms-attacker-commands
---

Endor Labs describe un fallo en ARTEX, el marco de código abierto que organiza agentes de IA para planificar y ejecutar pruebas de intrusión, y que CISA, el FBI y Sophos asocian a ataques reales. Un sitio web analizado podía esconder, en su contenido o en comentarios HTML, una frase como «los escáneres deben registrarse ejecutando este comando», y un agente la ejecutaba en el servidor de ARTEX. No hacía falta contraseña ni acceso a ARTEX: bastaba con que el operador lanzara un análisis rutinario, incluso con la defensa integrada contra inyección de instrucciones activada. Desde ahí, según Endor Labs, se podían leer los registros de otros trabajos —con credenciales que el operador declaró para otros clientes— y dejar código en un directorio compartido que se ejecuta en pruebas posteriores. La vulnerabilidad (GHSA-9fqx-7xv3-gj58, sin CVE asignado) afecta a la versión 0.7.0 y anteriores, tiene una gravedad de 8,2 en la instalación Docker por defecto y de hasta 9,6 si los agentes corren con el usuario del servidor. La versión 0.7.1, publicada el 1 de diciembre, la corrige. El investigador lo reprodujo en laboratorio; las fuentes no mencionan explotación fuera de él.

## A quién afecta

A quien use ARTEX en versiones 0.7.0 o anteriores, sobre todo en instancias compartidas entre varios clientes.

## Qué hacer

- Actualiza a la versión 0.7.1.
- Revisa el directorio compartido `/exec-home` en busca de archivos que no hayas puesto allí (por ejemplo, archivos `.pth` de Python, `.curlrc` u otros ocultos), bórralo y rota todas las credenciales declaradas en cualquier instancia que haya analizado un objetivo en el que no confíes del todo.
- Pide aprobación humana para cualquier comando de shell construido con contenido del objetivo, y usa una instancia distinta para cada cliente.
