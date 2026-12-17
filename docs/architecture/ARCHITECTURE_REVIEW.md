# Revisión arquitectónica — SWiSH Modern

**Documento:** ARCHITECTURE_REVIEW.md  
**Fecha:** 2026-12-16  
**Fase:** 0 — Investigación y arquitectura  
**Estado general:** Recomendación provisional; ninguna tecnología de producción queda aprobada por este documento.

## 1. Propósito

Esta revisión consolida las investigaciones entregadas por Claude, Gemini, Kimi y DeepSeek. Su objetivo es identificar acuerdos, contradicciones, riesgos y pruebas necesarias antes de iniciar la implementación.

No sustituye el documento fundacional ni convierte automáticamente las propuestas de los agentes en decisiones. Las decisiones definitivas se registrarán por separado mediante ADR.

## 2. Material revisado

Se consideran las entregas almacenadas en:

- `research/claude/` — arquitectura, tecnologías y modelo de proyecto.
- `research/gemini/` — experiencia de usuario e interfaz.
- `research/kimi/` — animación, timeline y runtime.
- `research/deepseek/` — auditoría técnica, compatibilidad, rendimiento y riesgos.

Los informes originales son la evidencia primaria de las propuestas de cada agente. Esta revisión es una síntesis crítica, no una transcripción. Las afirmaciones técnicas que puedan cambiar con versiones o licencias deberán verificarse nuevamente antes de adoptar dependencias.

## 3. Síntesis ejecutiva

La recomendación provisional es orientar el núcleo del producto hacia una arquitectura basada en TypeScript y tecnologías web, manteniendo desacoplados el modelo del documento, el motor temporal, el renderizado, la interfaz de edición, los importadores y el exportador.

Electron es un candidato razonable para empaquetar el editor de escritorio, pero no está seleccionado. Tauri y otras opciones deben compararse mediante un prototipo que mida integración, distribución, rendimiento y consistencia del motor web en los sistemas operativos objetivo.

La razón principal para investigar esta dirección es reducir la divergencia entre la vista previa del editor y el resultado publicado. No significa que el editor y el runtime deban ser una sola aplicación: significa que deben compartir el mismo modelo semántico, las mismas reglas de evaluación y, cuando sea viable, el mismo subsistema de composición.

**No se aprueba todavía ningún stack, framework, formato final ni dependencia de animación.**

## 4. Acuerdos y principios arquitectónicos

### 4.1 Modelo de documento independiente de la UI

El proyecto debe representarse mediante un modelo semántico, no como una serialización de widgets o controles de interfaz.

Como mínimo, el modelo debe poder describir:

- Documento, configuración del escenario y escenas.
- Nodos, objetos, grupos, jerarquías e identificadores estables.
- Transformaciones, estilos y propiedades visuales.
- Recursos y sus referencias.
- Pistas, propiedades animadas, keyframes y curvas de interpolación.
- Eventos, condiciones y acciones interactivas.
- Metadatos de compatibilidad y versión del esquema.

La UI será un cliente que edita este modelo. El motor debe poder evaluarlo sin depender de componentes visuales del editor.

### 4.2 Motor temporal determinista

El motor debe poder responder a una consulta conceptual: «¿Cuál es el estado del documento en el instante T?».

Debe soportar reproducción continua, pausa, avance, retroceso, scrubbing, evaluación fuera de orden y exportación. El resultado no debe depender de la cantidad de fotogramas que el usuario haya recorrido previamente.

Las propiedades animables se modelarán independientemente: posición, escala, rotación, opacidad, color y, progresivamente, trazados, máscaras y efectos.

### 4.3 Editor y exportación coherentes

La coherencia no se garantiza simplemente usando la misma tecnología de interfaz. Deben compartirse:

1. El modelo de documento.
2. La semántica de las propiedades.
3. Las reglas de interpolación y composición.
4. La definición de efectos y eventos.
5. Los criterios de resolución de recursos.

La vista previa y el runtime podrán tener adaptadores de renderizado distintos si el prototipo demuestra que es necesario, pero sus resultados deben compararse con pruebas automatizadas. Una diferencia conocida o no soportada debe diagnosticarse, no ocultarse.

### 4.4 Importación con diagnóstico de fidelidad

Importar un archivo no equivale a preservar toda su estructura. Cada importador debe informar qué pudo conservar, transformar, rasterizar o descartar.

Para Illustrator, SVG y PDF se evaluarán por separado:

- Capas, grupos y orden de apilamiento.
- Trazados y formas.
- Texto y fuentes.
- Imágenes incrustadas y enlazadas.
- Máscaras, clipping paths y transparencias.
- Filtros, apariencias y efectos.
- Mesas de trabajo, transformaciones y perfiles de color.

La compatibilidad debe declararse por característica y por formato; no se prometerá compatibilidad universal con AI ni equivalencia completa con Illustrator.

## 5. Comparación de las propuestas

| Área | Claude | Gemini | Kimi | DeepSeek | Síntesis |
|---|---|---|---|---|---|
| Arquitectura | Separación modular y stack TypeScript/Electron | Flujos y organización de la interfaz | Motor y runtime de animación | Auditoría de riesgos y alternativas | Adoptar la separación modular; validar el stack con prototipos |
| UX/UI | Consideraciones estructurales | Propuesta principal de interfaz | Controles temporales | Observaciones de viabilidad | Usar la propuesta de Gemini como hipótesis de UX, no como especificación cerrada |
| Animación | Modelo y componentes | Timeline como parte del flujo creativo | Evaluación temporal, keyframes y easing | Revisión de riesgos | Motor propio como autoridad semántica; APIs web como posibles adaptadores |
| Compatibilidad | Importadores y arquitectura | Flujo de importación | Reproducción y exportación | Límites y pruebas | Matriz por formato y característica |
| Riesgos | Complejidad y modularidad | Usabilidad | Sincronización y rendimiento | Auditoría crítica | Validación basada en evidencia, no votación |

Ningún agente tiene autoridad unilateral para aprobar una decisión. La calidad de cada propuesta se juzgará por evidencia, viabilidad, mantenibilidad y adecuación al producto.

## 6. Decisiones provisionales y asuntos abiertos

### 6.1 Lenguaje y aplicación de escritorio

**Candidato preferente para prototipar:** TypeScript para el modelo, motor, lógica de edición y runtime web.

**Empaquetado de escritorio:** Electron como candidato inicial de comparación; Tauri permanece como alternativa. La selección requiere medir tamaño del paquete, consumo de memoria, integración nativa, actualización, seguridad, distribución y consistencia entre plataformas.

Python + PySide6 no queda declarado inviable. Se considera una alternativa que tendría que demostrar una ventaja concreta para este producto y resolver cómo compartir de forma fiable la semántica del editor con el runtime web.

### 6.2 Renderizado

Se investigará primero una superficie de composición basada en tecnologías web, con SVG/DOM para contenido vectorial y elementos estructurados. Canvas o WebGL podrán utilizarse para casos de alto volumen o efectos que lo justifiquen.

No se debe elegir un renderizador por anticipado para todos los tipos de contenido. La arquitectura debe permitir estrategias distintas sin alterar el modelo semántico.

### 6.3 Motor de animación

El motor propio será la autoridad para evaluar el documento en un instante dado. Web Animations API, CSS u otras APIs podrán servir como mecanismos de reproducción o aceleración cuando su comportamiento coincida con la semántica del proyecto.

WAAPI no sustituye el modelo de keyframes ni debe ser la única forma de evaluar el estado en scrubbing, renderizado determinista o exportación.

### 6.4 GSAP y otras dependencias

GSAP no se adopta en esta etapa. Antes de usarlo en el núcleo o distribuirlo con el producto, se debe revisar la licencia vigente y determinar si el uso previsto —incluida una herramienta visual de autoría— está permitido. La misma revisión se aplicará a todas las dependencias, fuentes, filtros, codecs y componentes de terceros.

### 6.5 Formato de proyecto

Se mantiene JSON versionado como candidato para el documento semántico. Un contenedor de proyecto con extensión provisional `.swm`, posiblemente basado en ZIP, podría agrupar documento, recursos, miniaturas y metadatos. Esto requiere prototipo de integridad, migraciones, recuperación ante errores y gestión de recursos duplicados.

## 7. Riesgos principales

| Riesgo | Consecuencia | Mitigación |
|---|---|---|
| Divergencia entre preview y exportación | El proyecto publicado no coincide con el editor | Modelo y evaluador compartidos; pruebas de equivalencia |
| Importación AI incompleta | Pérdida de editabilidad o apariencia | Matriz de compatibilidad, diagnósticos y archivos de prueba reales |
| Exceso de complejidad del motor | Retrasos y comportamiento difícil de mantener | Alcance incremental y modelo mínimo extensible |
| Rendimiento con escenas grandes | Interfaz lenta y reproducción irregular | Escenarios de carga medidos desde prototipos |
| Diferencias entre motores web | Variaciones entre plataformas | Matriz de navegadores y sistemas operativos |
| Licencias incompatibles | Riesgo de distribución o comercialización | Inventario de dependencias y revisión de términos antes de adopción |
| Acoplamiento de UI y documento | Migraciones y cambios costosos | Modelo independiente y pruebas sin interfaz |
| Formato de proyecto prematuro | Archivos difíciles de migrar | Versionado explícito y pruebas de migración |

## 8. Programa de prototipos de validación

Los prototipos deben ser pequeños, medibles y desechables. No deben convertirse silenciosamente en el inicio de la aplicación de producción.

### P0 — Modelo semántico mínimo

Crear un documento de prueba con escenas, nodos, grupos, recursos y propiedades. Evaluarlo sin interfaz gráfica y comprobar serialización, lectura, validación y migración de versión.

**Criterio de salida:** el modelo puede crearse, guardarse, cargarse y validarse sin depender de la UI.

### P1 — Renderizado compartido

Mostrar una composición con vectores, texto, imágenes, transformaciones, opacidad y grupos tanto en la superficie de edición como en un runtime de navegador.

**Criterio de salida:** una batería de casos visuales produce resultados equivalentes dentro de tolerancias definidas y documentadas.

### P2 — Motor temporal

Implementar un conjunto acotado de propiedades, keyframes, interpolaciones y curvas. Probar reproducción, pausa, scrubbing hacia adelante y atrás, saltos aleatorios de tiempo y animaciones anidadas.

**Criterio de salida:** el estado calculado para un mismo instante es idéntico independientemente del orden de evaluación.

### P3 — Importación vectorial

Construir un corpus de archivos SVG reales y representativos que incluyan grupos, texto, máscaras, filtros, transformaciones y recursos enlazados. Después incorporar archivos AI/PDF representativos, registrando qué características sobreviven.

**Criterio de salida:** informe automatizable de características preservadas, convertidas, rasterizadas o no soportadas.

### P4 — Escalabilidad y experiencia de edición

Probar escenas de tamaño incremental, selección, transformaciones, jerarquías, timeline y reproducción bajo carga.

**Criterio de salida:** métricas reproducibles de tiempo de respuesta, FPS, memoria y estabilidad. Los umbrales se fijarán antes de comparar tecnologías, según el hardware objetivo.

### P5 — Empaquetado y distribución

Comparar Electron y Tauri con el mismo prototipo funcional.

**Criterio de salida:** decisión sustentada en datos de tamaño, rendimiento, compatibilidad, seguridad, actualización y esfuerzo de mantenimiento.

## 9. Orden recomendado de trabajo

1. Definir el modelo semántico mínimo y sus invariantes.
2. Probar el evaluador temporal sin UI.
3. Probar el renderizado web compartido entre editor y runtime.
4. Ejecutar el corpus de importación SVG y AI/PDF.
5. Medir rendimiento con escenas crecientes.
6. Comparar Electron y Tauri.
7. Registrar decisiones aceptadas en ADR antes de iniciar la implementación de producción.

Este orden prioriza los riesgos que podrían obligar a rediseñar el producto completo.

## 10. Criterios para aprobar la arquitectura

La Fase 0 no se considerará cerrada hasta que:

- El modelo de documento y sus invariantes estén especificados.
- La evaluación temporal sea determinista.
- La estrategia de renderizado haya demostrado equivalencia suficiente entre editor y runtime.
- Exista una matriz realista de importación y pérdidas para SVG, AI y PDF.
- Se hayan medido los escenarios de rendimiento acordados.
- Se haya seleccionado la tecnología de escritorio con evidencia.
- Se hayan revisado las licencias de las dependencias propuestas.
- Las decisiones estén registradas en ADR con consecuencias y riesgos explícitos.

## 11. Estado de las decisiones

| Tema | Estado |
|---|---|
| Modelo independiente de la UI | Principio arquitectónico recomendado |
| Motor temporal determinista | Principio arquitectónico recomendado |
| TypeScript para núcleo/runtime | Candidato preferente; requiere prototipo |
| Electron | Candidato; comparar con Tauri |
| PySide6/Qt | No seleccionado; no descartado por imposibilidad |
| SVG/DOM | Primera ruta de renderizado a validar |
| Canvas/WebGL | Alternativas según carga y características |
| WAAPI | Adaptador potencial; no autoridad del modelo |
| GSAP | No adoptar hasta resolver licencia y adecuación |
| JSON versionado | Candidato para persistencia |
| Contenedor `.swm` | Hipótesis de formato |
| Importación AI completa | No garantizada; requiere corpus y matriz de compatibilidad |

## 12. Conclusión

La recomendación es avanzar con prototipos de validación, no con código de producción. La decisión arquitectónica más importante no es elegir Electron, Tauri o PySide6: es establecer un modelo semántico y un motor temporal independientes que permitan editar, previsualizar y exportar sin cambiar el significado del proyecto.

La arquitectura definitiva se aprobará únicamente cuando las pruebas reduzcan los riesgos identificados y las decisiones correspondientes queden registradas en ADR.

---

**Documento vivo:** actualizar esta revisión cuando los prototipos aporten evidencia nueva. No sobrescribir los informes originales de los agentes.
