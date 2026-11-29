# Archivo gráfico de BALAS Y ESTRELLAS

Inventario V2: 15 imágenes WebP alojadas sin recompresión y 49 referencias externas (21 de recomendaciones y 28 nuevos retratos de Maestros del Crimen). El índice de Maestros incluye 55 autores, de los cuales 27 carecen de retrato. Descarga física de referencias y derechos de uso pendientes; no se concede licencia general sobre imágenes de terceros.

## Estructura

- `identidad/`: cabecera.
- `portada/`: ilustraciones y rótulos.
- `personajes-noir/`: avatar heredado y referencias a personajes de recomendaciones.
- `autores`: retratos inventariados en el JSON; carpeta física pendiente de migración.
- `recursos-editoriales/`: Enrédate.
- `articulos/`: ilustraciones específicas.
- `indice-imagenes.json`: inventario de recursos, dimensiones, huellas SHA-256 de originales alojados, usos y autores sin retrato.
- `catalogo.html`: catálogo visual descargable; se puede abrir localmente.

Las imágenes se pueden consultar por `https://raw.githubusercontent.com/davidrubiosanchez76-bot/balas-y-estrellas-assets/main/` seguido de la ruta. No hace falta habilitar GitHub Pages. Alternativa: jsDelivr, pendiente de comprobar.

## Protocolo

1. Conservar originales y evitar duplicados por SHA-256.
2. Registrar procedencia y derechos de uso antes de nuevas redistribuciones.
3. Verificar URL, MIME y visualización antes de sustituir referencias en Blogger.
4. Migrar por grupos con copia de seguridad y pruebas en ordenador y móvil.
5. Mantener la plantilla V8 sin cambios hasta validar el alojamiento.
