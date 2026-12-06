# Codelab: Gestión del Valor Ganado (EVM) y Curva S

**Proyecto:** Báscula Digital Inteligente con ESP32, Conectividad BLE y Sistema de Recomendaciones por IA  
**Materia:** Gestión de Proyectos / Proyecto Integrador — Universidad del Valle  
**Equipo:** Juan David García Arroyave, Juan José Hincapié Tascón, Alejandro Luna Hoyos, Joseph Gabriel Lerma Delgado, Sebastián Zácipa  
**Duración:** 10 semanas del Acta. La ruta crítica del cronograma suma 40 días hábiles (8 semanas a 5 días por semana); las semanas 9 y 10 se usan para las pruebas finales y la sustentación (5.2)  
**Presupuesto total (BAC):** $10,000,000 COP  

> **Nota:** los códigos 1.1 a 5.2 de este documento son las *cuentas de control* (CC-1.1 a CC-5.2) del cronograma, el EVM, el RACI y los riesgos. Su equivalencia con los paquetes de la EDT oficial (`EDT_actualizado.md`) está en la sección 5 de ese documento.

---

## 1. Paso 1 — Nuestro Presupuesto Base (BAC) y Pesos de la EDT

Para poder medir el avance real del proyecto usando EVM, primero necesitamos fijar el **BAC (Budget at Completion)**: el presupuesto total planificado. 

En nuestro caso, el cronograma suma **282 horas de esfuerzo** repartidas entre los 5 integrantes. Si valoramos esas horas a una tarifa estándar de trabajo estudiantil/junior de ~$32,000 COP/hora, más los componentes físicos que compramos (ESP32, módulo HX711, 4 celdas de carga, acrílico y cables por ~$280,000 COP) y un margen de contingencia, redondeamos el proyecto en **$10,000,000 COP**. Esto además nos facilita mucho las cuentas: **cada 1% del proyecto equivale exactamente a $100,000 COP**.

Tomando los paquetes de trabajo de nuestra EDT y los porcentajes que definimos en el documento de alcance, el presupuesto queda distribuido así:

| Código | Entregable (EDT) | Responsable | Peso (%) | Presupuesto asignado |
| :---: | :--- | :--- | :---: | :---: |
| **1.1** | Prototipo Físico y Ensamblado de Hardware | Joseph Gabriel Lerma | 10 % | $1,000,000 COP |
| **1.2** | Firmware ESP32 de Lectura y Calibración | Sebastián Zácipa | 15 % | $1,500,000 COP |
| **2.1** | Servidor BLE en Firmware ESP32 | Alejandro Luna Hoyos | 10 % | $1,000,000 COP |
| **2.2** | Aplicación Móvil Cliente y Receptor BLE | Juan José Hincapié | 15 % | $1,500,000 COP |
| **3.1** | Gestor de Perfil y Prompts de Salud | Juan David García | 8 % | $800,000 COP |
| **3.2** | Cliente API de IA y Generador de Reportes | Juan David García | 12 % | $1,200,000 COP |
| **4.1** | Base de Datos Local de Mediciones | Juan José Hincapié | 7 % | $700,000 COP |
| **4.2** | Interfaz Gráfica de Tendencias y Registros | Sebastián Zácipa | 8 % | $800,000 COP |
| **5.1** | Documentación y Artefactos de Gestión | Juan David García | 8 % | $800,000 COP |
| **5.2** | Suite de Pruebas End-to-End y Sustentación | Alejandro Luna Hoyos | 7 % | $700,000 COP |
| **Total**| **Proyecto Completo** | **Equipo Los-Wow** | **100 %** | **$10,000,000 COP** |

---

## 2. Paso 2 — Las Tres Variables Clave de EVM

EVM funciona comparando tres valores a una fecha de corte determinada:

* **PV (Planned Value):** ¿Cuánto trabajo debíamos tener listo para hoy según el plan?
* **EV (Earned Value):** ¿Cuánto trabajo terminamos y nos aceptaron de verdad?
* **AC (Actual Cost):** ¿Cuánto nos hemos gastado en plata y horas hasta hoy?

---

### Variable 1: PV (Valor Planificado)

Es simplemente lo que dice el cronograma. Si dijimos que para cierta semana debíamos tener listos tales entregables, sumamos sus presupuestos y ese es nuestro PV.

$$\text{PV} = \% \text{ planificado acumulado} \times \text{BAC}$$

#### Nuestro caso en la Semana 5:
Para la semana 5, según el cronograma ya debían estar terminados:
* 1.1 Prototipo físico (10%)
* 1.2 Firmware de calibración (15%)
* 2.1 Servidor BLE en el ESP32 (10%)
* 2.2 App móvil con recepción BLE (15%)
* 5.1a Documentos de gestión base (4%)

Sumando esos porcentajes tenemos el $54\%$ del proyecto:

$$\text{PV}_{\text{Semana 5}} = 54\% \times \$10,000,000 = \mathbf{\$5,400,000\text{ COP}}$$

Esto significa: *"Para la semana 5, el plan decía que debíamos haber entregado $5,400,000 COP en trabajo terminado."*

---

### Variable 2: EV (Valor Ganado)

Aquí no cuenta lo que "casi terminamos", sino lo que está **terminado y aceptado** según los criterios de aceptación de la EDT. 

Usamos la **regla 0/100**:
* Si el entregable está completo y funciona según lo pactado: ganas el **100%**.
* Si está a medias (así sea al 80% o 90%) o falla en las pruebas: ganas el **0%**.

**Paquetes grandes:** para aplicar la regla sin crédito parcial, los paquetes **1.1**, **5.1** y **5.2** se dividen en dos entregables (a y b). Cada uno se acepta por separado, con su propio criterio y con 0/100:
* **1.1a** materiales comprados y probados (5 %) y **1.1b** circuito ensamblado y estable (5 %).
* **5.1a** documentos de gestión base en la rama principal (4 %) y **5.1b** seguimiento EVM, riesgos, calidad y cierre (4 %).
* **5.2a** pruebas end-to-end (4 %) y **5.2b** sustentación final (3 %).

Esto evita engañarnos con la típica frase de *"ya casi está listo"* cuando en realidad todavía no funciona.

#### Qué pasó realmente en la Semana 5:
Revisamos entregable por entregable:
* **1.1a y 1.1b Prototipo físico (dos entregables aceptados, 500,000 cada uno):** Los materiales se compraron y probaron, y el circuito quedó soldado en la estructura acrílica y no se desconecta. **Aceptado (100%)** $\rightarrow \$1,000,000$.
* **1.2 Firmware ESP32:** Se calibró con pesas patrón y el error fue menor al 1%. **Aceptado (100%)** $\rightarrow \$1,500,000$.
* **2.1 Servidor BLE:** El ESP32 emite la señal Bluetooth y los servicios GATT correctamente. **Aceptado (100%)** $\rightarrow \$1,000,000$.
* **2.2 App móvil:** Juan José ya tenía armada la interfaz en Flutter/Android, pero la app perdía paquetes al conectarse con el ESP32. Como el criterio de aceptación exigía *transmisión estable sin pérdidas*, **no se pudo aceptar**. Con regla 0/100, **EV = $0**.
* **5.1a Documentos de gestión base:** Se validaron los entregables del repositorio hasta la fecha (5.1b sigue pendiente): **Aceptado** $\rightarrow \$400,000$.

$$\text{EV}_{\text{Semana 5}} = \$1,000,000 + \$1,500,000 + \$1,000,000 + \$0 + \$400,000 = \mathbf{\$3,900,000\text{ COP}}\text{ (39\%)}$$

El equipo solo logró $39\%$ de valor real frente al $54\%$ que teníamos planeado.

---

### Variable 3: AC (Costo Real)

Es la plata que de verdad se gastó, sin importar si las cosas salieron bien o mal a la primera. Incluye las horas que le metimos al proyecto más las compras físicas.

#### Lo que gastamos hasta la Semana 5:
* Entre los 5 integrantes le dedicamos **160 horas** de trabajo durante esas 5 semanas (incluyendo noches enteras tratando de arreglar el bug del Bluetooth). A $32,000 COP/hora $= \$5,120,000\text{ COP}$.
* Compra de hardware (ESP32, celdas de carga, HX711, acrílico y cables): $\$280,000\text{ COP}$.
* Pruebas preliminares con la API de OpenAI/Gemini: $\$50,000\text{ COP}$.

$$\text{AC}_{\text{Semana 5}} = \$5,120,000 + \$280,000 + \$50,000 = \mathbf{\$5,450,000\text{ COP}}$$

---

### Comparando las tres variables en la Semana 5

| Variable | Valor | ¿Qué significa en palabras sencillas? |
| :--- | :---: | :--- |
| **PV** (Plan) | **$5,400,000 COP** | Lo que debíamos haber alcanzado según el cronograma. |
| **EV** (Logro real) | **$3,900,000 COP** | Lo que de verdad quedó terminado y aceptado. |
| **AC** (Lo gastado) | **$5,450,000 COP** | Lo que nos costó en horas y componentes llegar hasta aquí. |

**Conclusión del equipo:**
* **Estamos atrasados ($EV < PV$):** Nos faltan $\$1,500,000$ en entregables atrasados. El problema con la App móvil nos frenó la ruta crítica y no podemos conectar la IA ni la base de datos hasta que el Bluetooth funcione bien.
* **Estamos gastando más de la cuenta ($AC > EV$):** Gastamos $\$5,450,000$ para conseguir apenas $\$3,900,000$ de valor aceptado. Ese retrabajo en el código del Bluetooth nos costó tiempo y esfuerzo extra.

---

## 3. Paso 3 — La Curva S: Viendo el Proyecto en el Tiempo

La Curva S es la gráfica que muestra cómo van subiendo el **PV**, el **EV** y el **AC** semana a semana. 

En nuestro proyecto de la báscula se ve claramente la forma de "S":
1. **Al principio vamos despacio (Semanas 1–2):** Mientras armamos el repositorio, compramos los sensores y armamos la estructura física ($10\%$ del proyecto).
2. **En la mitad le metemos el acelerador (Semanas 3–7):** Es la parte más pesada: programar el firmware del ESP32, la app móvil, conectar la IA y guardar datos en SQLite ($75\%$ del proyecto).
3. **Al final volvemos a desacelerar (Semanas 8–10):** Quedan los retoques de la interfaz, probar todo junto de punta a punta y preparar la sustentación ($15\%$ del proyecto).

---

### Cómo construimos las tablas

#### Paso A: Lo de cada semana por separado (valores periódicos)

Tomando como corte actual la **Semana 7** (las semanas 8 a 10 son lo que tenemos proyectado a futuro):

| Semana | Qué se trabajó esa semana | PV semanal | EV semanal | AC semanal |
| :---: | :--- | :---: | :---: | :---: |
| **1** | Compra de materiales y setup inicial | $500,000 | $500,000 | $480,000 |
| **2** | Ensamble del prototipo físico (1.1) | $500,000 | $500,000 | $540,000 |
| **3** | Firmware de lectura y calibración (1.2) | $1,500,000 | $1,500,000 | $1,580,000 |
| **4** | Servidor BLE en el ESP32 (2.1) | $1,000,000 | $1,000,000 | $1,100,000 |
| **5** | App móvil (2.2) y documentación base (5.1a) | $1,900,000 | $400,000 | $1,750,000 |
| **6** | Arreglo del BLE en la App (2.2) y Prompts (3.1) | $1,500,000 | $2,300,000 | $1,650,000 |
| **7** | Integración API de IA (3.2) y BD local (4.1); 5.1b planeada y sin aceptar | $1,600,000 | $1,900,000 | $1,700,000 |
| **8** | Dashboard final (4.2) | $800,000 | — | — |
| **9** | Pruebas integradas de todo el sistema (5.2a) | $400,000 | — | — |
| **10**| Sustentación final y cierre (5.2b) | $300,000 | — | — |

*Fíjate en la Semana 5:* Gastamos \$1,750,000 en horas, pero como la App no quedó lista, solo pudimos sumar \$400,000 de EV por la documentación. Ya en la Semana 6 se arregló el problema y ahí sí pudimos sumar el valor de la App.

*Fíjate en la Semana 6:* con el BLE arreglado se aceptan la App (2.2, \$1,500,000) y el gestor de perfil y prompts (3.1, \$800,000), por eso el EV semanal es \$2,300,000. La 3.1 tiene que estar aceptada antes de la 3.2 (es su predecesora en el cronograma), así que no puede quedar en cero cuando la 3.2 ya se aceptó en la semana 7.

---

#### Paso B: Valores acumulados (los que van en la gráfica)

Para cada semana sumamos lo de esa semana más lo que ya traíamos acumulado de la anterior:

| Semana | PV Acumulado (Plan) | EV Acumulado (Real) | AC Acumulado (Gastado) | Estado |
| :---: | :---: | :---: | :---: | :--- |
| **0** | $0 | $0 | $0 | Punto de partida |
| **1** | $500,000 | $500,000 | $480,000 | Hecho |
| **2** | $1,000,000 | $1,000,000 | $1,020,000 | Hecho |
| **3** | $2,500,000 | $2,500,000 | $2,600,000 | Hecho |
| **4** | $3,500,000 | $3,500,000 | $3,700,000 | Hecho |
| **5** | $5,400,000 | $3,900,000 | $5,450,000 | Bache por problema en la App |
| **6** | $6,900,000 | $6,200,000 | $7,100,000 | Recuperando ritmo |
| **7** | **$8,500,000** | **$8,100,000** | **$8,800,000** | **Fecha de corte de hoy** |
| **8** | $9,300,000 | — | — | Plan a futuro |
| **9** | $9,700,000 | — | — | Plan a futuro |
| **10**| $10,000,000 | — | — | Meta final ($BAC) |

---

### Paso C: Cómo se ve la Curva S

Con los valores acumulados del Paso B, la curva queda así:

<img width="748" height="422" alt="image" src="https://github.com/user-attachments/assets/33861f4f-cd82-4557-a1fe-1fcd73ca6c7e" />


* **Línea azul (PV):** Va completa desde el día cero hasta la semana 10 porque es nuestro plan original.
* **Línea verde (EV):** Llega hasta la semana 7. Se ve claramente cómo en la semana 5 se queda rezagada por debajo del plan y cómo se acerca a él en las semanas 6 y 7.
* **Línea roja (AC):** Llega hasta la semana 7 y va por encima del valor ganado porque tuvimos que meterle más horas de las previstas al desarrollo.
* **Línea punteada gris:** El BAC de $10,000,000 COP.

---

### ¿Qué nos dice la gráfica sobre nuestro proyecto?

1. **EV por debajo de PV:** Hay una brecha de $\$400,000$ entre lo que deberíamos llevar y lo que tenemos aceptado. Esa brecha es justo la segunda mitad de la documentación (5.1), que todavía no se cierra. En lo técnico el bache de la semana 5 ya se recuperó: todo lo que el plan pedía hasta la semana 7 está aceptado.
2. **AC por encima de EV:** Gastamos $\$8,800,000$ para conseguir $\$8,100,000$ de avance real. El retrabajo del BLE nos salió caro en horas de trabajo.
3. **Alerta de presupuesto:** Como ya gastamos $\$8.8\text{M}$ y el presupuesto total es de $\$10\text{M}$, solo nos quedan $\$1,200,000$ para las últimas 3 semanas. Hay que cuidar mucho el tiempo en las pruebas finales para no pasarnos del límite.



---

## 4. Paso 4 — Índices de Desempeño: SPI y CPI

Con PV, EV y AC acumulados ya podemos calcular qué tan bien vamos en **cronograma** y en **costo**:

$$\text{SPI} = \frac{\text{EV}}{\text{PV}} \qquad \text{CPI} = \frac{\text{EV}}{\text{AC}} \qquad \text{SV} = \text{EV} - \text{PV} \qquad \text{CV} = \text{EV} - \text{AC}$$

| Índice | Si es > 1 | Si es = 1 | Si es < 1 |
| :---: | :--- | :--- | :--- |
| **SPI** | Adelantados frente al plan | En el plan | Atrasados |
| **CPI** | Gastamos menos de lo que ganamos | En el presupuesto | Gastamos más de lo que ganamos |

### Resultados semana a semana (acumulados)

| Semana | PV acum. | EV acum. | AC acum. | SV = EV − PV | CV = EV − AC | SPI | CPI |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1** | $500,000 | $500,000 | $480,000 | $0 | $20,000 | 1.00 | 1.04 |
| **2** | $1,000,000 | $1,000,000 | $1,020,000 | $0 | −$20,000 | 1.00 | 0.98 |
| **3** | $2,500,000 | $2,500,000 | $2,600,000 | $0 | −$100,000 | 1.00 | 0.96 |
| **4** | $3,500,000 | $3,500,000 | $3,700,000 | $0 | −$200,000 | 1.00 | 0.95 |
| **5** | $5,400,000 | $3,900,000 | $5,450,000 | −$1,500,000 | −$1,550,000 | 0.72 | 0.72 |
| **6** | $6,900,000 | $6,200,000 | $7,100,000 | −$700,000 | −$900,000 | 0.90 | 0.87 |
| **7** | $8,500,000 | $8,100,000 | $8,800,000 | −$400,000 | −$700,000 | 0.95 | 0.92 |

<img width="751" height="422" alt="image" src="https://github.com/user-attachments/assets/92860532-6e17-4d75-9c4f-a8b5d546e891" />


### Semana 5 (el bache de la App)

* $\text{SPI} = 3{,}900{,}000 / 5{,}400{,}000 = \mathbf{0.72}$ → por cada peso de trabajo planeado solo logramos 72 centavos.
* $\text{CPI} = 3{,}900{,}000 / 5{,}450{,}000 = \mathbf{0.72}$ → por cada peso gastado solo obtuvimos 72 centavos de valor aceptado.

### Semana 7 (fecha de corte)

* $\text{SPI} = 8{,}100{,}000 / 8{,}500{,}000 = \mathbf{0.95}$ → **levemente atrasados**. El atraso son los \$400,000 de la documentación (5.1) que falta cerrar.
* $\text{CPI} = 8{,}100{,}000 / 8{,}800{,}000 = \mathbf{0.92}$ → **sobrecosto**: cada peso gastado rinde 92 centavos.
* $\text{SV} = -\$400{,}000$ y $\text{CV} = -\$700{,}000$.

### Pronóstico al cierre

| Indicador | Fórmula | Resultado |
| :--- | :---: | :---: |
| **EAC** (si seguimos con el mismo CPI) | BAC / CPI | **≈ $10,860,000** |
| **EAC** (si lo que falta sale según presupuesto) | AC + (BAC − EV) | **$10,700,000** |
| **VAC** (variación al cierre, con el primer EAC) | BAC − EAC | **≈ −$860,000** |
| **TCPI** (rendimiento que necesitamos de aquí en adelante) | (BAC − EV) / (BAC − AC) | **1.58** |
| **Duración estimada** (aprox.) | 10 semanas / SPI | **≈ 10.5 semanas** |

**Lectura del equipo:** para terminar dentro de los $10M tendríamos que rendir 1.58 pesos de valor por cada peso gastado, cuando hasta ahora rendimos 0.92. Es muy exigente (un TCPI por encima de 1.2 casi nunca se logra), así que el pronóstico realista es el EAC, aunque en lo técnico ya vamos al día. Lo más probable es que el costo final quede entre **$10.7M y $10.86M**. Para no pasarnos hay que cerrar la documentación (5.1) sin horas extra y cuidar el tiempo de las pruebas finales (5.2).
