# Gestión del Riesgo

**Proyecto:** Báscula Digital Inteligente con ESP32, Conectividad BLE y Sistema de Recomendaciones por IA
**Equipo:** Juan David García, Juan José Hincapié, Alejandro Luna, Joseph Gabriel Lerma, Sebastián Zácipa
**Fuentes:** `EDT_actualizado.md`, `alcance.md`, `cronograma_actualizado.md`, `Acta de constitución.md` y `EVM_actualizado.md`

> **Nota:** los códigos 1.1 a 5.2 de este documento son las *cuentas de control* (CC-1.1 a CC-5.2) del cronograma, el EVM, el RACI y los riesgos. Su equivalencia con los paquetes de la EDT oficial (`EDT_actualizado.md`) está en la sección 5 de ese documento.

**Resumen:** 16 riesgos en las 5 categorías; 4 en zona roja, 5 en ámbar y 7 en verde. La reserva de contingencia propuesta es **$2,825,600** (88 h).

---

## 1. Identificar (dos pasadas)

### 1.1 Primera pasada: la EDT paquete por paquete

La EDT oficial es `EDT_actualizado.md` (30 paquetes de trabajo). Para recorrerla sin repetir 30 filas, se agrupan en las 10 cuentas de control (CC) del cronograma; entre paréntesis va qué paquetes de la EDT cubre cada una.

| Cuenta de control (paquetes de la EDT) | ¿Qué podría impedir que se termine bien? | Riesgos |
| :--- | :--- | :---: |
| CC-1.1 Prototipo físico (1.2.1 a 1.2.3) | Piezas que no llegan o estructura que se deforma | R12, R05 |
| CC-1.2 Firmware de lectura y calibración (1.3.1 a 1.3.3) | Ruido del sensor, memoria del ESP32, fórmula de parámetros corporales | R01, R04, R09 |
| CC-2.1 Servidor BLE (1.3.4) | Pérdida de paquetes y memoria del ESP32 | R02, R04 |
| CC-2.2 App móvil y receptor BLE (1.4.1) | Pérdida de paquetes, permisos de Android, un solo responsable | R02, R14, R07 |
| CC-3.1 Gestor de perfil y prompts (1.4.2 y 1.5.1) | Criterio de pertinencia poco claro, respuestas inadecuadas | R03, R11 |
| CC-3.2 Cliente API de IA y reportes (1.5.2 a 1.5.4) | API caída o con cuota agotada, alucinaciones | R03, R11, R13 |
| CC-4.1 Base de datos local (1.4.3) | Depende de 2.2, persona sobrecargada | R07, R08 |
| CC-4.2 Interfaz de tendencias (1.4.4) | Depende de 3.2 y 4.1, integración tardía | R15, R08 |
| CC-5.1 Documentación y gestión (1.1.1 a 1.1.7, 1.7.1 y 1.7.3) | Documentos inconsistentes, horas mal registradas | R10, R16, R08 |
| CC-5.2 Pruebas E2E y sustentación (1.6.1 a 1.6.5 y 1.7.2) | Defectos en la última semana, fallas en vivo | R15, R14, R07 |
| Todos | Horas disponibles menores a las planeadas | R06 |

### 1.2 Segunda pasada: supuestos convertidos en riesgos

| Supuesto | Fuente | Riesgos |
| :--- | :--- | :---: |
| Acceso continuo a los componentes de hardware | Acta, suposición 1 | R12 |
| El enlace BLE será estable en el entorno de pruebas | Acta, suposición 2 | R02, R14 |
| La API de IA estará disponible y con baja latencia | Acta, suposición 3 | R13, R03 |
| Cada desarrollador dedica 15 a 20 h semanales | Acta, suposición 4 | R06 |
| 6 horas útiles por día y 1 persona por tarea | `cronograma_actualizado.md` | R06, R07, R08 |
| Los documentos de gestión son consistentes entre sí | Todos | R10 |

---

## 2. Enunciar (debido a / podría ocurrir / lo que provocaría)

| ID | Categoría | Riesgo |
| :---: | :---: | :--- |
| **R01** | Técnico | **Debido a** que el módulo HX711 y las celdas de carga son sensibles al ruido eléctrico y a la temperatura (riesgo 1 del Acta), **podría ocurrir** que la calibración no logre un error menor al 1 % con masas patrón, **lo que provocaría** lecturas de peso erróneas y retrabajo del firmware de lectura y calibración (1.2). |
| **R02** | Técnico | **Debido a** que la app ya perdió paquetes al conectarse con el ESP32 en la semana 5 y que el enlace BLE depende del tamaño del paquete y de la distancia (riesgo 2 del Acta), **podría ocurrir** que la conexión se caiga o pierda datos, **lo que provocaría** no cumplir la entrega en menos de 2 s, bloquear 3.1 y 4.1 y retrasar la ruta crítica. |
| **R03** | Técnico | **Debido a** que el modelo de lenguaje genera texto libre sin validación clínica (riesgo 3 del Acta), **podría ocurrir** que el reporte incluya recomendaciones de hidratación o nutrición inadecuadas, **lo que provocaría** perder credibilidad ante los nutricionistas y rehacer los prompts (3.1). |
| **R04** | Técnico | **Debido a** que el ESP32 tiene RAM y Flash limitadas y correrá filtrado, estimación y servidor BLE al mismo tiempo (riesgo 5 del Acta), **podría ocurrir** que se desborde la memoria o el equipo se reinicie, **lo que provocaría** fallas durante el uso sostenido y retrabajo del firmware (1.2 y 2.1). |
| **R05** | Técnico | **Debido a** que la estructura de acrílico o impresión 3D debe repartir la carga entre 4 celdas sin ensayos previos de alineación, **podría ocurrir** que la carga quede desigual o la estructura se deforme, **lo que provocaría** descalibrar la báscula y rehacer parte del ensamble (1.1). |
| **R06** | Personas | **Debido a** que el cronograma supone 6 horas útiles por día (hasta 30 h por semana) y el Acta supone solo 15 a 20 h semanales por integrante (suposición 4), **podría ocurrir** que los paquetes de la ruta crítica tarden más de lo planeado, **lo que provocaría** pasarnos de las 10 semanas y gastar horas extra para recuperar el atraso. |
| **R07** | Personas | **Debido a** que cada paquete de la ruta crítica tiene un único responsable y ningún suplente (una sola 'A' en el RACI), **podría ocurrir** que una enfermedad o un cruce con parciales deje a esa persona una semana sin trabajar, **lo que provocaría** detener la cadena 1.1 → 5.2, que tiene holgura 0, y mover la entrega final. |
| **R08** | Personas | **Debido a** que el cronograma asigna 14 días de trabajo a Juan David García y solo 5 a Joseph Gabriel Lerma, **podría ocurrir** que unos se sobrecarguen mientras otros quedan libres, **lo que provocaría** atrasos en 3.1, 3.2 y 5.1 y un reparto injusto del trabajo. |
| **R09** | Requisitos | **Debido a** que una celda de carga solo mide peso y el % de grasa y de líquidos exige datos adicionales (edad, sexo, estatura) y una fórmula validada, **podría ocurrir** que el profesor o los nutricionistas no acepten la estimación de parámetros corporales, **lo que provocaría** reformular el firmware (1.2) o presentar valores con baja precisión. |
| **R10** | Requisitos | **Debido a** que los documentos usan líneas base distintas (EDT de 5 entregables en alcance.md y de 7 en EDT_actualizado.md; hitos del Acta en las semanas 2, 4, 6, 8 y 10 contra los días 12, 23, 33 y 40 del cronograma), **podría ocurrir** que el evaluador revise contra una línea base diferente a la del equipo, **lo que provocaría** perder puntos y rehacer documentos (5.1). |
| **R11** | Requisitos | **Debido a** que el objetivo O3 pide recomendaciones 'comprensibles' y 'adaptadas' sin un criterio medible de pertinencia, **podría ocurrir** que haya desacuerdo sobre si el reporte de IA (3.2) está terminado, **lo que provocaría** no ganar el valor del paquete (regla 0/100) y retrabajar los prompts. |
| **R12** | Externo | **Debido a** que los componentes (ESP32, 4 celdas, HX711) dependen de un proveedor y de su envío (riesgo 4 del Acta), **podría ocurrir** que una pieza llegue tarde o dañada, **lo que provocaría** bloquear 1.1, que abre la ruta crítica, y atrasar todo el proyecto. |
| **R13** | Externo | **Debido a** que el reporte depende de una API de IA externa con cuota y límites de uso (suposición 3 del Acta), **podría ocurrir** que la API se caiga o se agote la cuota, **lo que provocaría** no poder demostrar el reporte de IA (3.2) en la sustentación. |
| **R14** | Externo | **Debido a** que BLE en Android exige permisos que cambian entre versiones y marcas de celular, **podría ocurrir** que la app funcione en un celular y falle en el de la sustentación, **lo que provocaría** fallas en vivo ante el evaluador (5.2). |
| **R15** | Proceso | **Debido a** que el cronograma deja la prueba integrada (5.2) para los días 37 a 40 y no hay integración continua, **podría ocurrir** que los defectos entre hardware, BLE, app e IA aparezcan en la última semana, **lo que provocaría** retrabajo sin holgura y riesgo para la sustentación. |
| **R16** | Proceso | **Debido a** que las horas reales (AC) se registran a mano al final de la semana, **podría ocurrir** que se olviden horas, **lo que provocaría** un CPI engañosamente bueno y decisiones de costo equivocadas. |

**Descartados por no poder escribirse así (eran miedos, no riesgos):** "que el profesor sea muy exigente" (no tiene causa verificable), "que el proyecto salga mal" (no tiene evento concreto) y "que a alguien no le guste la báscula" (no afecta al proyecto).

**Cobertura por categoría:** Técnico 5, Personas 3, Requisitos 3, Externo 3, Proceso 2.

---

## 3. Analizar (probabilidad, impacto y matriz)

**Escalas.** Probabilidad: 1 = 10 %, 2 = 30 %, 3 = 50 %, 4 = 70 %, 5 = 90 %. Impacto en horas de trabajo adicional (retrabajo, espera o recuperación): 1 = menos de 5 h, 2 = 5 a 10 h, 3 = 11 a 20 h, 4 = 21 a 40 h, 5 = más de 40 h. Severidad = P × I. Zonas: 🟢 verde de 1 a 6, 🟡 ámbar de 7 a 14, 🔴 rojo de 15 o más.

| ID | Categoría | Prob. (1–5) | Impacto (1–5) | Impacto en horas | Severidad (P × I) | Zona |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **R01** | Técnico | 2 | 4 | 24 h | **8** | 🟡 Ámbar |
| **R02** | Técnico | 4 | 4 | 30 h | **16** | 🔴 Rojo |
| **R03** | Técnico | 3 | 3 | 12 h | **9** | 🟡 Ámbar |
| **R04** | Técnico | 1 | 4 | 24 h | **4** | 🟢 Verde |
| **R05** | Técnico | 2 | 3 | 12 h | **6** | 🟢 Verde |
| **R06** | Personas | 4 | 5 | 60 h | **20** | 🔴 Rojo |
| **R07** | Personas | 3 | 5 | 42 h | **15** | 🔴 Rojo |
| **R08** | Personas | 2 | 2 | 10 h | **4** | 🟢 Verde |
| **R09** | Requisitos | 4 | 3 | 12 h | **12** | 🟡 Ámbar |
| **R10** | Requisitos | 3 | 2 | 8 h | **6** | 🟢 Verde |
| **R11** | Requisitos | 2 | 2 | 8 h | **4** | 🟢 Verde |
| **R12** | Externo | 2 | 4 | 24 h | **8** | 🟡 Ámbar |
| **R13** | Externo | 2 | 3 | 12 h | **6** | 🟢 Verde |
| **R14** | Externo | 3 | 3 | 12 h | **9** | 🟡 Ámbar |
| **R15** | Proceso | 3 | 5 | 45 h | **15** | 🔴 Rojo |
| **R16** | Proceso | 3 | 2 | 6 h | **6** | 🟢 Verde |

### Matriz de probabilidad e impacto

| Prob. \ Impacto | 1 (<5 h) | 2 (5–10 h) | 3 (11–20 h) | 4 (21–40 h) | 5 (>40 h) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **5** (90 %) | 🟢 · | 🟡 · | 🔴 · | 🔴 · | 🔴 · |
| **4** (70 %) | 🟢 · | 🟡 · | 🟡 R09 | 🔴 R02 | 🔴 R06 |
| **3** (50 %) | 🟢 · | 🟢 R10, R16 | 🟡 R03, R14 | 🟡 · | 🔴 R07, R15 |
| **2** (30 %) | 🟢 · | 🟢 R08, R11 | 🟢 R05, R13 | 🟡 R01, R12 | 🟡 · |
| **1** (10 %) | 🟢 · | 🟢 · | 🟢 · | 🟢 R04 | 🟢 · |

---

## 4. Cuantificar los rojos

Costo del impacto = horas × $32,000 (tarifa del `EVM_actualizado.md`). Costo esperado = probabilidad × costo. La mitigación solo se justifica si el costo esperado con mitigación **más** lo que cuesta mitigar es menor que el costo esperado sin ella.

| Riesgo | Prob. | Costo del impacto | Esperado SIN mitigación | Costo de mitigar | Residual CON mitigación | Total CON mitigación | Ahorro | Decisión |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **R02** | 70 % | 30 h = $960,000 | **$672,000** | 8 h = $256,000 | 30 % × 20 h = $192,000 | **$448,000** | $224,000 | Mitigar |
| **R06** | 70 % | 60 h = $1,920,000 | **$1,344,000** | 6 h = $192,000 | 30 % × 40 h = $384,000 | **$576,000** | $768,000 | Mitigar |
| **R07** | 50 % | 42 h = $1,344,000 | **$672,000** | 10 h = $320,000 | 30 % × 20 h = $192,000 | **$512,000** | $160,000 | Mitigar |
| **R15** | 50 % | 45 h = $1,440,000 | **$720,000** | 10 h = $320,000 | 30 % × 25 h = $240,000 | **$560,000** | $160,000 | Mitigar |

**Decisión con el número:** los cuatro rojos se mitigan, porque en todos el total con mitigación es menor que el costo esperado sin ella. El mayor ahorro es R06 (horas disponibles): $768,000.

### Reserva de contingencia

Se acepta el resto de los riesgos y el residual de los rojos mitigados. La reserva es la suma de sus costos esperados:

| ID | Zona | Costo esperado (P × costo) | Tratamiento |
| :---: | :---: | :---: | :--- |
| R01 | 🟡 | 30 % × 24 h × $32,000 = $230,400 | Aceptado |
| R03 | 🟡 | 50 % × 12 h × $32,000 = $192,000 | Aceptado |
| R04 | 🟢 | 10 % × 24 h × $32,000 = $76,800 | Aceptado |
| R05 | 🟢 | 30 % × 12 h × $32,000 = $115,200 | Aceptado |
| R08 | 🟢 | 30 % × 10 h × $32,000 = $96,000 | Aceptado |
| R09 | 🟡 | 70 % × 12 h × $32,000 = $268,800 | Aceptado |
| R10 | 🟢 | 50 % × 8 h × $32,000 = $128,000 | Aceptado |
| R11 | 🟢 | 30 % × 8 h × $32,000 = $76,800 | Aceptado |
| R12 | 🟡 | 30 % × 24 h × $32,000 = $230,400 | Aceptado |
| R13 | 🟢 | 30 % × 12 h × $32,000 = $115,200 | Aceptado |
| R14 | 🟡 | 50 % × 12 h × $32,000 = $192,000 | Aceptado |
| R16 | 🟢 | 50 % × 6 h × $32,000 = $96,000 | Aceptado |

| | | | |
| :---: | :---: | :---: | :---: |
| **Subtotal riesgos aceptados** | | | **$1,817,600** |
| **Residual de los 4 rojos mitigados** | | | **$1,008,000** |
| **Reserva de contingencia** | | | **$2,825,600** (88 h) |

El BAC solo trae un margen de $696,000 sobre las horas y las compras (282 h × $32,000 + $280,000), así que la reserva no cabe completa en el presupuesto. La diferencia se cubre con las semanas 9 y 10 de holgura de calendario y priorizando las mitigaciones de los rojos.

---

## 5. Responder (estrategia, acción, responsable y disparador)

**Mitigar:** se ejecuta la acción desde ya para bajar probabilidad o impacto. **Aceptar:** no se gasta esfuerzo ahora; se vigila el disparador y, si se activa, se ejecuta la acción.

| ID | Zona | Estrategia | Acción concreta | Responsable | Disparador |
| :---: | :---: | :---: | :--- | :--- | :--- |
| **R06** | 🔴 | Mitigar | Declarar cada lunes las horas disponibles de la semana, recalcular las duraciones del cronograma con esas horas y asignar a Joseph las partes de 1.2 y 5.1 donde el RACI lo marca como 'R'. | Juan David García | Un integrante declara menos de 15 h para la semana, o SPI menor a 0.90 en un corte. |
| **R02** | 🔴 | Mitigar | Probar el enlace con un celular real desde la semana 3, enviar cada medición con número de secuencia y confirmación, y programar la reconexión automática. | Alejandro Luna Hoyos | Más de 2 mediciones perdidas en una prueba de 100, o 2 desconexiones en una misma prueba. |
| **R07** | 🔴 | Mitigar | Nombrar como suplente de cada paquete crítico al integrante con 'R' en el RACI y escribir una nota de relevo de una página cada viernes. | Alejandro Luna Hoyos | Un integrante avisa una ausencia de más de 2 días hábiles, o pasan 3 días hábiles sin avance registrado en su paquete. |
| **R15** | 🔴 | Mitigar | Configurar GitHub Actions para compilar app y firmware en cada integración y ejecutar cada viernes una prueba de humo completa (pesar, enviar por BLE, ver en la app y generar el reporte). | Alejandro Luna Hoyos | La prueba de humo del viernes falla, o pasan 5 días hábiles sin integrar a la rama principal. |
| **R09** | 🟡 | Aceptar | Presentar al profesor la fórmula con su fuente y marcar los valores como estimaciones en la app. | Juan José Hincapié | El profesor o el nutricionista consultado rechaza la fórmula o pide una medición real. |
| **R03** | 🟡 | Aceptar | Agregar a todo reporte el aviso de que no sustituye un diagnóstico médico y validar la respuesta contra rangos de agua diaria antes de mostrarla. | Juan David García | 1 de 10 respuestas de prueba sin el aviso o con una recomendación fuera de rango. |
| **R14** | 🟡 | Aceptar | Probar la app en un segundo celular de otra marca y ajustar los permisos BLE. | Juan José Hincapié | La app no conecta en uno de los dos celulares de prueba. |
| **R01** | 🟡 | Aceptar | Recalibrar con 3 masas patrón, promediar 10 lecturas y aplicar un filtro de mediana. | Sebastián Zácipa | Error > 1 % en dos mediciones seguidas con la misma masa patrón, o lectura que no se estabiliza en 3 s. |
| **R12** | 🟡 | Aceptar | Pedir un repuesto de la pieza dañada el mismo día y avanzar con la simulación del circuito. | Joseph Gabriel Lerma | Un pedido sin entrega al tercer día hábil, o una pieza que no enciende al probarla. |
| **R05** | 🟢 | Aceptar | Pesar la misma masa en 5 posiciones de la plataforma y reforzar los apoyos de las celdas. | Joseph Gabriel Lerma | La misma masa da lecturas que difieren más de 1 % según la posición. |
| **R10** | 🟢 | Aceptar | Unificar EDT, hitos y horas en un solo documento fuente y corregir los demás. | Juan David García | El profesor devuelve un entregable señalando una inconsistencia entre documentos. |
| **R13** | 🟢 | Aceptar | Cambiar al segundo proveedor configurado (Gemini u Ollama local) y mostrar un reporte guardado. | Juan David García | 2 fallos de la API en 10 llamadas, o uso de la cuota mayor al 80 %. |
| **R16** | 🟢 | Aceptar | Registrar las horas el mismo día en una hoja compartida y revisarlas cada viernes. | Juan David García | Un integrante con 0 h registradas en una semana con tareas asignadas. |
| **R04** | 🟢 | Aceptar | Medir la memoria libre en una prueba de 30 minutos y recortar buffers si baja del umbral. | Sebastián Zácipa | Reinicio espontáneo del ESP32 o menos de 20 KB de memoria libre en la prueba de 30 minutos. |
| **R08** | 🟢 | Aceptar | Reasignar a Joseph las tareas con 'R' en 5.1 y 5.2 cuando otro integrante supere su carga. | Juan David García | Un integrante con más de 20 h asignadas en una semana mientras otro tiene menos de 5. |
| **R11** | 🟢 | Aceptar | Acordar con el profesor una lista de 5 puntos para dar por bueno el reporte de IA. | Juan José Hincapié | El profesor no acepta el reporte de IA en la primera revisión. |

**Seguimiento:** cada viernes, durante la prueba de humo, Alejandro Luna revisa los disparadores de la tabla y Juan David García actualiza este registro y el semáforo del `Seguimiento_EVM.md`.
