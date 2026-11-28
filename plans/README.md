# Planes de animación: web Mente Efectiva

Generados con `improve-animations` sobre `sitios/mente-efectiva/index.html` en el commit `e5a7f4f`. Cada plan es autocontenido: lo puede ejecutar cualquier agente sin contexto previo.

| # | Plan | Severidad | Estado |
| --- | --- | --- | --- |
| 001 | [Quitar el doble suavizado de la inclinación 3D](001-tilt-sin-doble-suavizado.md) | HIGH | TODO |
| 002 | [Pasos del cuestionario rápidos e interrumpibles](002-pasos-cuestionario-rapidos.md) | HIGH | TODO |
| 003 | [Check de las opciones sin `scale(0)`](003-check-opciones-sin-scale-cero.md) | HIGH | TODO |
| 004 | [Transición entre vistas más corta y sin blur](004-transicion-entre-vistas.md) | MEDIUM | TODO |
| 005 | [Zoom del mapa con `ease-in-out` y 500 ms](005-zoom-mapa-ease-in-out.md) | MEDIUM | TODO |

## Orden recomendado

1. **002** y **003**: el flujo de conversión (cuestionario). Son los cambios que más se notan.
2. **001**: la inclinación de las tarjetas en escritorio.
3. **004**: navegación entre vistas, sobre todo en celulares.
4. **005**: mapa de sedes.

## Dependencias

- Ninguna dura: los cinco planes tocan reglas distintas del mismo archivo y se pueden aplicar en cualquier orden.
- **002** cambia la keyframe `pasoEntra`, que también usan las filas del resumen y la ficha del mapa. Es intencional: también se vuelven más rápidas.

## Hallazgos sin plan todavía

Del mismo análisis, pendientes de decidir:
- Temas del cuestionario con keyframe `pop` y rebote (MEDIUM).
- Reacomodo del filtro del equipo en 450 ms con curva escrita a mano (MEDIUM).
- Presión de los botones con `--ease-suave` en 180 ms (MEDIUM).
- Acordeones de preguntas y perfiles en 450 ms (LOW).
- Tres curvas de salida casi iguales para unificar (LOW).
- "Reducir movimiento" que elimina también los fundidos útiles (LOW).

Oportunidades: realzar la opción preseleccionada al llegar desde "Quiero atenderme con…" o "Agendar aquí", y un fundido breve para el aviso "Elige al menos un tema.".

## Nota sobre la versión publicada

La página publicada para el equipo se genera a partir de `sitios/mente-efectiva/index.html`. Después de ejecutar los planes, hay que volver a generarla y publicarla para que el equipo vea los cambios.
