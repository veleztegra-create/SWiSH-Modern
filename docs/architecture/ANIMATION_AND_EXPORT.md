# Motor de animación y exportación — investigación

## Requisito fundamental

El motor de animación debe ser independiente de la UI y del runtime de publicación. Debe poder evaluar el estado de una escena para un tiempo dado, sin depender de que el usuario esté reproduciendo la timeline.

## Modelo conceptual
- Timeline global y timelines anidadas, si se justifican.
- Pistas asociadas a objetos y propiedades.
- Keyframes con tiempo, valor e interpolador.
- Curvas de easing y Bezier.
- Evaluación determinista y control de FPS.
- Animaciones de grupos y sincronización.
- Eventos de reproducción separados de animaciones temporales.

## Propiedades iniciales candidatas
Posición X/Y, escala X/Y, rotación, opacidad y color. Más adelante: trazados, máscaras, filtros y propiedades específicas de efectos.

## Exportación
El exportador debe convertir el modelo aprobado a una representación consumible por el runtime web, empaquetar activos y producir una salida autónoma. No debe serializar la interfaz Qt ni depender de Python en el dispositivo de reproducción.

## Riesgos a investigar
- Diferencias entre renderizado Qt y navegador.
- Fuentes, filtros y modos de fusión.
- Precisión temporal y sincronización.
- Licencias de motores o bibliotecas de animación.
- Compatibilidad de navegadores y accesibilidad.
- Rendimiento de escenas complejas.
