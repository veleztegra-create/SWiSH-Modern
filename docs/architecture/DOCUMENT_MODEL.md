# Modelo semántico del documento

**Versión:** 0.1  
**Fecha:** 2026-12-16  
**Estado:** Borrador conceptual para validación  
**Fase:** 0 — Investigación y arquitectura

> Este documento define cómo SWiSH Modern debería representar un proyecto. No es todavía un esquema JSON normativo ni una implementación. Los nombres y estructuras podrán cambiar después de los prototipos.

## 1. Propósito

El modelo semántico es la representación interna del contenido y comportamiento de un proyecto SWiSH Modern. Debe describir qué existe, cómo se organiza, qué propiedades tiene y cómo cambia en el tiempo, sin depender de la interfaz gráfica ni de una tecnología de renderizado concreta.

La misma definición del documento debe poder alimentar:

- El editor de escritorio.
- La vista previa.
- El motor de animación.
- El sistema de importación.
- El exportador y runtime web.
- Futuras herramientas especializadas.

El modelo no debe almacenar posiciones de paneles, selección temporal del usuario, tamaño de ventanas ni otros detalles efímeros de la interfaz, salvo que posteriormente se defina una sección explícita de preferencias de edición.

## 2. Principios obligatorios

1. **Independencia de la UI:** el documento puede crearse, validarse y evaluarse sin abrir el editor.
2. **Identidad estable:** escenas, nodos, recursos, pistas y otros elementos persistentes tienen identificadores únicos dentro del proyecto.
3. **Jerarquía explícita:** la relación padre-hijo y el orden de dibujo no dependen del orden accidental de propiedades JSON.
4. **Propiedades tipadas:** posición, color, texto, trazado y recursos tienen semánticas definidas; no son bolsas arbitrarias de datos.
5. **Animación declarativa:** una animación describe valores a lo largo del tiempo, no código ejecutable.
6. **Importación trazable:** el modelo puede conservar procedencia y diagnósticos sobre elementos importados.
7. **Versionado:** cada documento identifica la versión de esquema y puede migrarse explícitamente.
8. **Exportación reproducible:** el mismo documento y el mismo instante temporal deben producir el mismo estado evaluado, dentro de las tolerancias definidas para cada renderizador.
9. **Extensibilidad controlada:** las extensiones no pueden cambiar silenciosamente el significado de propiedades existentes.
10. **Degradación transparente:** si una característica importada no puede representarse, debe conservarse información de diagnóstico y ofrecerse una alternativa cuando sea posible.

## 3. Jerarquía conceptual

La estructura lógica inicial será:

```text
Project
├── ProjectSettings
├── AssetLibrary
├── Scenes[]
│   ├── SceneSettings
│   ├── NodeTree
│   │   ├── Layer
│   │   │   ├── Group
│   │   │   │   ├── Shape
│   │   │   │   ├── Text
│   │   │   │   └── Image
│   │   └── ...
│   ├── AnimationTimeline
│   └── InteractionDefinitions
└── ProjectMetadata
```

Esta jerarquía es conceptual. No obliga a que cada elemento tenga una clase o archivo independiente en la implementación.

### 3.1 Proyecto

Contiene la identidad y configuración global:

- Identificador del proyecto.
- Nombre y metadatos.
- Versión del esquema del documento.
- Configuración de color y unidades, cuando se defina.
- Biblioteca de recursos.
- Escenas.
- Metadatos de creación y modificación.

### 3.2 Escena

Una escena es una composición reproducible con:

- Identificador y nombre.
- Dimensiones lógicas del escenario.
- Fondo y configuración visual.
- Árbol de nodos.
- Timeline de escena.
- Definiciones de interacción.

La primera versión utilizará un escenario 2D. Las mesas de trabajo múltiples dentro de una misma escena y las escenas 3D quedan fuera del modelo inicial hasta que exista un requisito validado.

### 3.3 Nodos

Todo elemento visible o contenedor dentro de la escena será un nodo con identidad estable.

Tipos iniciales candidatos:

| Tipo | Responsabilidad |
|---|---|
| Layer | Organización, visibilidad, bloqueo y orden de una sección de contenido |
| Group | Agrupar nodos y aplicar transformaciones comunes |
| Shape | Geometría vectorial y trazados |
| Text | Contenido tipográfico y formato |
| Image | Referencia a un recurso raster |
| SymbolInstance | Instancia reutilizable de un componente, para una fase posterior |

Cada nodo tendrá, como mínimo:

- `id`: identidad estable.
- `type`: tipo semántico.
- `name`: nombre editable por el usuario.
- `parentId`: padre, cuando exista.
- `children`: referencias ordenadas a hijos, en contenedores.
- `visible` y `locked`: estado de edición/visualización definido por el modelo.
- `transform`: transformación local, cuando aplique.
- Propiedades específicas del tipo.

No todos los tipos necesitan todas las propiedades. Por ejemplo, un nodo de texto tiene contenido tipográfico; un nodo de imagen referencia un recurso.

**Distinción importante:** una Layer organiza y controla contenido; un Group representa una agrupación compositiva que puede transformar sus hijos como una unidad. No deben tratarse como sinónimos aunque ambos puedan contener nodos.

### 3.4 Orden de dibujo

El orden de hijos dentro de un contenedor define inicialmente el orden de apilamiento: los primeros se dibujan detrás de los siguientes. El modelo debe definir una sola convención y mantenerla en editor y exportación.

No se dependerá del orden alfabético de nombres ni del orden en que los objetos fueron seleccionados.

## 4. Sistema de coordenadas y transformaciones

Para la primera especificación 2D se propone:

- Unidades lógicas equivalentes a píxeles CSS, no píxeles físicos del monitor.
- Origen del escenario en la esquina superior izquierda.
- Eje X positivo hacia la derecha.
- Eje Y positivo hacia abajo.
- Transformaciones locales relativas al padre.
- Un punto de anclaje explícito para cada objeto transformable.
- Rotación expresada en grados; la convención exacta y su equivalencia entre renderizadores debe fijarse en el prototipo.

Las transformaciones deben componerse jerárquicamente. Un objeto hijo hereda la transformación de sus ancestros.

La representación inicial puede utilizar componentes legibles —posición, escala, rotación y ancla— y derivar una matriz de transformación para el renderizador. No se recomienda guardar simultáneamente valores redundantes sin una regla clara sobre cuál es la fuente de verdad.

### 4.1 Geometría y límites

Deben distinguirse:

- **Geometría local:** forma real del objeto en sus coordenadas propias.
- **Bounds locales:** límites geométricos antes de transformaciones.
- **Bounds globales:** límites resultantes en coordenadas del escenario.
- **Bounds visuales:** extensión final incluyendo trazo, filtros o sombras cuando aplique.

Esta distinción es necesaria para selección, alineación, recorte, hit-testing y animación.

## 5. Apariencia y composición

Las propiedades visuales deben tener definiciones independientes de CSS o de un framework específico.

El modelo deberá contemplar progresivamente:

- Relleno y trazo.
- Opacidad.
- Gradientes y patrones.
- Máscaras y clipping.
- Modos de mezcla.
- Filtros y efectos.
- Orden y reglas de composición.

No se debe asumir que todos los renderizadores soportarán todas las características. Cada característica tendrá un nivel de soporte documentado y pruebas de equivalencia.

Los colores deben identificar explícitamente su espacio o codificación. No se debe mezclar silenciosamente RGB, valores CSS, CMYK de impresión y colores directos. La primera versión de composición podrá utilizar sRGB como espacio de trabajo inicial, sujeto a validación.

## 6. Texto e imágenes

### 6.1 Texto

Un nodo Text deberá representar al menos:

- Contenido Unicode.
- Familia tipográfica solicitada.
- Peso, estilo y tamaño.
- Color y alineación.
- Interlineado y espaciado entre caracteres cuando estén disponibles.
- Caja de texto y reglas de ajuste.
- Información de fuente sustituta si la fuente original no está disponible.

La apariencia tipográfica puede variar entre sistemas. La exportación debe incluir una estrategia explícita de fuentes: recurso permitido, fuente web, sustitución o conversión a trazados. No se debe convertir texto a curvas automáticamente durante la importación porque eso elimina editabilidad.

### 6.2 Imagen

Un nodo Image referencia un Asset. No debe duplicar los bytes de la imagen dentro de cada nodo.

Debe definir cómo se ajusta el recurso a su caja —por ejemplo, contener, cubrir o estirar— y cómo se recorta. Los recursos originales deben mantenerse separados de las representaciones derivadas o miniaturas.

## 7. Biblioteca de recursos

Los recursos viven en una biblioteca central del proyecto y se referencian por identificador.

Un Asset debe poder registrar:

- Identificador.
- Tipo y MIME.
- Nombre original.
- Ubicación dentro del paquete o referencia externa.
- Hash de contenido para detectar cambios y duplicados.
- Dimensiones o metadatos técnicos cuando apliquen.
- Procedencia de importación.
- Estado de disponibilidad.

Las rutas externas absolutas no deben ser la única forma de localizar un recurso. El empaquetado del proyecto debe permitir moverlo a otro equipo sin romper referencias, salvo que el usuario haya elegido conscientemente recursos vinculados.

## 8. Animación y tiempo

La animación será parte del modelo semántico, no una secuencia de comandos particulares de la UI.

### 8.1 Timeline

La escena tendrá una línea de tiempo principal con:

- Duración.
- Frecuencia de fotogramas (FPS), representada de manera que admita valores racionales como 29.97.
- Unidad temporal interna definida y estable.
- Pistas de animación.
- Opcionalmente, marcadores y regiones.

Para el prototipo se recomienda almacenar tiempos como enteros en una unidad de alta resolución —por ejemplo, microsegundos— y tratar el FPS como una razón racional. La decisión final dependerá de las pruebas de precisión, sincronización y exportación.

### 8.2 Pistas

Una pista identifica:

- Nodo de destino.
- Propiedad que anima.
- Tipo de dato esperado.
- Lista ordenada de keyframes.
- Comportamiento fuera del rango de keyframes, si aplica.

La primera versión debe permitir una pista independiente por propiedad. Por ejemplo, posición X no debe estar obligatoriamente acoplada a posición Y.

### 8.3 Keyframes

Cada keyframe define:

- Tiempo.
- Valor tipado.
- Interpolación de salida hacia el siguiente keyframe.
- Parámetros de curva cuando corresponda.

Tipos iniciales de interpolación: constante, lineal y Bézier/easing. Las curvas deben evaluarse con reglas propias del modelo, no depender de una animación CSS ya iniciada.

### 8.4 Determinismo

La evaluación debe ser una función conceptual:

```text
evaluate(document, sceneId, time) -> evaluatedSceneState
```

Para el mismo documento, escena, tiempo y versión del motor, el resultado debe ser el mismo aunque el tiempo solicitado avance, retroceda o salte aleatoriamente.

Los timelines anidados, clips reutilizables, expresiones, simulaciones físicas y constraints avanzados quedan fuera del primer modelo validable. Se diseñará una vía de extensión sin incorporarlos prematuramente.

## 9. Interactividad

Las interacciones deben expresarse como definiciones declarativas y seguras:

- Evento de origen.
- Objetivo.
- Condición opcional.
- Acción permitida.
- Parámetros tipados.

Ejemplos de acciones futuras: mostrar/ocultar, cambiar de escena, reproducir/pausar una secuencia y abrir información contextual.

No se almacenará JavaScript arbitrario ejecutable como parte del documento base. Un sistema de extensiones, si se aprueba, requerirá permisos, aislamiento y una política de seguridad separada.

## 10. Procedencia y diagnóstico de importación

Los nodos importados podrán incluir metadatos de procedencia:

- Formato y archivo de origen.
- Identificador o nombre original de capa/objeto.
- Transformaciones aplicadas durante la conversión.
- Características conservadas.
- Características convertidas o rasterizadas.
- Advertencias y elementos no soportados.

Esta información no debe contaminar las propiedades visuales normales. Se mantendrá en un bloque de metadatos de importación asociado al nodo o recurso.

## 11. Identidad, referencias y consistencia

- Los identificadores no dependerán del nombre visible.
- Renombrar un objeto no romperá animaciones ni referencias.
- Eliminar un nodo debe detectar pistas, eventos o instancias que lo referencien.
- No se permitirán referencias colgantes sin diagnóstico.
- Los ciclos en la jerarquía de nodos serán inválidos.
- Un nodo no podrá ser hijo de sí mismo ni de uno de sus descendientes.
- Los IDs duplicados serán un error de validación.
- La clonación de nodos deberá definir si duplica, comparte o reasigna referencias.

## 12. Versionado y migraciones

El documento tendrá una versión de esquema independiente de la versión de la aplicación.

Las migraciones deberán ser explícitas, comprobables y, cuando sea posible, reversibles mediante copia de seguridad. Una versión futura del esquema que la aplicación no entienda no debe sobrescribirse silenciosamente.

La estrategia exacta —JSON único o paquete `.swm` con manifiesto y activos— queda pendiente. El modelo semántico debe poder serializarse independientemente de esa decisión de contenedor.

## 13. Ejemplo conceptual mínimo

El siguiente ejemplo es ilustrativo; no constituye todavía el esquema JSON definitivo:

```json
{
  "schemaVersion": "0.1-draft",
  "project": {
    "id": "project-example",
    "name": "Demo",
    "assets": [],
    "scenes": [
      {
        "id": "scene-main",
        "name": "Escena 1",
        "stage": {
          "width": 1920,
          "height": 1080,
          "background": "#ffffff"
        },
        "nodes": [
          {
            "id": "layer-artwork",
            "type": "layer",
            "name": "Artwork",
            "children": [
              {
                "id": "shape-star",
                "type": "shape",
                "name": "Estrella",
                "transform": {
                  "x": 240,
                  "y": 180,
                  "scaleX": 1,
                  "scaleY": 1,
                  "rotation": 0,
                  "anchorX": 0.5,
                  "anchorY": 0.5
                },
                "geometry": {
                  "kind": "path",
                  "pathData": "..."
                },
                "style": {
                  "fill": "#e31837",
                  "opacity": 1
                }
              }
            ]
          }
        ],
        "timeline": {
          "duration": 5000000,
          "frameRate": {
            "numerator": 30,
            "denominator": 1
          },
          "tracks": []
        }
      }
    ]
  }
}
```

El ejemplo omite deliberadamente validaciones, referencias, pistas y metadatos completos. No debe utilizarse como formato de intercambio hasta aprobar un esquema formal.

## 14. Preguntas que deben resolverse con prototipos

1. ¿La jerarquía Layer/Group funciona para importación de Illustrator y para la edición diaria, o necesitamos separar estructura de capas y árbol compositivo?
2. ¿Qué tipos de nodos vectoriales son esenciales para la primera versión: trazado genérico, rectángulo, elipse, polígono y línea?
3. ¿Qué precisión temporal es suficiente para animación y sincronización audiovisual?
4. ¿Conviene almacenar transformaciones como componentes o como matriz más descomposición editable?
5. ¿Cómo se representarán máscaras, clipping, filtros y modos de mezcla sin perder fidelidad?
6. ¿Cómo se manejarán fuentes faltantes y licencias de fuentes en proyectos compartidos?
7. ¿Qué información de procedencia de Illustrator debe preservarse para permitir reimportaciones?
8. ¿Cómo se resolverán recursos vinculados que cambian después de importar?
9. ¿Qué reglas de compatibilidad deben aplicarse cuando el runtime no soporte una característica?
10. ¿Qué parte del modelo debe ser extensible por plugins y qué parte debe permanecer cerrada y estable?

## 15. Criterios de aceptación del modelo v0.1

El modelo estará listo para pasar a un esquema formal cuando un prototipo pueda:

- Crear y validar un proyecto con dos escenas.
- Crear nodos de capa, grupo, forma, texto e imagen.
- Reordenar nodos sin perder identidad.
- Calcular transformaciones jerárquicas.
- Referenciar recursos sin duplicarlos en cada nodo.
- Animar al menos posición, escala, rotación y opacidad por pistas separadas.
- Evaluar cualquier instante de tiempo de forma determinista.
- Serializar y volver a cargar el documento sin pérdida semántica.
- Detectar IDs duplicados, referencias inválidas y ciclos jerárquicos.
- Informar características de importación que no hayan podido conservarse.

## 16. Estado

Este documento propone la estructura conceptual del modelo, pero no aprueba todavía:

- Un esquema JSON definitivo.
- Una biblioteca o framework de renderizado.
- Un formato de contenedor final.
- Una estrategia definitiva de timeline anidado.
- La compatibilidad completa con AI, SVG o PDF.

El siguiente trabajo será revisar este modelo contra casos de uso concretos y convertir sus invariantes en pruebas de concepto. Las decisiones tecnológicas se registrarán mediante ADR cuando exista evidencia suficiente.
