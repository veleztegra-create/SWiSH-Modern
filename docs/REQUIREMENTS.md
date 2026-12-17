# Requisitos iniciales

Este documento registra requisitos de producto preliminares. Se refinarán durante la Fase 0.

| ID | Requisito | Prioridad | Validación futura |
|---|---|---|---|
| CORE-001 | Crear, guardar y abrir proyectos editables | MVP | Ciclo guardar/reabrir sin pérdida |
| CANVAS-001 | Escenario con zoom y paneo | MVP | Prueba de interacción |
| OBJ-001 | Seleccionar y transformar objetos individualmente | MVP | Prueba con varios objetos |
| LAYER-001 | Organizar objetos en capas y grupos | MVP | Jerarquía persistente |
| IMPORT-001 | Importar SVG conservando objetos cuando sea posible | MVP | Corpus de SVG de prueba |
| IMPORT-002 | Evaluar importación AI y PDF | Investigación | Matriz de compatibilidad |
| ANIM-001 | Animar posición, escala, rotación y opacidad | MVP | Prueba de reproducción |
| ANIM-002 | Keyframes por propiedad | MVP | Inspección de timeline |
| ANIM-003 | Interpolación y easing | MVP | Comparación de curvas |
| FX-001 | Efectos y transiciones reutilizables | Posterior | Catálogo de efectos |
| INTER-001 | Eventos y acciones visuales | Posterior | Escena interactiva de prueba |
| EXPORT-001 | Exportar proyecto web autónomo | Posterior | Abrir en navegador sin Python |
| EXT-001 | Añadir módulos sin modificar el núcleo | Arquitectura | Prototipo de extensión |

## Requisitos de calidad
- Proyectos versionados y migrables.
- Separación entre interfaz, modelo, animación e importación/exportación.
- Pruebas automatizadas y visuales.
- Gestión explícita de formatos incompatibles.
- Licencias compatibles con el modelo de distribución.
- Errores comprensibles y recuperación ante fallos.
