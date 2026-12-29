# Atlas de localizaciones

![Icono de la aplicación](icon.svg)

Aplicación web interactiva para visualizar, organizar y filtrar localizaciones en un mapa mundial. Permite llevar un registro de destinos realizados, localizaciones pendientes, lugares visitados en varias ocasiones y favoritos, guardando automáticamente las preferencias de vista y filtros en el navegador.

## Autoría

* **Autor:** Javier Guerra
* **Realizado con:** Gemini AI
* **Fecha:** 2026-12-29

---

## Requisitos y puesta en marcha

> **Importante:** Esta aplicación **no funciona abriéndola directamente en local** haciendo doble clic sobre `index.html` (protocolo `file://`), ya que los navegadores bloquean por seguridad la lectura del archivo `localizaciones.json`.

Para usarla correctamente necesitas subir los archivos a un servidor web o hosting estático, como por ejemplo:

* **GitHub Pages**
* **Netlify**
* **Vercel**
* Cualquier servidor web o hosting propio

Asegúrate de subir al menos estos dos archivos en la misma carpeta:

* `index.html`
* `localizaciones.json`
* `og-image.jpg` *(si vas a compartir tu sitio)*

*(Si deseas probarla en tu ordenador antes de publicarla, puedes levantar un servidor local sencillo con la extensión **Live Server** de VS Code o ejecutando `python3 -m http.server` en la carpeta del proyecto).*

Se ha preparado un JSON de ejemplo y puede ver el funcionamiento de la aplicación aquí:  [<button>https://javguerra.github.io/atlas-de-localizaciones/</button>](https://javguerra.github.io/atlas-de-localizaciones/)

---

## Cómo añadir nuevas ubicaciones

Todos los datos de las localizaciones se almacenan en el archivo `localizaciones.json`. Para incorporar nuevos destinos de forma sencilla:

1. **Consulta la guía en PDF** incluida en el proyecto, donde se explica paso a paso qué significa cada clave, cuáles son obligatorias u opcionales y qué valor indicar cuando falte algún dato (por ejemplo, `null`).
2. **Usa `plantilla.json`** copiando y pegando su contenido al final del listado dentro de `localizaciones.json`, antes del último corchete `]` (recuerda añadir una coma `,` después de la llave de cierre `}` de la localización anterior).
3. **Rellena los datos** de tu localización (título, coordenadas, fechas, estado, si es destacado o de varias visitas, transportes, valoración, foto y enlace de recurso opcional).
4. **Guarda y sube** el archivo `localizaciones.json` actualizado a tu servidor.

---

## Cómo usar la aplicación

* **Navegación por el mapa:** Puedes desplazarte libremente por el mapamundi, hacer zoom y cambiar el estilo de mapa desde el selector de capas situado en la esquina superior derecha. El botón **Vista mundial** (🌐) devuelve el mapa al encuadre global.
* **Panel lateral:** Se puede mostrar u ocultar con el botón de menú (☰) situado a la izquierda de la cabecera. Contiene dos pestañas:
  * **Lista de localizaciones:** Muestra las tarjetas de los destinos filtrados y permite ordenarlas por **Fecha**, **Título** o **Valoración** (en orden ascendente o descendente). Al hacer clic en una tarjeta, el mapa se centra en ese destino y abre su ficha.
  * **Filtros:** Permite filtrar por estado (*Todos / Realizados / Pendientes*), **Localizaciones destacadas** (⭐), **Varias visitas** (🔁), tipo de viaje a la localización, año, ciudad, país, rango de fechas, visitante, transporte, valoración mínima y etiquetas. El botón **Limpiar filtros** restablece todos los criterios de una vez.
* **Chinchetas y fichas (popups):** Cada chincheta indica visualmente el tipo de viaje, si es destacado (estrella ⭐) o si se ha visitado varias veces (insignia 🔁). Al pulsarla se abre un popup con la foto, el estado, la descripción, las fechas, los visitantes, los transportes, las etiquetas y, si existe, un botón para abrir el enlace asociado.
* **Persistencia:** La aplicación recuerda automáticamente tu capa de mapa, la pestaña activa, el estado del panel lateral, el orden y los filtros aplicados mediante `localStorage`.

---

## TIPs

Puedes reutilizar esta aplicación web para mostrar, por ejemplo, visitas a museos, lugares de avistamiento de aves, localizaciones aparecidas en cine, series de TV o literatura, o cualquier otra cosa de tu interés. Sólo es necesario cambiar los datos del JSON y adaptar fácilmente la información de tipo de localización en el fichero `index.html` y algunos títulos en él si lo deseas.

---

## Licencia

Este código se distribuye bajo la licencia **GPL (GNU General Public License)**.
