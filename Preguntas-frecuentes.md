# Preguntas frecuentes

### Windows me avisa de que el `.exe` no es seguro (SmartScreen)

El ejecutable no está firmado digitalmente, así que Windows SmartScreen puede mostrar un aviso la primera vez que lo ejecutas. Pulsa "Más información" → "Ejecutar de todas formas". Es un aviso estándar para cualquier ejecutable sin firma, no un indicio de problema real.

### ¿Necesito internet para usar la app?

Sí, siempre. La colección se guarda en una base de datos Postgres en la nube (ver [Configurar la base de datos (Neon)](Configurar-base-de-datos-Neon)) y no hay modo sin conexión ni copia local de respaldo automática.

### ¿En qué se diferencia de VideoGameLibraryLocal?

[VideoGameLibraryLocal](https://github.com/Arodriasen/VideoGameLibraryLocal) es la versión hermana que guarda la colección en un archivo SQLite en tu propio equipo, sin nube ni cuenta externa, pero solo se puede usar desde ese PC. VideoGameLibrary (este repositorio) guarda la colección en Postgres/Neon para poder acceder a ella desde varios dispositivos (incluida una futura versión móvil).

### ¿Puede alguien más ver mi colección?

No. La base de datos es tu propio proyecto de Neon (o el Postgres que elijas): no hay ningún servidor propio de la app por medio, y la cadena de conexión se guarda solo en tu equipo, cifrada con DPAPI.

### Introduje la cadena de conexión pero la app no arrancó / no pasó nada

Si tras guardar la cadena de conexión en el primer arranque la ventana de Ajustes se cerró pero la ventana principal no llegó a abrirse, vuelve a abrir el `.exe`: la app ya recordará la conexión guardada. Este comportamiento estaba causado por un bug ya corregido en versiones recientes — si te sigue pasando con la última versión, abre un [issue](https://github.com/Arodriasen/VideoGameLibrary/issues).

### ¿Cómo reporto un error?

Abre un [issue](https://github.com/Arodriasen/VideoGameLibrary/issues) describiendo qué esperabas que pasara y qué pasó en realidad. Si es un fallo concreto, adjunta el log correspondiente si puedes: se genera automáticamente en `%AppData%\VideoGameLibrary\logs\` y también puedes verlo dentro de la app desde el icono ⚠ de la barra de herramientas (con botones para abrir la carpeta o limpiarlo).

### ¿Cuánto tardan en borrarse los juegos eliminados?

7 días desde que se eliminan, tiempo durante el cual puedes restaurarlos desde la papelera. Pasado ese plazo se borran definitivamente.

### No tengo ninguna clave de API, ¿puedo usar la app igualmente?

Sí. Sin ninguna clave configurada, el escaneo usa únicamente UPCitemdb (sin registro), y siempre puedes rellenar los datos a mano si alguna búsqueda no encuentra el juego. Ver [Claves de API](Claves-de-API) para qué mejora cada una.
