# Flujo de automatización de Orejona FC

## Arquitectura y responsabilidades

- **Graphify — cerebro principal:** consultar memoria antes de actuar y guardar decisiones duraderas, reglas, contexto, restricciones e ideas. Una nota recién enviada puede quedar pendiente de procesamiento/revisión; confirmar que sea recuperable antes de depender de ella.
- **GitHub (`dhyaz/Claude/orejona-fc-cerebro`) — almacenamiento documental/versionado:** conservar procedimientos e ideas como respaldo legible y mantenerlos sincronizados con las decisiones del cerebro.
- **Browser Use — investigación pública:** navegar y contrastar fuentes actuales.
- **Composio + ContentStudio — preparar/publicar:** actuar solo mediante cuentas, plataformas y funciones realmente conectadas y disponibles.
- **`dhyaz/Orejona-FC` — proyecto web separado:** no modificarlo como parte de este flujo.

## Flujo operativo

1. **Entrada:** el usuario comparte una URL de imagen. Abrirla y determinar qué representa y qué contexto falta verificar.
2. **Investigación:** consultar fuentes actuales y contrastar equipos, marcador, competición, declaraciones, fecha y contexto. Separar hechos confirmados de rumores o especulación.
3. **Referencias editoriales en el momento adecuado:** para partidos del FC Barcelona, especialmente al pitido final, revisar publicaciones recientes de 433, El Chiringuito y Diario AS en Instagram y Facebook, si son accesibles. Usarlas como referencia de enfoque, jerarquía visual, longitud del titular y formato; nunca copiar titulares, textos ni diseños literalmente. No presentar publicaciones antiguas como si fueran actuales.
4. **Propuesta original:** redactar un titular breve, plantear el visual y preparar copy y hashtags adaptados a cada plataforma.
5. **Vista previa obligatoria:** mostrar al usuario la propuesta antes de publicar y esperar su aprobación explícita.
6. **Publicación:** después de la aprobación, usar únicamente las integraciones conectadas y disponibles. Verificar derechos y disponibilidad de música por plataforma.
7. **Verificación:** comprobar URL, estado o registro real de cada publicación. Si falla o no se puede comprobar, decirlo claramente; nunca afirmar que se publicó sin evidencia.
8. **Memoria y documentación:** consultar Graphify antes del trabajo; guardar allí decisiones duraderas y mantener los documentos de esta carpeta actualizados.

## Reglas obligatorias

- No inventar resultados, citas, enlaces, estados de publicación ni capacidades de integración.
- Crear contenido original; las referencias solo inspiran el enfoque editorial.
- No publicar sin mostrar la vista previa y recibir aprobación explícita.
- No suponer que una cuenta o función está conectada porque exista en la plataforma.
- No prometer ejecución en segundo plano ni decir que la automatización está desplegada hasta implementarla y probarla.
- Si un dato, permiso, conexión o resultado no se puede verificar, detener ese paso y explicarlo.
- No modificar el repositorio web `dhyaz/Orejona-FC`.

## Estado

Este documento define el procedimiento, pero por sí solo no demuestra que exista una automatización autónoma desplegada. El siguiente trabajo técnico es implementar y probar cada paso con entradas reales, integraciones disponibles y evidencia verificable.
