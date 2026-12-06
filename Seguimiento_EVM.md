# Seguimiento semanal con EVM

**Proyecto:** Báscula Digital Inteligente con ESP32, Conectividad BLE y Sistema de Recomendaciones por IA
**Equipo:** Juan David García, Juan José Hincapié, Alejandro Luna, Joseph Gabriel Lerma, Sebastián Zácipa
**Corte vigente:** semana 7. **Unidades:** pesos colombianos (COP). Las horas se valoran a $32,000 y las compras físicas se suman al AC.

> **Nota:** los códigos 1.1 a 5.2 de este documento son las *cuentas de control* (CC-1.1 a CC-5.2) del cronograma, el EVM, el RACI y los riesgos. Su equivalencia con los paquetes de la EDT oficial (`EDT_actualizado.md`) está en la sección 5 de ese documento.

---

## 7.1 Línea base

**Mi BAC = $10,000,000 COP.** Es el presupuesto total aprobado: 282 h × $32,000 más $280,000 de componentes y un margen de contingencia, redondeado a $10,000,000 (ver `EVM_actualizado.md`).

Para poder aplicar la regla 0/100 sin crédito parcial, los paquetes grandes 1.1, 5.1 y 5.2 se dividen en dos entregables cada uno (a y b), y cada uno se acepta por separado con su propio criterio. Los porcentajes salen de `alcance.md`.

| Entregable | Descripción breve y criterio de aceptación | % del BAC | BAC parcial |
| :---: | :--- | :---: | :---: |
| **1.1a** | Materiales comprados y probados (ESP32 enciende, HX711 entrega señal) | 5 % | $500,000 |
| **1.1b** | Circuito ensamblado: la estructura sostiene la carga y da 10 mediciones estables seguidas | 5 % | $500,000 |
| **1.2** | Firmware de lectura y calibración (error < 1 %, estable en < 3 s) | 15 % | $1,500,000 |
| **2.1** | Servidor BLE en el ESP32 (paquetes a la app en < 2 s) | 10 % | $1,000,000 |
| **2.2** | App móvil y receptor BLE sin pérdidas de conexión | 15 % | $1,500,000 |
| **3.1** | Gestor de perfil y prompts de salud | 8 % | $800,000 |
| **3.2** | Cliente API de IA y reportes en < 5 s | 12 % | $1,200,000 |
| **4.1** | Base de datos local de mediciones (modo offline) | 7 % | $700,000 |
| **4.2** | Interfaz gráfica de tendencias y registros | 8 % | $800,000 |
| **5.1a** | Documentos de gestión base en la rama principal (Acta, EDT, RACI, cronograma) | 4 % | $400,000 |
| **5.1b** | Seguimiento EVM, riesgos, calidad y cierre en la rama principal | 4 % | $400,000 |
| **5.2a** | Pruebas end-to-end (peso, BLE, app, reporte de IA) sin fallas | 4 % | $400,000 |
| **5.2b** | Sustentación final y cierre | 3 % | $300,000 |
| **TOTAL** | | **100 %** | **$10,000,000** |

### Cronograma

| Entregable | Semana inicio | Semana fin (PV) | Semana de aceptación (EV) |
| :---: | :---: | :---: | :---: |
| 1.1a | 1 | 1 | 1 |
| 1.1b | 1 | 2 | 2 |
| 1.2 | 2 | 3 | 3 |
| 2.1 | 3 | 4 | 4 |
| 2.2 | 4 | 5 | 6 |
| 3.1 | 5 | 6 | 6 |
| 3.2 | 6 | 7 | 7 |
| 4.1 | 5 | 6 | 7 |
| 4.2 | 7 | 8 | Pendiente |
| 5.1a | 1 | 5 | 5 |
| 5.1b | 5 | 7 | Pendiente |
| 5.2a | 8 | 9 | Pendiente |
| 5.2b | 10 | 10 | Pendiente |

---

## 7.2 Tabla de la Curva S

| Semana | PV planif. (sem.) | PV acumulado | EV real (sem.) | EV acumulado | AC real (sem.) | AC acumulado |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 0 | $0 | $0 | $0 | $0 | $0 | $0 |
| 1 | $500,000 | $500,000 | $500,000 | $500,000 | $480,000 | $480,000 |
| 2 | $500,000 | $1,000,000 | $500,000 | $1,000,000 | $540,000 | $1,020,000 |
| 3 | $1,500,000 | $2,500,000 | $1,500,000 | $2,500,000 | $1,580,000 | $2,600,000 |
| 4 | $1,000,000 | $3,500,000 | $1,000,000 | $3,500,000 | $1,100,000 | $3,700,000 |
| 5 | $1,900,000 | $5,400,000 | $400,000 | $3,900,000 | $1,750,000 | $5,450,000 |
| 6 | $1,500,000 | $6,900,000 | $2,300,000 | $6,200,000 | $1,650,000 | $7,100,000 |
| 7 | $1,600,000 | $8,500,000 | $1,900,000 | $8,100,000 | $1,700,000 | $8,800,000 |
| 8 | $800,000 | $9,300,000 | — | — | — | — |
| 9 | $400,000 | $9,700,000 | — | — | — | — |
| 10 | $300,000 | $10,000,000 | — | — | — | — |

Los valores PV vienen del plan y están completos hasta la semana 10. EV y AC se llenan al final de cada semana; las semanas 8 a 10 todavía no tienen datos reales.

![Curva S con PV, EV y AC acumulados](curva_s.png)

**Interpretación.** Hasta la semana 4 las tres líneas van juntas: el avance coincide con el plan y el AC queda apenas por encima. En la semana 5 el EV se separa del PV porque la app (2.2) no se pudo aceptar. En las semanas 6 y 7 el EV sube con fuerza y se acerca al PV, pero sigue por debajo: en la semana 7 faltan $400,000 de valor (la documentación 5.1b). El AC queda por encima del EV todo el tiempo, y esa brecha de $700,000 es el costo del retrabajo del BLE. Las tres líneas no se vuelven a juntar mientras no se acepte 5.1b y no se frene el gasto.

---

## 7.3 Tabla de seguimiento semanal

Cifras en millones de COP. Semáforo: 🟢 si el índice es ≥ 0.95, 🟡 de 0.90 a 0.949 y 🔴 si es menor a 0.90. SV y CV toman el color de SPI y CPI. TCPI: 🟢 ≤ 1.05, 🟡 hasta 1.20, 🔴 mayor a 1.20.

| Indicador | Fórmula | Sem. 1 | Sem. 2 | Sem. 3 | Sem. 4 | Sem. 5 | Sem. 6 | Sem. 7 |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **BAC (fijo)** | Presupuesto total aprobado | 10.000 | 10.000 | 10.000 | 10.000 | 10.000 | 10.000 | 10.000 |
| **PV** | % plan × BAC | 0.500 | 1.000 | 2.500 | 3.500 | 5.400 | 6.900 | 8.500 |
| **EV** | % real aceptado × BAC (0/100) | 0.500 | 1.000 | 2.500 | 3.500 | 3.900 | 6.200 | 8.100 |
| **AC** | Costo real hasta hoy | 0.480 | 1.020 | 2.600 | 3.700 | 5.450 | 7.100 | 8.800 |
| **SV** | EV − PV | 0.000 🟢 | 0.000 🟢 | 0.000 🟢 | 0.000 🟢 | -1.500 🔴 | -0.700 🔴 | -0.400 🟢 |
| **CV** | EV − AC | 0.020 🟢 | -0.020 🟢 | -0.100 🟢 | -0.200 🟡 | -1.550 🔴 | -0.900 🔴 | -0.700 🟡 |
| **SPI** | EV / PV | 1.000 🟢 | 1.000 🟢 | 1.000 🟢 | 1.000 🟢 | 0.722 🔴 | 0.899 🔴 | 0.953 🟢 |
| **CPI** | EV / AC | 1.042 🟢 | 0.980 🟢 | 0.962 🟢 | 0.946 🟡 | 0.716 🔴 | 0.873 🔴 | 0.920 🟡 |
| **EAC** | BAC / CPI | 9.600 | 10.200 | 10.400 | 10.571 | 13.974 | 11.452 | 10.864 |
| **ETC** | EAC − AC | 9.120 | 9.180 | 7.800 | 6.871 | 8.524 | 4.352 | 2.064 |
| **VAC** | BAC − EAC | 0.400 | -0.200 | -0.400 | -0.571 | -3.974 | -1.452 | -0.864 |
| **TCPI** | (BAC − EV) / (BAC − AC) | 0.998 🟢 | 1.002 🟢 | 1.014 🟢 | 1.032 🟢 | 1.341 🔴 | 1.310 🔴 | 1.583 🔴 |

### Cálculo explícito de los cortes de las semanas 5, 6 y 7

#### Corte de la semana 5
| Indicador | Fórmula | Cálculo | Resultado | Semáforo |
| :--- | :--- | :--- | :---: | :---: |
| **PV** | % plan × BAC | 54 % × 10,000,000 | **5,400,000** |  |
| **EV** | Entregables aceptados (0/100) × BAC | 39 % × 10,000,000 | **3,900,000** |  |
| **AC** | Costo real hasta hoy | suma de lo gastado hasta la semana 5 | **5,450,000** |  |
| **SV** | EV − PV | 3,900,000 − 5,400,000 | **-1,500,000** | 🔴 |
| **CV** | EV − AC | 3,900,000 − 5,450,000 | **-1,550,000** | 🔴 |
| **SPI** | EV / PV | 3,900,000 / 5,400,000 | **0.722** | 🔴 |
| **CPI** | EV / AC | 3,900,000 / 5,450,000 | **0.716** | 🔴 |
| **EAC** | BAC / CPI | 10,000,000 / 0.716 | **13,974,359** |  |
| **ETC** | EAC − AC | 13,974,359 − 5,450,000 | **8,524,359** |  |
| **VAC** | BAC − EAC | 10,000,000 − 13,974,359 | **-3,974,359** |  |
| **TCPI** | (BAC − EV) / (BAC − AC) | (10,000,000 − 3,900,000) / (10,000,000 − 5,450,000) | **1.341** | 🔴 |

#### Corte de la semana 6
| Indicador | Fórmula | Cálculo | Resultado | Semáforo |
| :--- | :--- | :--- | :---: | :---: |
| **PV** | % plan × BAC | 69 % × 10,000,000 | **6,900,000** |  |
| **EV** | Entregables aceptados (0/100) × BAC | 62 % × 10,000,000 | **6,200,000** |  |
| **AC** | Costo real hasta hoy | suma de lo gastado hasta la semana 6 | **7,100,000** |  |
| **SV** | EV − PV | 6,200,000 − 6,900,000 | **-700,000** | 🔴 |
| **CV** | EV − AC | 6,200,000 − 7,100,000 | **-900,000** | 🔴 |
| **SPI** | EV / PV | 6,200,000 / 6,900,000 | **0.899** | 🔴 |
| **CPI** | EV / AC | 6,200,000 / 7,100,000 | **0.873** | 🔴 |
| **EAC** | BAC / CPI | 10,000,000 / 0.873 | **11,451,613** |  |
| **ETC** | EAC − AC | 11,451,613 − 7,100,000 | **4,351,613** |  |
| **VAC** | BAC − EAC | 10,000,000 − 11,451,613 | **-1,451,613** |  |
| **TCPI** | (BAC − EV) / (BAC − AC) | (10,000,000 − 6,200,000) / (10,000,000 − 7,100,000) | **1.310** | 🔴 |

#### Corte de la semana 7
| Indicador | Fórmula | Cálculo | Resultado | Semáforo |
| :--- | :--- | :--- | :---: | :---: |
| **PV** | % plan × BAC | 85 % × 10,000,000 | **8,500,000** |  |
| **EV** | Entregables aceptados (0/100) × BAC | 81 % × 10,000,000 | **8,100,000** |  |
| **AC** | Costo real hasta hoy | suma de lo gastado hasta la semana 7 | **8,800,000** |  |
| **SV** | EV − PV | 8,100,000 − 8,500,000 | **-400,000** | 🟢 |
| **CV** | EV − AC | 8,100,000 − 8,800,000 | **-700,000** | 🟡 |
| **SPI** | EV / PV | 8,100,000 / 8,500,000 | **0.953** | 🟢 |
| **CPI** | EV / AC | 8,100,000 / 8,800,000 | **0.920** | 🟡 |
| **EAC** | BAC / CPI | 10,000,000 / 0.920 | **10,864,198** |  |
| **ETC** | EAC − AC | 10,864,198 − 8,800,000 | **2,064,198** |  |
| **VAC** | BAC − EAC | 10,000,000 − 10,864,198 | **-864,198** |  |
| **TCPI** | (BAC − EV) / (BAC − AC) | (10,000,000 − 8,100,000) / (10,000,000 − 8,800,000) | **1.583** | 🔴 |

---

## 7.4 Reglas de validez

- ✅ **BAC fijo:** $10,000,000; no cambia porque no hubo cambio formal de alcance.
- ✅ **PV:** es el % del plan que debía estar aceptado a esa semana, tomado de la tabla de cronograma.
- ✅ **EV con 0/100:** solo sube cuando un entregable cumple su criterio de aceptación y se acepta. En la semana 5 la app (2.2) no sumó nada por perder paquetes.
- ✅ **AC:** es lo realmente gastado (horas × $32,000 más compras), no lo planeado.
- ✅ **Unidades:** PV, EV y AC están todos en pesos COP.

---

## 7.5 Análisis de desviaciones por semana

| Semana | SPI | CPI | Causa concreta | Acción correctiva |
| :---: | :---: | :---: | :--- | :--- |
| 1 | 1.000 🟢 | 1.042 🟢 | Sin desviación. La compra de materiales costó $480,000 contra $500,000 ganados. | No requiere acción. |
| 2 | 1.000 🟢 | 0.980 🟢 | Sin desviación relevante. El ensamble costó $40,000 más (AC $540,000 contra EV $500,000). | No requiere acción. |
| 3 | 1.000 🟢 | 0.962 🟢 | La calibración del firmware (1.2) costó $80,000 más de lo ganado (AC $1,580,000 contra EV $1,500,000). | No requiere acción; Joseph registra las horas por paquete. |
| 4 | 1.000 🟢 | 0.946 🟡 | El servidor BLE (2.1) costó $100,000 más de lo ganado (AC $1,100,000 contra EV $1,000,000). CPI en ámbar. | Alejandro Luna adelanta la prueba de enlace con un celular real a la semana 5. |
| 5 | 0.722 🔴 | 0.716 🔴 | La app (2.2, $1,500,000) perdía paquetes al conectarse con el ESP32 y no cumplía 'sin pérdidas de conexión', así que su EV fue 0. Se gastaron $1,750,000 y solo se ganaron $400,000 (5.1a). | Alejandro Luna y Juan José Hincapié depuran el enlace con número de secuencia por paquete y reconexión automática; meta: 100 mediciones sin pérdida antes del viernes de la semana 6. |
| 6 | 0.899 🔴 | 0.873 🔴 | Se aceptaron 2.2 y 3.1 (+$2,300,000), pero 4.1 ($700,000, planeada para la semana 6) pasó a la 7, por eso SV = −$700,000. El retrabajo del BLE dejó el AC $900,000 por encima del EV. | Juan José Hincapié empieza 4.1 en paralelo con la aceptación final de 2.2, y Juan David García registra por separado las horas de retrabajo del BLE. |
| 7 | 0.953 🟢 | 0.920 🟡 | SV = −$400,000 corresponde a 5.1b (documentación de cierre) sin aceptar. CV = −$700,000 viene del retrabajo del BLE de las semanas 5 y 6 y ya no crece. | Joseph Gabriel Lerma asume la documentación 5.1b (tiene 'R' en el RACI) y se evitan horas extra en 4.2 y 5.2. CPI en ámbar (0.92). |

### Preguntas del reporte de la semana 7

- **¿Cuál es el SPI?** 0.953 🟢. Estamos casi en el plan; el atraso son los $400,000 de 5.1b.
- **¿Cuál es el CPI? ¿Estoy gastando bien?** 0.920 🟡. Cada peso gastado rinde 92 centavos de valor aceptado.
- **¿Qué causó el sobrecosto?** El retrabajo del enlace BLE de las semanas 5 y 6.
- **¿Cuál es el EAC? ¿Es aceptable?** $10,860,000, un 8.6 % sobre el BAC. Es aceptable si no sigue creciendo, porque en lo técnico ya vamos al día.
- **¿Qué acción voy a tomar?** Reasignar: 5.1b pasa a Joseph y se evitan horas extra en 4.2 y 5.2. Si el CPI baja de 0.90, se reduce el alcance de 4.2 a una gráfica de línea y la lista de historial.

---

## Reporte ejecutivo final

### Evolución de SPI y CPI

| Semana | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **SPI** | 1.00 🟢 | 1.00 🟢 | 1.00 🟢 | 1.00 🟢 | 0.72 🔴 | 0.90 🔴 | 0.95 🟢 |
| **CPI** | 1.04 🟢 | 0.98 🟢 | 0.96 🟢 | 0.95 🟡 | 0.72 🔴 | 0.87 🔴 | 0.92 🟡 |

![SPI y CPI por semana](indices_spi_cpi.png)

### EAC contra BAC (corte de la semana 7)

| Indicador | Valor |
| :--- | :---: |
| BAC | $10,000,000 |
| EAC = BAC / CPI | **$10,860,000** |
| EAC alternativo = AC + (BAC − EV) | $10,700,000 |
| VAC = BAC − EAC | $-860,000 |
| ETC = EAC − AC | $2,060,000 |
| TCPI | 1.58 |

El costo final proyectado queda entre $10,700,000 y $10,860,000, es decir, de 7 % a 8.6 % por encima del BAC.

### Lecciones aprendidas

1. **Probar el BLE con un celular real desde el inicio.** El único bache serio (semana 5) fue la app perdiendo paquetes; costó $900,000 de sobrecosto.
2. **La regla 0/100 evita engañarse.** Aceptar "casi listo" habría ocultado el atraso de la semana 5.
3. **Dividir los paquetes grandes.** Con 1.1, 5.1 y 5.2 en dos entregables se mide el avance real sin dar crédito parcial.
4. **Estimar con las horas realmente disponibles.** El cronograma usa 6 h por día y el Acta supone 15 a 20 h semanales; esa diferencia es un riesgo permanente.
5. **Registrar las horas el mismo día.** El CPI solo sirve si el AC está completo.
6. **Dejar las semanas 9 y 10 como holgura** permitió absorber el retrabajo sin mover la entrega.
