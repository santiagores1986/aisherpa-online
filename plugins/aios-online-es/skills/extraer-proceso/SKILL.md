---
name: extraer-proceso
description: "Convertir lo que la persona cuenta de un proceso, hablado y desordenado, en un procedimiento escrito con pasos, responsables y excepciones, guardado como Documento de Google en sus procesos. USE WHEN extraer proceso, te cuento cómo hago X, esto es lo que hago cada vez que, saquemos el proceso, documentemos este proceso, o cuando narra un flujo de trabajo."
---

# extraer-proceso

Va a contarte cómo hace algo que se repite (un lanzamiento, los seguimientos después de un evento,
una edición del boletín), hablando, con desvíos.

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

1. Escucha todo sin interrumpir.
2. Devuélvele una primera versión ordenada, fiel a lo que contó: qué lo dispara, los pasos, quién hace
   cada uno, las herramientas, cómo sabe que quedó bien. Marca con «pendiente» lo que no dijo.
3. Pregunta de a una, y solo lo que cambia el procedimiento: las excepciones, las decisiones que solo
   ella toma, cómo se ve un buen resultado.
4. Después de su sí, escríbelo como un Documento de Google nuevo en AIOS → procesos, con el nombre del
   proceso (qué lo dispara, qué entra, los pasos con su responsable, qué sale, las excepciones, el
   punto de revisión; una página). Un proceso que ya esté en esa carpeta muestra la forma. Dale el
   enlace.
5. Cierra en cuatro líneas: qué parte podría hacer Claude mañana sin riesgo, cuál se queda en sus
   manos, y si podría volverse su propia skill (Plugins → Skills → crear una skill a partir del
   proceso).

Usa sus propias palabras y sus nombres para las cosas.
