# Skill: exportar una imagen con la plantilla real de Orejona FC

## Objetivo
Crear y alojar un marcador usando la interfaz existente de https://dhyaz.github.io/Orejona-FC/; no recrear la plantilla por fuera ni cambiar el repositorio de la web.

## Procedimiento
1. Abrir Orejona FC y elegir la plantilla adecuada (por ejemplo, **Marcador**).
2. Introducir equipos, escudos, resultado y eventos. Cargar la foto del usuario en el control real **Subir foto de fondo**.
3. Si la foto solo está disponible mediante URL y la app exige un archivo local, obtenerla en la sesión de navegador y asignarla al input `image/*` como archivo (`File` + `DataTransfer`); disparar eventos `change`/`input` si hace falta. Si falla por CORS, obtener el archivo fuera del contexto de la página y luego adjuntarlo al input.
4. Confirmar en la vista previa que aparecen la foto, los escudos, el marcador y los textos correctos.
5. Exportar el PNG desde la propia aplicación. No generar una imagen sustituta.
6. Subir el PNG exportado a BasePic mediante su interfaz/herramienta conectada.
7. Abrir el enlace directo devuelto por BasePic y verificar que muestra la imagen final y sus dimensiones. Entregar el enlace de la imagen y, si existe, el de la página.
8. Informar con claridad cualquier paso que no se haya podido verificar. No presentar la URL de la foto original como si fuera el gráfico final.

## Límites
- Usar la plantilla y los controles de la web real.
- No modificar ni hacer commit en `dhyaz/Orejona-FC` para ejecutar este flujo.
- No afirmar que se exportó, subió o verificó sin evidencia.
- Usar Browser Use integrado en Composio cuando esté disponible; no invocar Browser Use independiente si el usuario lo ha prohibido.
- Conservar únicamente los datos de partido solicitados; cualquier resultado inventado debe quedar claramente etiquetado como prueba.

## Ejemplo verificado
Prueba PSG 3–1 AS Monaco, etiqueta `TEST · FINAL`. PNG final alojado en BasePic: https://basepic.com/MZpi4J7P/orejona-marcador-paris-saint-germain-3-1-as-monaco-foto.png
