# Configurar la base de datos (Neon)

VideoGameLibrary guarda tu colección en una base de datos **PostgreSQL** en la nube. No hay ningún servidor propio de la app de por medio: la base de datos es tu propio proyecto, así que nadie más tiene acceso a tus datos. Esto también significa que **se requiere conexión a internet** — no hay modo sin conexión.

Se recomienda [Neon](https://neon.tech) porque tiene un plan gratuito **permanente** (sin tarjeta de crédito) que sobra de sobra para una colección personal, pero cualquier Postgres accesible desde internet sirve igual.

## Crear el proyecto en Neon

1. Crea una cuenta gratuita en [neon.tech](https://neon.tech).
2. Crea un proyecto nuevo, eligiendo la región más cercana a ti.
3. No hace falta activar nada más — ni "Neon Auth" ni ninguna otra opción de backend adicional. Solo necesitas la base de datos Postgres en sí.

## Obtener la cadena de conexión

1. En el dashboard del proyecto, ve a la pestaña **Connection string**.
2. Copia la cadena en formato **.NET/Npgsql** si Neon te la ofrece directamente en ese formato.
3. Si solo tienes la cadena estándar (`postgresql://usuario:contraseña@host/basededatos?sslmode=require`), adáptala a este formato:
   ```
   Host=<host>;Database=<basededatos>;Username=<usuario>;Password=<contraseña>;SSL Mode=Require
   ```

## Conectar la app

1. Abre Ajustes (icono de engranaje en la barra de herramientas, o el diálogo de primer arranque).
2. Pega la cadena en el campo de "Conexión a la base de datos".
3. Pulsa **GUARDAR Y CONECTAR**. La app crea el esquema automáticamente la primera vez que se conecta.

Si necesitas cambiar de base de datos más adelante (por ejemplo, para usar otro proyecto de Neon), repite estos pasos desde Ajustes en cualquier momento — no hace falta reiniciar la app.

## Dónde se guarda la cadena de conexión

Se guarda **solo en tu equipo**, cifrada con la protección de datos de Windows (DPAPI) ligada a tu usuario, en `%AppData%\VideoGameLibrary\config.json`. Solo se puede descifrar iniciando sesión con ese mismo usuario de Windows en ese mismo equipo — si compartes el PC pero cada persona tiene su propia cuenta de Windows, las claves de una no son legibles desde la otra.

## Explorar tus datos directamente (opcional)

Como es Postgres estándar, puedes conectarte a tu proyecto de Neon con cualquier cliente Postgres (por ejemplo `psql` o pgAdmin) usando el mismo host/usuario/contraseña, con `SSL Mode = Require`. Las tablas y columnas las crea Entity Framework Core en PascalCase, así que en `psql` hay que usar comillas dobles, por ejemplo:

```sql
SELECT "Id", "Title", "Platform", "Genre", "Year" FROM "Games" ORDER BY "Id" LIMIT 20;
```
