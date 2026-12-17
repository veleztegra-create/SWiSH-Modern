# SWiSH Modern — Documento fundacional v1.1

**Estado:** Proyecto conceptual documentado. Fase 0 iniciada. Desarrollo de producción pendiente.

## 1. Visión

Desarrollar una aplicación de escritorio inspirada en la filosofía de SWiSH Max, reconstruida con tecnologías modernas y ampliada con capacidades propias.

El objetivo es que una persona pueda diseñar visualmente, importar composiciones gráficas, animar objetos individuales, construir interacciones y publicar experiencias web sin depender de escribir código para cada elemento.

No se pretende recrear Flash ni reproducir SWF. Se pretende recuperar la facilidad creativa de SWiSH y llevarla a un entorno moderno.

## 2. Filosofía

- Crear visualmente, no programar cada elemento.
- Controlar objetos, capas, grupos, escenas y animaciones.
- Trabajar con una línea de tiempo multipista.
- Aplicar efectos mediante herramientas visuales.
- Construir interacciones mediante eventos y acciones.
- Importar composiciones existentes y convertir sus elementos en objetos animables cuando sea técnicamente posible.
- Exportar proyectos web independientes.
- Permitir extensiones y módulos especializados.

## 3. Naturaleza del producto

SWiSH Modern será un entorno generalista de autoría visual y Motion Graphics 2D, con interactividad y publicación web. No será únicamente un generador de diapositivas ni una copia integral de After Effects.

Debe permitir tanto crear una animación gráfica independiente (por ejemplo, un logotipo animado) como integrarla en una presentación o experiencia interactiva.

## 4. Arquitectura tecnológica inicial (hipótesis)

| Componente | Candidato inicial |
|---|---|
| Aplicación de escritorio | Python + PySide6 |
| Escenario | Qt Graphics View / QGraphicsScene |
| Formato de proyecto | JSON versionado |
| Recursos gráficos | AI, SVG, PDF, PNG, JPG, GIF y formatos a evaluar |
| Motor de animación | Motor propio, independiente del editor |
| Motor de publicación | HTML, CSS y JavaScript |
| Reproducción | Navegadores modernos y estándares web |
| Exportación | Proyecto web autónomo |

Estas tecnologías son propuestas iniciales y deberán validarse mediante investigación y prototipos antes de comprometer la arquitectura.

El editor, el modelo de proyecto, el motor de animación, los importadores y el exportador deben mantenerse separados.

## 5. Módulos principales

### A. Editor visual
- Escenario configurable y mesas de trabajo.
- Selección y transformación de objetos.
- Capas, grupos y jerarquías.
- Panel de propiedades.
- Reglas, guías, alineación y ajuste.
- Zoom, paneo y navegación del escenario.

### B. Importación y reconocimiento de objetos
- Importación de AI, SVG, PDF e imágenes.
- Detección de objetos, grupos, trazados, textos e imágenes incrustadas.
- Conservación de jerarquías y nombres cuando sea posible.
- Conversión de elementos importados en objetos seleccionables y animables.
- Diagnóstico de elementos no compatibles y alternativas de conversión o rasterización.
- No exigir al usuario separar manualmente todos los objetos antes de importar.

**Advertencia:** la compatibilidad AI no debe prometerse de forma absoluta. Deben investigarse lectura directa, contenido PDF compatible, SVG y rasterización de respaldo. La fidelidad y editabilidad dependerán de las características del archivo y del formato.

### C. Composición 2D
- Orden de apilamiento y jerarquías.
- Anclajes y transformaciones.
- Máscaras y recortes.
- Opacidad, transparencias y modos de fusión.
- Agrupación y composición de elementos.

### D. Timeline y motor de animación
- Timeline multipista.
- Keyframes por objeto y por propiedad.
- Posición X/Y, escala, rotación, opacidad, color y otras propiedades.
- Duración, FPS, reproducción y navegación por fotogramas.
- Interpolación lineal y curvas Bezier/easing.
- Copiar, pegar, desplazar y sincronizar keyframes.
- Animaciones anidadas y de grupos.
- Previsualización consistente y determinista.

### E. Biblioteca de efectos y Motion Graphics
- Fade, zoom, desplazamientos y rotaciones.
- Transiciones y revelados de texto.
- Máscaras animadas.
- Filtros y efectos aplicables a objetos.
- Presets reutilizables y efectos personalizados.
- Efectos combinados y animables.

### F. Interactividad
- Botones y áreas interactivas.
- Eventos de clic y otros eventos soportados.
- Mostrar/ocultar objetos y capas.
- Cambiar escenas.
- Ejecutar secuencias.
- Ampliar imágenes y mostrar información contextual.
- Separación clara entre animación temporal e interacción por eventos.

### G. Escenas y biblioteca
- Escenas y secuencias.
- Recursos vinculados o incrustados.
- Componentes reutilizables.
- Organización, búsqueda y gestión de activos.

### H. Exportador y runtime web
- Generación de HTML, CSS y JavaScript.
- Recursos organizados y rutas controladas.
- Presentaciones y animaciones independientes.
- Adaptación a diferentes resoluciones.
- Funcionamiento sin instalar Python en el equipo de visualización.
- Comportamiento de reproducción documentado y probado en navegadores.

### I. Extensiones y módulos especializados
- Presentaciones técnicas de producción.
- Comparación de patrones y artes.
- Visualización de capas y separaciones.
- Evidencias y anotaciones.
- Transformaciones geométricas.
- Diagramas de procesos.
- Presentaciones corporativas y contenido educativo.

Los módulos deben complementar el editor sin comprometer su naturaleza generalista.

## 6. Plan de desarrollo

- **Fase 0 — Investigación y arquitectura:** estudiar SWiSH Max, alternativas modernas, formatos, licencias, modelo de proyecto, riesgos y alcance del MVP.
- **Fase 1 — Editor funcional:** escenario, importación inicial, objetos, capas, propiedades y guardado/apertura.
- **Fase 2 — Motor de animación:** timeline, keyframes, interpolación, efectos básicos y previsualización.
- **Fase 3 — Interactividad:** eventos, acciones, botones y navegación entre escenas.
- **Fase 4 — Exportación:** runtime web, optimización, responsividad y pruebas entre navegadores.
- **Fase 5 — Módulos especializados:** herramientas técnicas, componentes reutilizables y extensiones.

## 7. Metodología

El desarrollo será incremental. Cada módulo deberá contar con objetivo, requisitos, arquitectura, implementación verificable, pruebas, registro de decisiones y validación antes de avanzar.

No se aceptarán grandes entregas de código sin revisión. Durante la Fase 0 no se implementará código de producción.

## 8. Agentes y responsabilidades

- **Claude:** arquitectura de software, estructura, tecnologías y escalabilidad.
- **Gemini:** UX/UI, interfaz del editor y flujo creativo.
- **Kimi:** motor de animación, interpolación, transiciones y timeline.
- **DeepSeek:** auditoría técnica, riesgos, compatibilidad, rendimiento y pruebas.
- **ChatGPT:** coordinación, investigación complementaria, comparación de propuestas, síntesis y documentación de decisiones.

Las opiniones de los agentes son insumos independientes. Ninguna propuesta se aprueba por autoridad o mayoría automática.

## 9. Principios no negociables

- No convertir el proyecto en un simple generador de diapositivas.
- No depender de Flash ni SWF.
- No crear una arquitectura monolítica.
- No sacrificar facilidad de uso por complejidad técnica.
- No implementar funciones sin utilidad definida.
- No confundir animación visual con interacción funcional.
- Mantener el editor independiente de los proyectos que produzca.
- No asumir compatibilidad completa de formatos sin pruebas.
- Revisar licencias de todas las dependencias antes de distribuir.
- Diseñar desde el principio para animar objetos individuales, aunque el MVP implemente un conjunto reducido de propiedades.

## 10. Objetivo final

Construir una herramienta propia de autoría visual que permita diseñar, importar, animar, interactuar y publicar presentaciones y experiencias web profesionales.

**SWiSH Modern debe ser una herramienta para crear, no solamente para mostrar.**
