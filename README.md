# SWiSH Modern

**Entorno visual de autoría para diseño, Motion Graphics, interactividad y publicación web.**

> SWiSH Modern es una herramienta para crear, no solamente para mostrar.

## Estado del proyecto

- **Etapa:** Fase 0 — Investigación y arquitectura.
- **Versión documental:** 1.1 (alcance ampliado).
- **Desarrollo de producción:** todavía no iniciado.
- **Rama principal:** `main`.

## Visión

Recuperar la facilidad creativa de SWiSH Max en una aplicación moderna e independiente. El usuario debe poder diseñar visualmente, importar composiciones gráficas, animar objetos individuales, construir interacciones y publicar experiencias web sin programar cada elemento.

SWiSH Modern no pretende recrear Flash ni reproducir SWF. Tampoco será únicamente un generador de diapositivas: será un entorno generalista de autoría visual y Motion Graphics 2D.

## Capacidades previstas

- Editor visual con escenario, objetos, capas, grupos, reglas y guías.
- Importación de Illustrator (AI), SVG, PDF e imágenes, con degradación controlada cuando algún contenido no sea editable.
- Reconocimiento de objetos y jerarquías para animarlos individualmente.
- Composición 2D, máscaras, transparencias y modos de fusión.
- Timeline multipista, keyframes por propiedad, interpolación y curvas de easing.
- Motion Graphics: posición, escala, rotación, opacidad, color, trazados y efectos animables.
- Interactividad basada en eventos y acciones.
- Escenas, biblioteca de recursos y componentes reutilizables.
- Exportación web autónoma mediante HTML, CSS, JavaScript y recursos.
- Módulos especializados que amplíen el núcleo sin convertirlo en una aplicación de propósito único.

## Arquitectura: hipótesis por validar

La propuesta inicial es Python + PySide6 para escritorio, un modelo de proyecto versionado e independiente de la interfaz, un motor de animación desacoplado y un runtime/exportador web. Qt Graphics View, el tratamiento de AI/SVG y la estrategia de reproducción web son candidatos, no decisiones definitivas.

Ninguna tecnología se considera aprobada hasta completar investigación, prototipos y evaluación de riesgos.

## Colaboración y revisión

Las investigaciones de Claude, Gemini, Kimi y DeepSeek se almacenarán por separado en `research/`. ChatGPT coordinará la comparación y la síntesis. Los informes de agentes son propuestas: no modifican por sí solos las decisiones aprobadas.

Las decisiones arquitectónicas se registrarán en `docs/decisions/` (ADR). Ningún agente debe implementar código de producción durante la Fase 0.

## Estructura

Consulta [docs/INDEX.md](docs/INDEX.md) para navegar la documentación y [docs/FOUNDATION.md](docs/FOUNDATION.md) para el documento fundacional v1.1.

## Principios no negociables

1. Crear visualmente, no programar cada elemento.
2. El editor debe ser independiente de los proyectos que produce.
3. La animación debe pertenecer al modelo del proyecto, no a la interfaz.
4. Los objetos importados deben conservar su independencia y estructura cuando el formato lo permita.
5. No depender de Flash ni SWF.
6. No adoptar dependencias sin revisar licencias y condiciones de distribución.
7. No sacrificar facilidad de uso por complejidad técnica.
8. No aprobar arquitectura sin prototipos verificables.
9. Mantener trazabilidad de requisitos, pruebas y decisiones.
10. No confundir una animación visual con una interacción funcional.

## Licencia

Pendiente de decisión. No asumir permisos de reutilización o distribución hasta definir la licencia del proyecto.
