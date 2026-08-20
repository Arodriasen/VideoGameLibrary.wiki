# Primeros pasos

## Requisitos

- Windows 10/11 de 64 bits.
- Para compilar el proyecto tú mismo: [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0). No hace falta si solo vas a ejecutar un `.exe` ya publicado.
- Una base de datos PostgreSQL en la nube — la app no funciona sin ella. Ver [Configurar la base de datos (Neon)](Configurar-base-de-datos-Neon).

## Opción 1: descargar el ejecutable

Si solo quieres usar la app sin tocar el código, descarga el `.exe` desde la [última release](https://github.com/Arodriasen/VideoGameLibrary/releases/latest). No necesita instalación ni tener .NET instalado — es un ejecutable autocontenido para `win-x64`.

> **Aviso de SmartScreen:** al no estar firmado digitalmente, Windows puede mostrar un aviso la primera vez que lo ejecutes. Pulsa "Más información" → "Ejecutar de todas formas".

La propia app te avisará dentro de la interfaz cuando salga una versión más nueva en GitHub, con un acceso directo para descargarla.

## Opción 2: compilar desde el código fuente

1. Clona el repositorio.
2. Para probarlo directamente sin generar un ejecutable:
   ```
   dotnet run --project VideoGameLibrary.csproj
   ```
3. Para generar un `.exe` autocontenido (no necesita tener .NET instalado en el equipo donde se ejecute):
   ```
   dotnet publish VideoGameLibrary.csproj -c Release -r win-x64 --self-contained true -p:PublishSingleFile=true -p:IncludeNativeLibrariesForSelfExtract=true -o publish
   ```
   El ejecutable queda en `publish\VideoGameLibrary.exe`.

También puedes abrir `VideoGameLibrary.sln` directamente con Visual Studio 2022.

## Primer arranque

La primera vez que abras la app te pedirá la **cadena de conexión** de tu base de datos (obligatoria, ver [Configurar la base de datos (Neon)](Configurar-base-de-datos-Neon)) en la misma ventana de Ajustes donde también puedes rellenar las [claves de API](Claves-de-API) opcionales. Puedes omitir las claves de API y añadirlas más tarde desde el icono de engranaje de la barra de herramientas — la cadena de conexión, en cambio, es imprescindible para poder usar la app.

Una vez conectada, la app crea el esquema de la base de datos automáticamente; no hace falta preparar nada a mano en Neon más allá de crear el proyecto.

## Siguiente paso

Continúa con [Configurar la base de datos (Neon)](Configurar-base-de-datos-Neon) si aún no tienes tu cadena de conexión, o pasa directamente a la [Guía de funcionalidades](Guia-de-funcionalidades) si ya tienes la app en marcha.
