# Revisión de rutina y funcionamiento

La aplicación sigue siendo un único `index.html`. Esta carpeta contiene únicamente herramientas de revisión; no añade funciones a la web. GitHub Pages/Jekyll excluye por defecto las carpetas que empiezan por `_`.

## Antes de editar

1. Obtener el `index.html` actual de `main` y conservar su SHA.
2. Comparar con la rutina enviada: semana, orden, grupos, modalidad, número de series, rangos, anteriores, objetivos, RIR, calentamientos, descansos y precauciones. Comprobar también cardio, cierre y sueño.
3. Si no cambia la prescripción ni hay una corrección aprobada, conservar el HTML. Evitar commits de rutina sin cambios.
4. Para una revisión de la misma semana, conservar la clave de almacenamiento y los identificadores de los campos. Crear una clave distinta solo para una semana nueva.
5. Presentar cualquier propuesta de UX o de comportamiento antes de implementarla. No reprogramar el entrenamiento desde el desarrollo.

## Prueba automática local

Requisitos: Node.js y Playwright con sus navegadores. Desde la raíz del repositorio:

```sh
npm install --no-save --package-lock=false playwright
npx playwright install chromium webkit
node _qa/revision.cjs
```

El script abre un servidor local temporal con el HTML y crea contextos de navegador independientes. No conecta con la web publicada ni usa registros del usuario. Los resultados y capturas se escriben en una carpeta temporal; su ubicación aparece en la salida. Se puede elegir otra con `QA_OUTPUT_DIR`.

Si el entorno ya tiene Chromium, se puede indicar su ruta con `QA_CHROMIUM_EXECUTABLE`. No se incluyen navegadores ni dependencias en el repositorio.

Las comprobaciones vigentes de fidelidad de series están fijadas para la semana 2–6 de noviembre de 2026: deben actualizarse desde la nueva prescripción, nunca copiarse automáticamente del HTML a comprobar. Las revisiones anteriores están conservadas en el historial de Git. La revisión textual completa de cargas y precauciones sigue siendo necesaria.

## Qué comprobar

- Arranque real y errores de ejecución durante todo el recorrido, además de sintaxis.
- Seis pestañas, campos vacíos y fidelidad de las series prescritas.
- Registro por formulario, RIR, cero explícito, coma decimal, comentarios y exportación.
- Copia al portapapeles, recarga e invalidación de resúmenes tras editar o cambiar de sesión.
- Carrera parcial, cálculo de media, rodilla durante y seguimiento al día siguiente.
- Cardio dual, bici omitida, descanso y campos condicionales.
- Bloque de piernas omitido y reactivado, conservando cargas y RIR.
- Paralelas realizadas u omitidas: no exportar valores antiguos de un apoyo omitido ni añadir series de tríceps no prescritas.
- Sueño parcial y horas inválidas.
- Cancelación y confirmación del borrado, sin borrar otras semanas.
- Almacenamiento inválido, campos sin identificadores duplicados y ancho móvil de 390 px.
- Fecha al actualizar una sesión al día siguiente y coherencia entre tiempo y distancia.

## Informe y publicación

Cada comprobación informa `PASS`, `FAIL` o `NO EJECUTADO`. Si un navegador no arranca, se registra como no ejecutado, nunca como superado. Un error que interrumpe el recorrido queda registrado y devuelve una salida de fallo. El proceso también falla si no se pudo ejecutar ninguna prueba en Chromium.

WebKit automatizado no equivale a una prueba en Safari de un iPhone real. Informar esa limitación por separado.

Antes de publicar, volver a comprobar el SHA remoto. Tras publicar, comprobar el despliegue y abrir la web para confirmar la semana servida y el arranque. No probar el botón de borrado en el navegador habitual del usuario.

## Revisión del 26 de octubre de 2026

La rutina reenviada no cambia la prescripción de la V7 publicada. Se conserva `index.html` y la clave de datos de esta semana.

- **PASS:** 19 comprobaciones en Chromium a 390 × 844 px.
- **NO EJECUTADO:** WebKit y Safari real.
- **FAIL:** al añadir la rodilla al día siguiente y regenerar el resumen, `Realizada` cambia al día de la nueva exportación.
- **FAIL:** se permite exportar una distancia positiva con tiempo total de cero minutos y velocidad `—`.

Los dos fallos se reprodujeron en el script y quedaron pendientes de aprobación; no se trataron como resultados esperados para dar un verde artificial. La revisión inicial no modificó la interfaz ni el registro existente.


## Correcciones aprobadas y verificadas el 26 de octubre de 2026

- Cada sesión conserva la fecha de su primer resumen válido, incluso al regenerarlo para añadir la rodilla al día siguiente. La fecha persiste en la misma clave semanal de almacenamiento.
- Si existe un resumen anterior guardado, se recupera su fecha antes de invalidar la salida al abrir. Si no se conserva una fecha anterior, se usa la del primer resumen válido generado con esta versión, sin inferir el día de entrenamiento.
- Carrera, cinta y bici bloquean la exportación cuando la distancia es positiva y el tiempo correspondiente es cero. El aviso usa el listado de validación existente. Cero tiempo y cero distancia siguen permitidos; las omisiones y el descanso ignoran los datos de bloques omitidos.
- **PASS:** 28 comprobaciones de Chromium, incluidas las dos regresiones, persistencia de fecha, recuperación de fecha anterior, fecha independiente por sesión, cinta, bici y omisiones.
- **NO EJECUTADO:** WebKit y Safari real.
- No cambian prescripciones, distribución visual, campos de entrenamiento ni la clave semanal.


## Rutina final del 26–30 de octubre: V7.1

- Lunes: aproximación de bíceps y prueba de 10 kg en S2 (6–8 reps), con S1 a 8 kg × 12 y S3 a 8 kg × 10–12. Rango 6–12; RIR 2–3 y precauciones del salto del 25 %. Viernes: 8 kg y aviso de no repetir la prueba.
- Paralelas lunes y viernes: familiarización de 15–20 s con pies apoyados, sin carga completa, sin descensos ni fondos dinámicos. Campos solicitados de tiempo, tipo de apoyo, asistencia y molestias/aprensión 0–10; sin RIR ficticio ni series extra de tríceps.
- Los resultados de un apoyo cargado de la versión anterior se mantienen guardados y se muestran como registro anterior. Los campos de familiarización son distintos para no reclasificar una ejecución antigua como pies apoyados. La opción antigua de apoyo cargado requiere seleccionar de nuevo una opción válida.
- Nuevos campos: rodilla antes de correr, durante prensa, después de cuádriceps y hombro durante flexiones. Se validan y exportan; no se completan automáticamente con cero.
- Se actualizan calentamientos, rango de gemelos del miércoles (10–16), anteriores de cardio y precauciones de la versión final. Misma semana y clave de almacenamiento. Se conservan las correcciones aprobadas de fecha y tiempo/distancia.
- **PASS:** 32 comprobaciones en Chromium, incluidas fidelidad de la prueba de bíceps, formularios de familiarización, nuevas molestias y conservación de registros anteriores. Revisión visual de las tarjetas de bíceps y paralelas en ancho de 390 px.
- **NO EJECUTADO:** WebKit y Safari real.


## V7.2 — Omisión por ejercicio (30 de octubre de 2026)

Solicitud aprobada: un checkbox «Omitir ejercicio» por tarjeta, con comentario opcional. Se mantiene la prescripción de V7.1 y la clave semanal.

- Marcar el checkbox excluye de validación las series, el RIR y las molestias específicas de ese ejercicio, incluidos valores antiguos inválidos. Los campos se desactivan sin borrar sus datos; el checkbox y los comentarios siguen activos.
- El resumen muestra «Omitido» y el comentario solo si se escribió. No exporta las antiguas series como realizadas. Al desmarcar, se recuperan los valores y vuelven sus validaciones.
- Los campos vacíos por sí solos no significan omisión. El calentamiento y el cierre de sesión mantienen sus comprobaciones.
- Paralelas usa el mismo checkbox en lugar del selector anterior de omisión. Las omisiones explícitas anteriores se conservan; una opción antigua de apoyo cargado no se convierte en familiarización realizada.
- **PASS:** 37 comprobaciones en Chromium. Nuevas pruebas de omisión con campos vacíos en peso corporal, cargas, tiempos, molestias y familiarización; comentario opcional; persistencia; restauración de datos/RIR; exclusión de valores inválidos; cierre obligatorio y migración de omisiones.
- **NO EJECUTADO:** WebKit y Safari real.


## V8 — Semana 2–6 de noviembre de 2026

- Nueva clave `entreno_v8_semana_2026-11-02`, sin borrar ni copiar resultados de octubre. La exportación conserva la fecha del primer resumen válido.
- Programación cotejada: ocho ejercicios en A, nueve en B y diez en C. Todos mantienen el checkbox de omisión con comentarios opcionales.
- Prensa B: aunque la plantilla enumera hasta tres series, el objetivo limita a un máximo de dos a 40 kg; solo se muestran dos campos y el resumen indica S3 omitida por programación. La segunda es condicional, al igual que las series indicadas de curl femoral, hip thrust, abductores y piernas C.
- Series condicionales: ambos campos vacíos equivalen a omitida, con identificación expresa en la salida. Si se rellena uno, el otro es obligatorio. No se inventan ceros, pesos ni repeticiones. Si todo el ejercicio se omite, se usa su checkbox.
- Cierres de fuerza: hombro, rodilla derecha, rodilla izquierda y lumbar independientes. Miércoles: rodilla derecha antes; prensa y extensión de cuádriceps: rodilla durante y después.
- Carrera: campos de bloques, total, distancia, tiempo trotando, esfuerzo y rodilla antes/durante/después, con seguimiento opcional a las 24 h. No se exigen los antiguos registros individuales de tiempo de calentamiento y vuelta a la calma.
- Jueves: bici 10–20 min o caminata cómoda en llano 20–30 min, mediante un único selector y un único registro. No se exige completar ambas opciones ni se prescribe cinta inclinada. Se mantiene el descanso por evolución de rodilla.
- Paralelas: solo aviso de no hacer bajadas ni fondos, pendiente de valoración profesional. No hay formulario de ejecución esta semana.
- **PASS:** 24 comprobaciones en Chromium: arranque, fidelidad, campos vacíos, registros separados de rodillas, exportación/copia/recarga, carrera, series condicionales completas y omitidas, omisiones/restauración, alternativas del jueves, fecha a las 24 h, sueño, borrado limitado a noviembre, almacenamiento inválido y presentación móvil de 390 px. Revisión visual adicional de prensa B y cardio B.
- **NO EJECUTADO:** WebKit y Safari real.


## V9 — Semana 9–13 de noviembre de 2026

- Clave nueva `entreno_v9_semana_2026-11-09`; conserva registros de semanas anteriores.
- A: prueba de press 30 kg con aproximación 25 kg y control de hombro; tres series de tríceps.
- B: femoral, extensiones, hip thrust y abductores tienen tres series programadas obligatorias; prensa dos a 35–40 kg. Plancha lateral S1/S2 en segundos por lado.
- C: press inclinado con mancuernas 6 kg sustituye horizontal; registra hombro y estabilidad/aprensión.
- Paralelas A/C: solo control escapular asistido, con tiempo y molestias, sin RIR; tipo de apoyo en A. Checkbox de omisión con comentario opcional.
- Jueves: bici 15–20 min o cinta llana 20–30 min, 5–5,5 km/h y 0 %. Sin añadir calentamiento no prescrito.
- QA: 27 comprobaciones Chromium, incluida omisión reversible de ejercicios nuevos, tres series obligatorias, series condicionales C, fecha persistente y separación semanal. Ancho móvil 390 px. WebKit/Safari real no ejecutados.


## V9.1 — Reorganización de la semana 9–15 noviembre de 2026

- Tres sesiones: miércoles 11 A + cinta; jueves 12 B; viernes 13 C + bici. Se conserva la pestaña de sueño.
- Sin carrera programada: no volver a incorporarla hasta que el usuario solicite retomarla. Próxima progresión de cinta: consolidar 5,5 km/h al 2 % antes de subir una sola variable.
- Misma semana: conserva `entreno_v9_semana_2026-11-09` e identificadores de sesiones A/B/C. Los nombres internos mon/wed/fri identifican las sesiones históricas; los títulos y pestañas muestran miércoles/jueves/viernes. Las fechas de ejecución ya registradas no se alteran.
- Los registros de carrera, cardio alternativo y piernas C retirados se conservan almacenados; no se muestran, validan ni exportan como parte de esta programación. No se convierten en los nuevos bloques de cinta o bici.
- C elimina prensa, femoral y gemelos. Incluye aviso de omisión por programación. B mantiene las tres series de femoral, extensiones, hip thrust y abductores y dos de prensa a 35–40 kg.
- Cinta A: 15–20 min; 0–5 a 5,0–5,5 km/h y 0 %; 5–15 a 5,5 y 2 %; últimos 5 opcionales a 5,5 y 0 %. Bici C: 15–20 min de resistencia baja y constante.
- Cada bloque de cardio registra su propio tiempo y distancia; la media se calcula con esos valores. Cinta distingue velocidad programada y media real. El tiempo total del gimnasio permanece independiente. Distancia positiva con tiempo cero y bloque mayor que sesión impiden generar.
- Checkbox de omisión en ejercicios y cardio, con comentario opcional, sin borrar los datos. Paralelas solo tiempo y molestias; sin RIR, tipo de apoyo ni asistencia obligatorios.
- **PASS:** 25 comprobaciones Chromium: fidelidad, exportación conjunta, ausencia de carrera y piernas C, cálculo de velocidad, omisiones y restauración, tres series obligatorias, hombro, persistencia, datos anteriores, fechas, copia, sueño, borrado limitado y ancho móvil 390 px. Revisión visual de ambas tarjetas cardio.
- **NO EJECUTADO:** WebKit / Safari real.


## V10 — Semana 16–20 noviembre de 2026

- Semana nueva: `entreno_v10_semana_2026-11-16`; no copiar resultados ni fechas de la semana anterior.
- Cinco días separados: A lunes; cinta + Pallof martes; B miércoles; bici jueves; C viernes. Sin carrera.
- Prescripción actualizada desde el texto final del usuario: nuevas cargas, prensa 40 kg sin subida, tres extensiones programadas, press inclinado 7,5 kg repetido.
- Nuevos: empujes escapulares en pared (dos series sin RIR), Pallof por lado y reverse pec deck que sustituye laterales del viernes. Paralelas solo asistidas el viernes.
- Plancha lateral: S1 derecha/izquierda y S2 derecha/izquierda independientes; se validan y exportan los cuatro tiempos sin duplicar un dato para ambos lados.
- Registros de control/temblor y hombro según campos suministrados; escalas 0–10 únicamente donde lo especifica la rutina. Campos de comentarios opcionales.
- Cinta: 20 min al 0 %, fases 5,5/6/5,5 km/h. Velocidad seleccionada separada de media real calculada por tiempo y distancia. Bici 15–20 min, sin registro previo inventado. Ambos cardio tienen cierre completo de molestias y energía.
- Cierre semanal solicitado: cinco decisiones explícitas sobre sesión realizada/no realizada, rodilla 24 h después de B, respuesta de hombros, control/temblores y sensaciones. No inferir sesiones realizadas a partir de formularios parcialmente cumplimentados.
- Se mantiene checkbox de omisión con comentario opcional, datos recuperables al desmarcar y ceros explícitos para series no realizadas.
- **PASS:** 26 comprobaciones Chromium: fidelidad, campos nuevos, cero explícito, omisión/restauración, cálculo cardio, cuatro tiempos por lado, cierres diarios y semanal, persistencia, copia, fecha, sueño, separación semanal y borrado limitado. Revisión visual de Pallof y plancha a 390 px.
- **NO EJECUTADO:** WebKit / Safari real.


## V10.1 — Revisión final y proceso compacto

- Misma semana y clave V10. Se conservan identificadores, resultados y fechas. Cargas y series sin cambios.
- Bloques/superseries y numeración recuperados en interfaz y resumen; reglas de rondas y cargas de prueba completas.
- Nuevos registros: control del hombro en rotación, lumbar/técnica, rodilla izquierda previa, hombro en plancha lateral y estabilidad en remo. Extensiones solo exige rodilla durante según la última plantilla; el dato posterior anterior se conserva sin mostrarse.
- Press inclinado: aprensión/estabilidad pasa a texto conservando su clave y valor previo. Paralelas separa hombro y aprensión; el registro conjunto previo se conserva como tal, sin inferir dos valores.
- Cierre semanal añade tolerancia al Pallof press y reverse pec deck.
- QA: 30 PASS en Chromium, WebKit/Safari real no ejecutados. Pruebas existentes reutilizadas y cuatro casos añadidos para los cambios. Salida compacta, detalle en results.json.
- Proceso para futuras actualizaciones: [PROCESO.md](PROCESO.md). Separar programación y plantilla es una propuesta pendiente; no se aplica en esta versión.


## Separación aprobada de programación y plantilla

- `_src/rutina.json` es la fuente de datos semanal, incluidos reglas, fechas, ejercicios, campos y cierre. `_src/plantilla.html` conserva presentación y lógica. `_src/generar.py` genera el `index.html` autónomo.
- Sin peticiones adicionales de red, base de datos ni cambios del procedimiento de publicación. La web y la clave de almacenamiento de V10.1 permanecen iguales.
- Actualización habitual: editar rutina → generar → comprobar → QA → publicar fuentes e index juntos. Documentación: [_src/README.md](../_src/README.md).
- Generación determinista, modo `--check` para detectar HTML desactualizado y validación antes de escribir; datos inválidos no sobrescriben la versión válida.
- QA: 30 PASS funcionales en Chromium y 6 pruebas del generador. Comparación anterior/nueva: siete pantallas y siete resúmenes idénticos, recuperación del estado persistido y captura visual equivalente. WebKit/Safari real no ejecutados.


## V11 — Semana 23–27 noviembre de 2026

- Actualización solo de datos y HTML generado; plantilla y generador sin cambios. Nueva clave `entreno_v11_semana_2026-11-23`, sin trasladar resultados de la semana anterior.
- Consolidación con anteriores confirmados A 17/11, B 18/11, C/cinta 13/11. Pallof, reverse pec deck y bici siguen sin resultado confirmado; no se atribuyen ejecuciones a la semana anterior.
- Objetivos y notas cotejados con la rutina enviada. Plancha lateral añade aprensión 0–10 mediante la configuración de campos existente. Mantiene cuatro tiempos por lado y criterio de detener por pérdida de control.
- QA: 32 PASS en Chromium; batería existente adaptada a semana y objetivos; dos casos nuevos para aprensión/omisión e historial confirmado. Safari real/WebKit no disponibles.


## V11.1 — Actualización exclusiva de cardio

- Misma clave semanal V11; A/B/C de fuerza sin cambios, comprobadas contra los datos previos.
- Cinta martes: 35 min, fases 5–5,5 km/h a 0–1 %, 5,3–5,5 a 4–5 % y 5 a 0 %; fatiga de piernas opcional. Pallof con instrucciones actualizadas.
- Bici jueves: 7 min suaves + 5 × (2 min RPE 6 + 2 min RPE 3) + 8 min suaves. Intervalos completados entero 0–5, esfuerzo máximo y global separados. Esfuerzo global conserva la clave anterior; no se infiere el máximo.
- Plantilla ampliada únicamente para los campos solicitados: métricas numéricas configurables y reutilización de escalas/textos de cardio; valida, omite, conserva y exporta igual que los ejercicios.
- QA: 34 PASS Chromium y 6 pruebas del generador; sintaxis y revisión visual del bloque de intervalos. Safari real/WebKit no ejecutados.



## V12 — Semana 30 noviembre–4 diciembre de 2026

- Nueva clave `entreno_v12_semana_2026-11-30`, resultados y fechas vacíos; historial anterior conservado. Programación cotejada con rutina suministrada.
- Cinta cinco fases de 35 min, velocidad/inclinación predominantes y máximas separadas, minutos al 8 % y esfuerzos global/máximo.
- Pallof con banda: nuevo tipo band sin peso en kg, dos series por lado, color/grosor/anclaje/tensión. Campos de control y hombro conservados.
- B registra fatiga tras cardio y de gemelos. Prensa limitada a 50 kg; cuatro tiempos independientes en plancha. Bici añade cadencia opcional y fatiga, mantiene cinco intervalos.
- C conserva objetivos y últimos registros del 13/11; notas de sesiones no realizadas y referencias de pruebas aisladas. Sin incorporar aperturas inversas con mancuernas ni Wall Side Plank. Cierre semanal actualizado.
- Plantilla: etiquetas cardio configurables, notas/pre-registros por sesión y tipo band. Generador actualizado para admitir band.
- QA: 36 PASS Chromium y 6 pruebas del generador; revisión visual de Pallof con banda. WebKit/Safari real no ejecutados.

## V13 — Semana excepcional 7–13 diciembre de 2026

- Miércoles 9 Fuerza 1, viernes 11 Fuerza 2 y domingo 13 cinta + Pallof. La distribución A/B/C habitual sigue disponible en el historial Git; esta excepción no modifica la plantilla.
- Clave nueva `entreno_v13_semana_2026-12-07`; datos anteriores conservados en el navegador.
- Cargas e historial cotejados con el plan proporcionado. Tirón a 40 kg, prensa máximo 50 kg, curl martillo añadido, plancha lateral con cuatro tiempos y campos separados de hombro/aprensión.
- Solo cambia rutina.json y el HTML generado. Identificadores internos reutilizados dentro de la nueva clave; las etiquetas muestran los días efectivos.
- QA específico: `node _qa/excepcional.cjs` (Playwright instalado; `QA_CHROMIUM_EXECUTABLE` opcional). 11 comprobaciones PASS Chromium móvil y 6 pruebas del generador. Incluye tres resúmenes, validación de vacíos, omisión/persistencia, media real de cinta, Pallof sin kg, cierre de tres sesiones, ausencia de errores y desbordamiento horizontal.
- Revisión visual móvil de Fuerza 2. Safari/iPhone real no ejecutados. `_qa/revision.cjs` conserva la cobertura de la distribución habitual V12; para esta semana ejecutar la batería excepcional.

## V14 — Semana 14–18 diciembre de 2026

- Vuelta a 3 fuerza + 2 cardio. Clave nueva `entreno_v14_semana_2026-12-14`, sin trasladar resultados anteriores.
- Datos cotejados con la rutina suministrada: pruebas press 35 kg, bíceps 12,5 kg, tríceps 17,5 kg, extensión 45 kg y gemelos 25 kg, con sus condiciones. Los anteriores son registros aportados, no objetivos de semanas previas.
- Nuevo tipo `weighttime` para farmer hold: kg por mancuerna y segundos por serie, RIR o esfuerzo en texto, validación, omisión y resumen. Campo antebrazo/muñeca en cierre de viernes. Se reutilizan estilos y componentes existentes.
- Prueba actual: `node _qa/semana14.cjs` con Playwright y `QA_CHROMIUM_EXECUTABLE` cuando sea necesario. 16 PASS Chromium móvil + 6 pruebas del generador. Cinco resúmenes, persistencia/omisión, cierre semanal, campos por lado, Pallof y cálculo de velocidad; farmer hold valida segundos, omite sin comentario y exporta decimal en kg.
- Revisión visual móvil de farmer hold. Safari/iPhone real no ejecutados. Baterías V12/V13 conservadas como referencia histórica, ejecutar la de V14 para esta programación.

## V14.1 — Excepción Fuerza C, 18 diciembre

- Añadida superserie de extensión cuádriceps, curl femoral y gemelos: dos rondas y dos series de cada ejercicio. Insertada antes de brazos.
- Referencia de carga: las dos primeras series de Fuerza B (30/40 kg, 30/35 kg y 15/20 kg respectivamente); no se trasladan las terceras series de prueba.
- Resto de ejercicios de C y otras sesiones sin cambios, comprobados por comparación con V14. Misma clave semanal e identificadores previos para conservar registros. Nuevos identificadores propios para las tres tarjetas.
- Generación comprobada y 16 pruebas Chromium móvil PASS. Safari/iPhone real no ejecutados.

## V15 — Semana 21–27 diciembre de 2026

- Dos sesiones Full Body sin asignación a días fijos, más Sueño y Cierre semanal. Programación, superseries, anteriores y objetivos cotejados con el texto aportado.
- Clave nueva `entreno_v15_semana_2026-12-21`; registros anteriores conservados. Datos de semana nueva vacíos. Sin cardio ni ejercicios adicionales de V14.
- Solo cambian datos y HTML generado; plantilla estable. Full Body 2 usa el cierre con antebrazo/muñeca ya existente. Observaciones libres donde no se especifica escala; cierre mantiene escalas 0–10.
- Batería actual: `node _qa/semana21.cjs` con Playwright y `QA_CHROMIUM_EXECUTABLE` cuando proceda. 10 PASS Chromium móvil: pestañas/series, vacíos, dos resúmenes, omisión y persistencia, cuatro tiempos por lado, farmer hold con kg y segundos, cierre semanal, ausencia de errores y desbordamiento horizontal.
- Generación comprobada. Revisión visual móvil de extensión de cuádriceps. Safari/iPhone real no ejecutados.
