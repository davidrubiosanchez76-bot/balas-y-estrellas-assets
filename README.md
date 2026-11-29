# Archivo gráfico de BALAS Y ESTRELLAS

Inventario V3: 93 recursos, 20 archivos alojados y 73 referencias externas. Se incorporan 14 géneros literarios (Heist Fiction extraído sin recompresión), 10 ilustraciones activas de géneros cinematográficos, cabecera de Filmoteca Noir y 4 variantes SVG conservadas. El índice incluye 27 autores sin retrato. Derechos pendientes de documentar; no se concede licencia general sobre imágenes de terceros.

## Estructura

- `identidad/`: cabecera.
- `portada/`: ilustraciones y rótulos.
- `personajes-noir/`: avatar heredado y referencias a personajes de recomendaciones.
- `autores`: retratos inventariados en el JSON; carpeta física pendiente de migración.
- `recursos-editoriales/`: Enrédate.
- `articulos/`: ilustraciones específicas.
- `generos-literarios/`: ilustraciones de Biblioteca Negra.
- `generos-cine/variantes/`: cuatro SVG del repositorio Filmoteca Noir; las ilustraciones activas de la página siguen referenciadas a Blogger.
- `indice-imagenes.json`: inventario de recursos, dimensiones, huellas SHA-256 de originales alojados, usos y autores sin retrato.
- `catalogo.html`: catálogo visual descargable; se puede abrir localmente.

Las imágenes se pueden consultar por `https://raw.githubusercontent.com/davidrubiosanchez76-bot/balas-y-estrellas-assets/main/` seguido de la ruta. No hace falta habilitar GitHub Pages. Alternativa: jsDelivr, pendiente de comprobar.

## Protocolo

1. Conservar originales y evitar duplicados por SHA-256.
2. Registrar procedencia y derechos de uso antes de nuevas redistribuciones.
3. Verificar URL, MIME y visualización antes de sustituir referencias en Blogger.
4. Migrar por grupos con copia de seguridad y pruebas en ordenador y móvil.
5. Mantener la plantilla V8 sin cambios hasta validar el alojamiento.

## Gestor gráfico

Descargar `gestor.html` mediante **Download raw file** en GitHub y abrirlo en el navegador. Incluye el inventario V3 y consulta el índice actualizado al arrancar. Permite buscar, filtrar, copiar URL/HTML, marcar favoritos, registrar referencias y editar metadatos localmente. Exportar `archivo-grafico-cambios.json` para revisar e incorporar al repositorio. No sube archivos ni modifica Blogger automáticamente; no necesita GitHub Pages. Las miniaturas externas dependen de sus servidores.
