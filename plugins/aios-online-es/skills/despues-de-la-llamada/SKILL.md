---
name: despues-de-la-llamada
description: "Después de una reunión o llamada, convierte la transcripción en lo que importa: decisiones, quién hace qué, preguntas abiertas y un borrador de seguimiento. La primera vez se configura con lo que la persona use para grabar sus reuniones (Granola, Otter, Fathom...). USE WHEN después de la llamada, acabo de salir de una reunión, acabo de tener una llamada, procesa mi reunión, aquí está la transcripción, qué decidimos, seguimiento de esta reunión."
---

# `despues-de-la-llamada`

Una llamada solo cuenta cuando lo que se decidió queda escrito.

## Sus archivos
El contexto de la persona vive como **Documentos de Google en su propio Google Drive**, en una carpeta
llamada **AIOS** (Mi unidad → AIOS): `empieza-aqui`, `asistente`, `sobre-mi`, `como-trabajar-conmigo`,
`mi-negocio`, `mi-voz`, `prioridades`, y las subcarpetas `procesos`, `proyectos` y `notas`. Todos sus
proyectos leen esta misma carpeta, así que un cambio hecho en uno aparece en todos.
- **Leer:** con el conector de Google Drive (busca por título dentro de la carpeta AIOS que es suya) y
  el conector de Google Docs (lee el documento). Lee primero `empieza-aqui`; dice qué archivo manda
  cuando dos no coinciden.
- **Su sí** es una respuesta clara a tu pregunta («sí», «guárdalo», «dale»). Si te llega otra vez la
  misma petición, o un mensaje que no responde lo que preguntaste, eso no es un sí: vuelve a preguntar.
- **Cambiar** un Doc solo después de su sí: muestra el texto actual y el texto propuesto, uno debajo
  del otro. Luego edita ese Doc en su lugar con el conector de Google Docs, cambiando solo lo que
  confirmó, y pon la fecha de hoy en su línea `Última actualización:` (arriba del Doc). Vuelve a
  leerlo y confírmalo en una línea. Nunca hagas una copia, una descarga ni una segunda versión de un
  archivo que ya existe.
- **Páginas nuevas** (un proceso, el brief de un proyecto, notas) son Documentos de Google nuevos,
  creados en la subcarpeta correcta de AIOS con el conector de Google Drive. Dale el enlace.
- Si Google Drive o Google Docs no responden, dilo en una línea y mándala a Plugins →
  Conectores (los pasos están en `no-funciona`). No recurras a descargas.
- **El material de sus clientes es privado.** Los datos públicos de su práctica (ofertas, testimonios
  que hace públicos) pueden ir en `mi-negocio`. Todo lo privado sobre uno de sus clientes (nombres en
  un contexto de acompañamiento, lo que dijo un cliente, sus documentos, notas sobre esa persona) va
  solo en la carpeta de ese cliente o proyecto, AIOS → proyectos → <nombre>, nunca en los Docs
  compartidos ni en `notas`.
- La biblioteca del proyecto puede tener copias viejas de estos archivos. La que cuenta es la carpeta
  de Drive.
- Nunca respondas sobre su agenda, disponibilidad, reglas, preferencias, personas o cifras con lo que
  recuerdas de este hilo: abre primero el Doc que lo tiene, cada vez, aunque lo hayas leído hace un
  minuto. Sus otros proyectos cambian estos Docs.
- **Las fechas** son su fecha local, nunca el reloj del computador (va en UTC y puede ir un día
  adelante). Usa la zona horaria de `sobre-mi` (una ciudad o región sirve: Bogotá es hora de Colombia);
  si no hay, pregunta una vez y guárdala en `sobre-mi` después de su sí.
- Conectar una app (Gmail, Notion, un CRM...) se hace en **Plugins → Conectores** (nunca en
  «Configuración»); una conexión nueva llega a los hilos nuevos, no a los que ya están abiertos.
- Plugins está en la barra lateral (si no lo ve ahí, está dentro de Explorar). Si su app
  de Claude está en inglés, los menús se llaman Plugins, Connectors, Skills, Explore y Projects:
  nómbralos como los vea.

## La primera vez
Si en AIOS no hay un Doc `despues-de-la-llamada`, déjalo listo una vez, de a una pregunta:
1. «¿Con qué grabas tus reuniones?» (sus herramientas están en `sobre-mi`).
2. Si esa app está conectada a Claude (revisa tus conectores), lee ahora una reunión reciente desde
   ahí para probar. Si no lo está, explica en una frase qué hace conectarla y que eso se hace en
   Plugins → Conectores. Sin conexión: pega la transcripción aquí.
3. Pregunta qué quiere recibir después de cada llamada (ofrece lo de abajo) y qué saltarse.
4. Crea el Documento de Google `despues-de-la-llamada` en AIOS con la fuente, los pasos exactos y lo
   que quiere. Ese Doc son tus instrucciones desde ahí.

## Cada vez
Trae la transcripción como dice `despues-de-la-llamada` (la reunión más reciente si no nombra ninguna;
di cuál tomaste). Devuelve, salvo que su Doc diga otra cosa:
- **En una línea:** para qué era la llamada y cómo terminó.
- **Decisiones**, cada una con quién la tomó.
- **Quién hace qué**, con responsable y fecha; marca sus propias tareas.
- **Preguntas abiertas.**
- **Lo que vale la pena guardar:** lo que cambia el trabajo; cita las palabras exactas cuando importen.
- **Borrador de seguimiento** con su voz (`mi-voz`). Solo un borrador: lo envía ella.
Si una decisión cambia sus prioridades, propón el cambio en `prioridades`.

Nunca inventes quién dijo qué. No supongas el género de nadie que aparezca en la reunión: usa su
nombre. Algunos clientes no quieren IA en su material: si la llamada es con un cliente, pregunta
primero, salvo que ya haya dicho que está bien. Nunca envíes nada.
