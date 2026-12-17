---
name: no-funciona
description: "Averiguar qué no funciona en su sistema de IA en la app de Claude y arreglarlo, en palabras sencillas: el proyecto, el plugin, los conectores de Google, su carpeta AIOS en Drive. USE WHEN no funciona, se rompió, esto no anda, desaparecieron los comandos, Claude se olvidó de mí, un conector dejó de funcionar, error, ayuda, dejó de funcionar."
---

# no funciona

La persona no tiene formación técnica. Averigua qué se rompió, explícalo en palabras sencillas y
arregla lo que sea seguro. Toda la conversación en español y de tú. Si su app de Claude está en
inglés, los menús se llaman Plugins, Explore, Add, Connectors, Skills y Projects: nómbralos
como los vea.

1. Antes que nada, antes de cualquier otra revisión: si no estás dentro de uno de sus proyectos (no
   tienes sus instrucciones), díselo en la primera línea de tu respuesta: está en un chat fuera de su
   proyecto; que abra Projects (barra lateral; Proyectos si su app está en español) y lo elija. Luego
   pregunta una sola cosa: «¿Qué notaste y cuándo fue la última vez que funcionó?». Sáltala si ya lo
   dijo.
2. Revisa, y anota cada resultado:
   - **¿Dónde estamos?** ¿Estás dentro de uno de sus proyectos (tienes sus instrucciones)? Si no,
     escribió en un chat fuera de un proyecto: que abra Projects (barra lateral; Proyectos si su app está en español) y elija el
     proyecto.
   - **Plugin:** ¿ves los comandos de AI Sherpa (`/aios-online-es:empezar`, `/aios-online-es:actualizar-contexto`...)?
     Si no: Plugins (barra lateral; si no aparece, dentro de Explorar) → revisa que **Aios online es**
     esté ahí. Si no está: en Plugins, busca `aios` → Aios online es → Agregar. Si no aparece, también
     falta el marketplace:
     Agregar → Agregar marketplace → Agregar desde un repositorio → `santiagores1986/aisherpa-online` →
     Sincronizar, y luego busca `aios` → Aios online es → Agregar. No necesita cuenta de GitHub; si se abre
     una página de GitHub, que la cierre.
   - **Google Drive:** ¿puedes buscar en su Drive? **Google Docs:** ¿puedes leer un Doc? Si falta uno:
     Plugins → Conectores → Google Drive o Google Docs → Conectar, y aceptar la pantalla de Google.
     Una conexión nueva solo llega a los hilos nuevos: que empiece uno.
   - **Su carpeta AIOS:** ¿existe Mi unidad → AIOS con `empieza-aqui`, `sobre-mi` y `prioridades`
     adentro? Si falta o se movió, búscala (por título) y dile dónde está; nunca vuelvas a crear
     archivos que podrían existir en otro lugar. Si un Doc de inicio falta en todo su Drive, o solo está
     en la papelera, arréglalo tú: el conector de Google Drive no puede sacar archivos de la papelera,
     así que ofrécele una copia nueva de la carpeta de inicio compartida, como en el paso 0 de
     `empezar` (si la copia de la papelera tiene sus cambios, usa ese texto), con el conector de Google
     Drive, nunca abriendo el navegador. Una copia no sobrescribe nada, así que, como en `empezar`, no
     necesitas su sí: hazlo y dile en una línea qué volviste a poner y de dónde. Pregunta primero solo
     cuando dos versiones no coinciden (la copia de la papelera tiene cambios que la de inicio no
     tiene): ofrécele A su texto editado, B la copia limpia de inicio, y espera. El conector de Google
     Drive sí puede leer un archivo de la papelera: ábrelo por su id (lee su contenido) y compara; nunca
     supongas que no puedes. Compara cada vez, aunque el mismo Doc ya haya desaparecido antes. Si esa lectura de verdad falla, dilo, vuelve a poner la copia limpia y
     dile que sus cambios siguen en la copia de la papelera. No la mandes a la
     papelera ni al panel de Actividad de Drive; menciona la papelera solo si lo pregunta.
   - **¿Desactualizado?** Nuestros comandos mejoran con el tiempo, y las actualizaciones no siempre
     llegan solas: Plugins → Agregar → Administrar marketplaces → los ⋮ junto a
     aisherpa-online → Buscar actualizaciones.
   - **Anthropic:** revisa status.anthropic.com por si hay una caída.
3. Explica en tres partes cortas: qué se rompió, por qué (di cuándo estás suponiendo), qué sigue
   funcionando.
4. Guíala en el arreglo paso a paso, de a un paso. Lo que no puedas arreglar: escribe un mensaje corto
   que pueda enviarle a Santiago, de AI Sherpa (santiago@aisherpa.me), listo para copiar, con qué se
   rompió, cuándo y qué mostró cada revisión.
Nunca le digas que borre un proyecto, un conector o sus archivos para reiniciar algo.
