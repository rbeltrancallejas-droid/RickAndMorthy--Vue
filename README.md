# Rick and Morty — Explorador de personajes

Aplicación web de una sola página para explorar personajes de **Rick and Morty**. Está construida con Vue 3 y Vite, y obtiene sus datos en tiempo real de la [Rick and Morty API](https://rickandmortyapi.com/documentation).

## Funcionalidades

- Carga inicial de personajes y búsqueda por nombre.
- Búsquedas codificadas correctamente para nombres con espacios o caracteres especiales.
- Paginación conectada a las páginas reportadas por la API.
- Tarjetas con retrato, nombre, estado, especie y origen.
- Estados de carga, errores comprensibles, reintento y limpieza de búsqueda.
- Interfaz adaptable a móvil y escritorio, con soporte para movimiento reducido.

La aplicación consulta la API directamente desde el navegador. Requiere conexión a internet y no necesita cuenta, clave de API ni servidor propio.

## Tecnologías

- Vue 3 con componentes de archivo único (`.vue`).
- Vite 8 para desarrollo y compilación.
- JavaScript y Fetch API; no hay una capa backend.

## Requisitos

- Node.js `^20.19.0` o `>=22.12.0` (rangos requeridos por Vite 8).
- npm.

## Empezar

Clona o descarga el repositorio, abre una terminal en su directorio e instala las dependencias desde el lockfile:

```sh
npm ci
```

Inicia el servidor local:

```sh
npm run dev
```

Abre la URL que Vite muestra en la terminal. La búsqueda se envía al presionar **Buscar** o Enter; **Limpiar** restablece el listado.

## Scripts disponibles

| Comando | Resultado |
| --- | --- |
| `npm run dev` | Inicia el servidor de desarrollo con recarga en caliente. |
| `npm run build` | Compila la aplicación optimizada en `dist/`. |
| `npm run preview` | Sirve localmente el build de `dist/` para una revisión previa al despliegue. |

Actualmente no hay scripts ni configuración para pruebas automatizadas o lint.

## Estructura del proyecto

```text
public/
  favicon.svg       Icono de la pestaña
src/
  App.vue           Interfaz, consulta a la API, búsqueda y paginación
  main.js           Creación y montaje de la aplicación Vue
  style.css         Estilos globales
index.html          Documento HTML de entrada y metadatos
vite.config.js      Configuración de Vite y del plugin de Vue
package.json        Dependencias y scripts npm
package-lock.json   Versiones bloqueadas para instalaciones reproducibles
```

## Datos y errores

La vista utiliza el endpoint de personajes:

```text
GET https://rickandmortyapi.com/api/character/?page=<página>&name=<nombre>
```

La API devuelve los personajes y la cantidad total de páginas. Una búsqueda sin coincidencias se informa en la interfaz; si hay un problema de conexión o el servicio responde con otro error, se muestra un mensaje y se puede reintentar. La disponibilidad y los datos dependen del servicio externo.

## Licencia y atribución

Este proyecto es una interfaz de práctica y no está afiliado con los creadores de Rick and Morty. Los datos se obtienen de [Rick and Morty API](https://rickandmortyapi.com/); consulta su documentación para conocer sus condiciones de uso.
