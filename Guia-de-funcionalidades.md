# Guía de funcionalidades

## Añadir juegos

- **Escaneo con lector USB o a mano**: un lector de códigos de barras USB funciona como un teclado, así que puedes escanear directamente sobre la barra de escaneo rápido o sobre el campo de código de barras al añadir/editar.
- **Modo de escaneo rápido**: barra persistente bajo la barra de herramientas — escanear y pulsar Enter busca el juego, lo guarda y refresca la colección sin abrir ningún diálogo, con una notificación no bloqueante (snackbar) confirmando el resultado.
- **Búsqueda manual por nombre**: si el código de barras no encuentra nada, el icono de lupa junto al título (en el diálogo de añadir/editar) busca por nombre y te deja elegir entre varios candidatos si hay más de uno.
- **Alta manual completa**: puedes rellenar todos los campos a mano si prefieres no depender de ninguna búsqueda automática.

## Consultar y organizar

- **Ficha de solo lectura**: el icono de ojo en cada tarjeta abre una vista con la portada grande y todos los datos del juego.
- **Filtros**: icono de embudo junto a la búsqueda, con secciones para Plataforma, Género, Etiqueta, Año, Puntuación y Estado (jugado / falta por jugar). Los filtros se combinan entre sí.
- **Búsqueda por texto**: campo de búsqueda de la colección (atajo `Ctrl + F`).
- **Vista de cuadrícula o de lista**, con tema claro/oscuro (icono de luna/sol en la barra de herramientas).
- **Puntuación por estrellas** (1 a 5): clic sobre una estrella para puntuar, clic de nuevo sobre la misma para quitar la puntuación.
- **Etiquetas libres**: crea las etiquetas que quieras (favorito, para vender, edición coleccionista...), se muestran como chips con icono en las tarjetas, la lista y la ficha.
- **Marcar como jugado**, con filtro dedicado para ver qué te falta por jugar.

## Wishlist (lista de deseos)

Añade juegos que todavía no tienes a una lista de deseos separada de la colección. Cuando lo compras y lo escaneas, la app te avisa (snackbar) de que ya estaba en tu wishlist y te ofrece pasarlo a la colección con un botón, sin tener que darlo de alta de nuevo.

## Papelera

Los juegos eliminados no se borran al momento: se conservan **7 días** en la papelera antes de eliminarse para siempre, con opción de restaurarlos mientras tanto. Tanto el borrado individual como el borrado en bloque (selección de varias tarjetas) usan este mismo mecanismo, y ambos ofrecen deshacer justo después de eliminar.

## Estadísticas

Icono de gráfico en la barra inferior — ventana redimensionable con:

- Totales de la colección.
- Desglose por plataforma, género y etiqueta.
- Progreso de altas por año (en orden cronológico).

## Importar y exportar

- **Importación desde Excel/CSV**: las columnas se identifican por nombre, no por posición, con un paso de mapeo de columnas si los nombres no coinciden exactamente con los esperados.
- **Vista previa antes de importar**: cada fila se marca como Nuevo, Ya existe o Duplicado en el archivo, con checkbox para decidir qué importar realmente.
- **Exportación** de la colección completa a Excel (`.xlsx`) o CSV.
- **Detector de duplicados** en la colección ya guardada (Ajustes → Mantenimiento → Buscar duplicados), útil si diste de alta el mismo juego más de una vez por error.

## Mantenimiento (Ajustes → Mantenimiento)

- **Buscar duplicados** en la colección.
- Indicador de acciones y estado de la conexión a la base de datos.

## Diagnóstico

- **Registro de errores dentro de la app**: icono de aviso (⚠) en la barra de herramientas abre un visor con el log completo, con botones para abrir la carpeta de logs o limpiarlo. Útil para reportar un bug sin necesitar un depurador — ver [Preguntas frecuentes](Preguntas-frecuentes).
- **Aviso de actualización disponible**: la app comprueba en segundo plano si hay una versión más nueva publicada en GitHub y te avisa con un botón directo de descarga.
