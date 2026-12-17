# Investigación de arquitectura

**Estado:** hipótesis; pendiente de informes y prototipos.

## Principio central

El proyecto debe tener un modelo semántico independiente de la interfaz. La UI edita el modelo; el motor de animación evalúa el modelo en un tiempo dado; el runtime web interpreta una representación exportada del mismo proyecto.

## Bloques lógicos candidatos

1. **Desktop UI:** ventanas, paneles, herramientas, comandos y accesibilidad.
2. **Project Model:** documento, escenas, nodos, jerarquías, propiedades y recursos.
3. **Import Pipeline:** lectores, normalización, diagnósticos y conversión.
4. **Composition/Renderer:** representación del escenario en el editor.
5. **Animation Engine:** pistas, keyframes, interpoladores, easing y evaluación temporal.
6. **Interaction Model:** eventos, condiciones y acciones.
7. **Asset Manager:** importación, vínculos, caché y dependencias.
8. **Web Runtime/Exporter:** serialización, recursos y reproducción en navegador.
9. **Extension API:** puntos de extensión y módulos especializados.

## Hipótesis tecnológica

Python + PySide6 es candidato para escritorio. Qt Graphics View es candidato para el escenario. JSON versionado es candidato para persistencia. SVG/PDF son rutas candidatas para intercambio vectorial. JavaScript y estándares web son candidatos para runtime.

Ninguna de estas opciones está aprobada todavía.

## Preguntas abiertas

- ¿Graphics View soporta el tipo y volumen de escena que esperamos?
- ¿Conviene un escenario Qt nativo, un canvas web embebido o una solución híbrida?
- ¿Qué representación intermedia normaliza AI, SVG y PDF?
- ¿Cómo se comparte semánticamente el modelo de animación entre editor y runtime?
- ¿Cómo se versionan y migran proyectos?
- ¿Qué sistema de plugins es seguro y mantenible?

## Prototipos de validación requeridos

1. Escena con cientos/miles de objetos y medición de interacción.
2. Importación SVG con grupos, texto, máscaras, filtros y transformaciones.
3. Prueba de importación AI/PDF con archivos representativos.
4. Timeline con pistas y keyframes, scrubbing y reproducción determinista.
5. Exportación de la misma animación a navegador y comparación visual.
