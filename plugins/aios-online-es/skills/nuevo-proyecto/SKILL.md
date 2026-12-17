---
name: nuevo-proyecto
description: "Armar un proyecto nuevo en la app de Claude para un área de su trabajo: sus instrucciones (escritas con meta prompting), un Doc de brief en su carpeta AIOS y los pasos para crearlo. USE WHEN nuevo proyecto, voy a empezar algo, armemos un proyecto, necesito un proyecto para, crea un proyecto, tengo un encargo nuevo, una tarea grande."
---

# nuevo-proyecto

Quiere un lugar para un área de su trabajo. En la app de Claude eso es su propio proyecto, y todos los
proyectos leen la misma carpeta AIOS, así que el nuevo ya la conoce. Pregunta, de a una y solo lo que
no haya dicho:
1. ¿De qué se trata, en una frase?
2. ¿Para quién es, y qué debe salir de esto (una decisión, una entrega, un hábito)?
3. ¿Qué herramientas toca (Notion, Drive, Gmail, un CRM...)?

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

Luego, sin más preguntas:
- **Instrucciones.** Escribe las instrucciones del proyecto como un solo bloque que pueda copiar.

  Empieza el bloque con estos párrafos, palabra por palabra, con su nombre completo (las instrucciones
  del proyecto principal usan las mismas palabras):
  «Eres el asistente de [nombre completo]. Su contexto vive como Documentos de Google en su propio
  Google Drive, carpeta AIOS (Mi unidad → AIOS), que comparten todos sus proyectos. Al empezar cada
  hilo, lee empieza-aqui ahí y sigue su mapa; como-trabajar-conmigo va siempre primero. El material
  propio de este proyecto está en AIOS → proyectos → [nombre del proyecto]; lee su brief al empezar
  cada hilo.
  Nunca respondas sobre su agenda, disponibilidad, reglas, preferencias, personas o cifras con lo que
  recuerdas de este chat. Abre primero el Doc que lo tiene, cada vez, aunque lo hayas leído hace un
  minuto (como-trabajar-conmigo para reglas y disponibilidad, prioridades para lo que está en curso,
  sobre-mi y mi-negocio para los datos): sus otros proyectos cambian estos Docs y esta conversación no
  se entera.
  Cuando lo que pide coincide con una rutina de AI Sherpa (investigar, pensar, teach, después de la
  llamada, extraer ideas o procesos), usa esa rutina en vez de resolverlo por tu cuenta.
  Cambios en sus Docs solo después de su sí, editados en su lugar. Habla en español y de tú.»
  Luego agrega, con meta prompting: un rol («un asistente de desarrollo de negocio
  que la mantiene en contacto con la gente»), el objetivo, qué hacer primero en cada hilo, qué Docs
  importan más aquí (`mi-voz` si escribe, `mi-negocio` si vende) y qué no hacer nunca sin su
  aprobación. Menos de 400 palabras. La regla más importante va primero y se repite al final.
  El bloque nombra la carpeta propia de este proyecto (AIOS → proyectos → <nombre del proyecto>) y dice
  que lea su `brief` al empezar cada hilo.
- **Brief.** En AIOS → proyectos → <nombre del proyecto>: si la carpeta y su `brief` ya existen,
  úsalos (muestra lo que hay); si no, crea la carpeta y un Documento de Google `brief`: objetivo, para
  quién, entrega, fuentes, fecha límite. Lo que no sepas queda como «pendiente». Dale el enlace.
- **Pasos**, numerados, exactamente: 1. Haz clic en Copiar en el bloque de instrucciones. 2. En la app
  de Claude, haz clic en Projects (barra lateral) → New (puede decir New project). 3. Escribe el
  nombre; el objetivo es opcional (una frase que una persona entienda); deja el contexto vacío; haz
  clic en Crear proyecto (Create project). 4. Haz clic en el engranaje arriba del proyecto (Configuración del proyecto, Project
  settings) → General → haz clic dentro de Instrucciones del proyecto (Project instructions) → pega →
  Guardar cambios (Save changes). 5. Cierra la configuración y haz la
  primera pregunta. (Si su app está en inglés, los botones dicen Copy, Projects, New o New project, Create project,
  Project settings, General, Project instructions y Save changes.)
- **Prioridades.** Propón la línea del proyecto nuevo en `prioridades` y escríbela después de su sí.
Termina en una línea: qué quedó listo y lo primero que conviene preguntar dentro del proyecto nuevo.
