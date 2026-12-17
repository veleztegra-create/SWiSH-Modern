# Formato de proyecto — investigación

**Candidato:** JSON versionado, con recursos externos administrados por el proyecto.

## Principios
- El documento representa contenido y comportamiento, no coordenadas de widgets de la interfaz.
- Identificadores estables para escenas, objetos, pistas y recursos.
- Jerarquías explícitas para grupos y capas.
- Unidades, origen de coordenadas, FPS y duración definidos.
- Animaciones serializadas por propiedad.
- Eventos e interacciones declarativos y seguros.
- Referencias de recursos relativas al proyecto cuando sea posible.
- Migraciones explícitas entre versiones del esquema.

## Contenido conceptual
- Metadatos del proyecto y versión del esquema.
- Configuración del escenario y mesas de trabajo.
- Escenas.
- Nodos/objetos y jerarquía.
- Propiedades y transformaciones.
- Pistas, keyframes e interpoladores.
- Efectos y máscaras.
- Eventos y acciones.
- Biblioteca y recursos.
- Preferencias de publicación.

## Decisiones pendientes
- Un archivo JSON único frente a contenedor ZIP con manifiesto y activos.
- Recursos incrustados frente a vinculados.
- Precisión numérica y unidades.
- Estrategia de migración y compatibilidad hacia atrás.
- Representación de efectos no soportados por todos los runtimes.
