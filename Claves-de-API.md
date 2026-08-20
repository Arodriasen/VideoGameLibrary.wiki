# Claves de API

La app funciona **sin ninguna clave**: el escaneo usará únicamente UPCitemdb, que no requiere registro. Añadir claves mejora la tasa de acierto y la calidad de los datos (portadas, género, plataforma), pero todas son opcionales y se pueden ir añadiendo con el tiempo desde Ajustes (icono de engranaje) sin reiniciar la app.

| Servicio | Para qué se usa | Dónde conseguirla |
|---|---|---|
| [ScanDex](https://scandex.gamery.app/) | Resolución del código de barras específica de videojuegos | Web de ScanDex |
| [IGDB](https://api-docs.igdb.com/) | Enriquecimiento por nombre (portada, género, plataforma) | Client ID y Secret desde una app registrada en la [consola de desarrolladores de Twitch](https://dev.twitch.tv/console/apps) |
| [RAWG](https://rawg.io/apidocs) | Enriquecimiento por nombre, segunda fuente | Clave gratuita en rawg.io |
| [TheGamesDB](https://thegamesdb.net/) | Portada como último recurso | Clave gratuita solicitándola en su foro |

## Cómo se usan (orden de búsqueda)

Cuando escaneas un código de barras, la app sigue una cadena en dos fases y se queda con la primera respuesta útil de cada una:

1. **Resolución por código de barras** (identifica qué juego es): primero ScanDex, si no responde prueba UPCitemdb.
2. **Enriquecimiento por nombre** (rellena huecos que la fase anterior no trajo, como portada o género): IGDB, luego RAWG, luego TheGamesDB solo para portada.

Si te falta alguna clave, esa fuente simplemente se salta — no rompe la búsqueda, solo puede que algún dato quede vacío y tengas que rellenarlo a mano.

## Dónde se guardan

Igual que la cadena de conexión de la base de datos: **solo en tu equipo**, cifradas con DPAPI (ligadas a tu usuario de Windows), en `%AppData%\VideoGameLibrary\config.json`. Nunca se suben a ningún sitio.
