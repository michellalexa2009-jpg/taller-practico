# Bitácora de defectos - StudyFlow

## DEF-01
- Prueba relacionada: CP-01
- Qué pasó: La consola mostraba `Cannot read properties of null (reading 'addEventListener')`.
- Qué se esperaba: Que el formulario respondiera al evento `submit`.
- Archivo probable: `script.js`
- Sección probable: Conexión con HTML
- Causa encontrada: El selector buscaba `#formularioTareas`, pero en el HTML el formulario tiene `id="formTareas"`.
- Corrección aplicada: Se cambió el selector a `#formTareas`.
- Re-prueba: Aprobada.

## DEF-02
- Prueba relacionada: CP-02
- Qué pasó: La tarea nueva aparecía como completada desde el inicio.
- Qué se esperaba: Que la tarea naciera como pendiente.
- Archivo probable: `script.js`
- Sección probable: Crear y guardar tarea
- Causa encontrada: La propiedad `completada` estaba inicializada en `true`.
- Corrección aplicada: Se cambió `completada: true` por `completada: false`.
- Re-prueba: Aprobada.

## DEF-03
- Prueba relacionada: CP-03 y CP-04
- Qué pasó: El sistema permitía validar mal el nombre cuando el usuario escribía solo espacios.
- Qué se esperaba: Rechazar nombres vacíos o compuestos solo por espacios.
- Archivo probable: `script.js`
- Sección probable: Validaciones
- Causa encontrada: Se comparaba `nombreTarea.value === ""` en lugar de usar `trim()`.
- Corrección aplicada: Se cambió la validación a `nombreTarea.value.trim() === ""`.
- Re-prueba: Aprobada.

## DEF-04
- Prueba relacionada: CP-05
- Qué pasó: La fecha de entrega rechazaba la fecha de hoy.
- Qué se esperaba: Permitir hoy y fechas futuras.
- Archivo probable: `script.js`
- Sección probable: Validaciones
- Causa encontrada: La condición usaba `<= hoy`.
- Corrección aplicada: Se cambió a `< hoy`.
- Re-prueba: Aprobada.

## DEF-05
- Prueba relacionada: CP-06
- Qué pasó: La prioridad no se validaba al enviar el formulario.
- Qué se esperaba: Exigir una prioridad seleccionada.
- Archivo probable: `script.js`
- Sección probable: Validaciones
- Causa encontrada: No existía validación para `prioridad`.
- Corrección aplicada: Se agregó validación para `prioridad.value === ""`.
- Re-prueba: Aprobada.

## DEF-06
- Prueba relacionada: CP-07 y CP-08
- Qué pasó: Los filtros mostraban estados invertidos.
- Qué se esperaba: Pendientes mostrara tareas no completadas y completadas mostrara tareas completadas.
- Archivo probable: `script.js`
- Sección probable: Completar, eliminar y filtrar
- Causa encontrada: Las condiciones de filtrado estaban invertidas.
- Corrección aplicada: Se corrigieron los `return` de ambos filtros.
- Re-prueba: Aprobada.

## DEF-07
- Prueba relacionada: CP-09 y CP-10
- Qué pasó: El contador de pendientes y completadas estaba cruzado.
- Qué se esperaba: Pendientes = no completadas, Completadas = completadas.
- Archivo probable: `script.js`
- Sección probable: Contadores y mensajes
- Causa encontrada: Se estaban asignando los valores al revés.
- Corrección aplicada: Se intercambiaron `totalPendientes` y `totalCompletadas`.
- Re-prueba: Aprobada.

## DEF-08
- Prueba relacionada: CP-11
- Qué pasó: Completar una tarea no permitía regresarla a pendiente.
- Qué se esperaba: El botón debía alternar el estado.
- Archivo probable: `script.js`
- Sección probable: Completar, eliminar y filtrar
- Causa encontrada: `cambiarEstado` forzaba `true` siempre.
- Corrección aplicada: Se cambió a `tarea.completada = !tarea.completada`.
- Re-prueba: Aprobada.

## DEF-09
- Prueba relacionada: CP-12 y CP-13
- Qué pasó: Eliminar una tarea podía borrar la incorrecta.
- Qué se esperaba: Borrar únicamente la tarea seleccionada.
- Archivo probable: `script.js`
- Sección probable: Completar, eliminar y filtrar
- Causa encontrada: Se usaba el índice filtrado con `splice(indice + 1, 1)`.
- Corrección aplicada: Se eliminó por `id`.
- Re-prueba: Aprobada.

## DEF-10
- Prueba relacionada: CP-16
- Qué pasó: Al limpiar el formulario, los mensajes de error seguían visibles.
- Qué se esperaba: Limpiar campos y mensajes.
- Archivo probable: `script.js`
- Sección probable: Eventos
- Causa encontrada: `formulario.reset()` no borra el texto de los `small` ni el mensaje general.
- Corrección aplicada: Se agregó `limpiarErrores()` y se limpió `mensajeGeneral`.
- Re-prueba: Aprobada.

## DEF-11
- Prueba relacionada: CP-17
- Qué pasó: Limpiar completadas borraba todas las tareas.
- Qué se esperaba: Conservar las pendientes.
- Archivo probable: `script.js`
- Sección probable: Eventos
- Causa encontrada: Se asignaba `tareas = []`.
- Corrección aplicada: Se filtraron las tareas para conservar solo las no completadas.
- Re-prueba: Aprobada.
