# EDT (Estructura de Desglose del Trabajo)

**Proyecto:** Báscula Digital Inteligente con ESP32, Conectividad BLE y Sistema de Recomendaciones por IA
**Materia:** Gestión de Proyectos / Proyecto Integrador, Universidad del Valle
**Equipo:** Juan David García (Project Manager), Juan José Hincapié (Product Owner), Alejandro Luna (Scrum Master), Sebastián Zácipa (Desarrollador), Joseph Gabriel Lerma Delgado (Desarrollador)
**Fuente de alcance:** Acta de constitución (30 de agosto a 8 de noviembre de 2026, 10 semanas)

---

## 1. Convenciones

- **Nivel 1:** proyecto completo (`1.0`).
- **Nivel 2:** entregables principales (`1.1` a `1.7`).
- **Nivel 3:** paquetes de trabajo, el nivel más bajo (`1.1.1`, `1.2.1`, …). Son estimables, asignables y verificables.
- Todos los nodos están redactados como **sustantivos** (entregables), no como actividades.
- Los códigos **CC-1.1 a CC-5.2** (sección 5) son las cuentas de control que usan el cronograma, el EVM, el RACI, los riesgos y la calidad.
- El **% de peso** de cada nodo es una estimación del esfuerzo respecto a su padre. En cada nivel, los hijos suman **100 %** del padre.

---

## 2. Jerarquía del EDT

- **1.0 Báscula Digital Inteligente con IA** (100 %)
  - **1.1 Gestión del proyecto** (15 %)
    - 1.1.1 Acta de constitución (10 %)
    - 1.1.2 EDT y diccionario del EDT (15 %)
    - 1.1.3 Cronograma CPM con nivelación de recursos (20 %)
    - 1.1.4 Presupuesto y estimación de esfuerzo (15 %)
    - 1.1.5 Registros de riesgos e interesados (15 %)
    - 1.1.6 Informes de seguimiento e hitos (15 %)
    - 1.1.7 Repositorio Git versionado (10 %)
  - **1.2 Prototipo físico de hardware** (15 %)
    - 1.2.1 Esquema electrónico (25 %)
    - 1.2.2 Estructura mecánica en acrílico o impresión 3D (30 %)
    - 1.2.3 Circuito ensamblado (ESP32, HX711, 4 celdas de carga, batería) (45 %)
  - **1.3 Firmware del ESP32** (20 %)
    - 1.3.1 Módulo de lectura y filtrado de señal (25 %)
    - 1.3.2 Módulo de calibración y tara automática (25 %)
    - 1.3.3 Módulo de estimación de parámetros corporales (20 %)
    - 1.3.4 Servidor BLE GATT (30 %)
  - **1.4 Aplicación cliente** (20 %)
    - 1.4.1 Módulo de recepción BLE (25 %)
    - 1.4.2 Gestor de perfil de usuario (20 %)
    - 1.4.3 Base de datos local de mediciones y recomendaciones (20 %)
    - 1.4.4 Dashboard de historial y tendencias (35 %)
  - **1.5 Módulo de inteligencia artificial** (15 %)
    - 1.5.1 Plantillas de prompts por perfil de usuario (30 %)
    - 1.5.2 Cliente de la API del modelo de IA (30 %)
    - 1.5.3 Generador de reportes de recomendaciones (25 %)
    - 1.5.4 Salvaguardas de contenido (avisos legales y validación de respuestas) (15 %)
  - **1.6 Pruebas e integración** (10 %)
    - 1.6.1 Plan y casos de prueba (15 %)
    - 1.6.2 Informe de pruebas de hardware (20 %)
    - 1.6.3 Informe de pruebas de comunicación BLE (15 %)
    - 1.6.4 Informe de pruebas del módulo de IA (15 %)
    - 1.6.5 Informe de pruebas end-to-end (35 %)
  - **1.7 Documentación y cierre** (5 %)
    - 1.7.1 Documentación técnica y manual de usuario (50 %)
    - 1.7.2 Presentación y video de sustentación (35 %)
    - 1.7.3 Informe de cierre y lecciones aprendidas (15 %)

---

## 3. Verificación de la regla del 100 %

| Padre | Hijos | Suma |
|---|---|---|
| 1.0 | 1.1 (15) + 1.2 (15) + 1.3 (20) + 1.4 (20) + 1.5 (15) + 1.6 (10) + 1.7 (5) | **100 %** |
| 1.1 | 10 + 15 + 20 + 15 + 15 + 15 + 10 | **100 %** |
| 1.2 | 25 + 30 + 45 | **100 %** |
| 1.3 | 25 + 25 + 20 + 30 | **100 %** |
| 1.4 | 25 + 20 + 20 + 35 | **100 %** |
| 1.5 | 30 + 30 + 25 + 15 | **100 %** |
| 1.6 | 15 + 20 + 15 + 15 + 35 | **100 %** |
| 1.7 | 50 + 35 + 15 | **100 %** |

### Trazabilidad con el Acta

| Elemento del Acta | Cubierto en el EDT |
|---|---|
| O1: prototipo físico, calibración < 1 %, lectura < 3 s, estimación de parámetros corporales | 1.2, 1.3.1, 1.3.2, 1.3.3, 1.6.2 |
| O2: comunicación BLE, entrega < 2 s | 1.3.4, 1.4.1, 1.6.3 |
| O3: IA con recomendaciones personalizadas, < 5 s, riesgo de alucinaciones | 1.4.2, 1.5, 1.6.4 |
| O4: cronograma de 10 semanas, hitos semanales | 1.1.3, 1.1.6 |
| Alcance: firmware, app cliente, prompts por perfil, dashboard con historial de mediciones y recomendaciones | 1.3, 1.4, 1.5 |
| Alcance: prototipo en acrílico o impresión 3D | 1.2.2 |
| Riesgos e interesados | 1.1.5 |
| Hito 5: pruebas E2E, cierre y sustentación | 1.6.5, 1.7 |
| **Fuera de alcance:** fabricación en masa, certificación médica (FDA, INVIMA), despliegue comercial en tiendas, servidor cloud de alto costo | No incluido en el EDT |

### Mutua exclusividad (fronteras entre paquetes sensibles)

- **1.3.4 vs 1.4.1:** el servidor BLE (ESP32) y el receptor BLE (app) son paquetes distintos, cada uno en su lado del enlace.
- **1.4.2 vs 1.5.1:** el perfil de usuario (captura y almacenamiento de datos) es independiente de las plantillas de prompts (texto que consume ese perfil).
- **1.4.3 vs 1.4.4:** la base de datos solo persiste datos; el dashboard solo los visualiza.
- **1.6.x vs 1.2 a 1.5:** las pruebas formales y sus informes están solo en 1.6. Las verificaciones de cada módulo durante su construcción se incluyen en el paquete que lo produce.
- **1.1.6 vs 1.1.3:** el cronograma es la línea base (planificación) y los informes miden su cumplimiento (control).

---

## 4. Diccionario del EDT (paquetes de trabajo del nivel más bajo)

| Código | Paquete de trabajo | Responsable | Descripción y criterio de terminado |
|---|---|---|---|
| 1.1.1 | Acta de constitución | Juan David García | Documento con problema, objetivos, alcance, supuestos, restricciones, riesgos, interesados e hitos. Está terminado cuando queda aprobado por el docente. |
| 1.1.2 | EDT y diccionario del EDT | Juan David García | Este documento con jerarquía codificada y descripciones. Está terminado cuando está en la rama principal del repositorio y los hijos de cada nodo suman 100 % del padre. |
| 1.1.3 | Cronograma CPM con nivelación de recursos | Juan David García | Red de actividades con duraciones, ruta crítica, holguras y asignación de recursos. Está terminado cuando todas las cuentas de control (sección 5) tienen duración, predecesoras y responsable, y la ruta crítica está calculada. |
| 1.1.4 | Presupuesto y estimación de esfuerzo | Juan David García | BOM del prototipo en COP, reserva de contingencia y horas por integrante. Está terminado cuando totales y horas están validados. |
| 1.1.5 | Registros de riesgos e interesados | Joseph Gabriel Lerma | Registro de 16 riesgos (impacto, responsable, respuesta y disparador) y registro de 8 interesados (poder, interés y estrategia). Está terminado cuando ambos están en el repositorio y cada riesgo tiene responsable y disparador. |
| 1.1.6 | Informes de seguimiento e hitos | Joseph Gabriel Lerma | Reportes periódicos de avance frente a la línea base y verificación de criterios de aceptación de cada hito. Está terminado cuando existe un informe por hito. |
| 1.1.7 | Repositorio Git versionado | Sebastián Zácipa | Repositorio con código, documentos de gestión e historial de commits en la rama principal. Está terminado cuando contiene todos los entregables. |
| 1.2.1 | Esquema electrónico | Joseph Gabriel Lerma | Diagrama de conexiones entre ESP32, HX711, celdas de carga y batería. Está terminado cuando está revisado y listo para ensamblar. |
| 1.2.2 | Estructura mecánica | Joseph Gabriel Lerma | Base y soporte en acrílico o impresión 3D que aloja las 4 celdas de carga. Está terminado cuando soporta peso sin deformación. |
| 1.2.3 | Circuito ensamblado | Joseph Gabriel Lerma | Prototipo con componentes cableados y alimentados por batería. Está terminado cuando el ESP32 enciende y el HX711 entrega señal. |
| 1.3.1 | Módulo de lectura y filtrado | Sebastián Zácipa | Código que adquiere la señal del HX711 y reduce el ruido. Está terminado cuando 10 lecturas seguidas con la plataforma en reposo varían menos de 1 %. |
| 1.3.2 | Módulo de calibración y tara | Sebastián Zácipa | Código de tara automática y calibración con masas patrón. Está terminado cuando el error es < 1 % y la lectura se estabiliza en < 3 s. |
| 1.3.3 | Módulo de estimación de parámetros corporales | Sebastián Zácipa | Código que calcula % de líquidos y % de grasa a partir de las métricas disponibles. Está terminado cuando entrega los valores junto al peso en cada medición. |
| 1.3.4 | Servidor BLE GATT | Alejandro Luna | Servicio y características BLE que publican peso, % de líquidos y % de grasa. Está terminado cuando un cliente BLE recibe el paquete completo. |
| 1.4.1 | Módulo de recepción BLE | Juan José Hincapié | Componente de la app que escanea, conecta y recibe el paquete de medición. Está terminado cuando el dato llega a pantalla en < 2 s. |
| 1.4.2 | Gestor de perfil de usuario | Juan David García | Pantallas y almacenamiento del perfil (edad, sexo, estatura, meta de salud). Está terminado cuando el perfil se crea, se edita y se usa en las recomendaciones. |
| 1.4.3 | Base de datos local | Juan José Hincapié | Esquema SQLite para mediciones y recomendaciones, con modo offline. Está terminado cuando guarda y consulta registros sin conexión. |
| 1.4.4 | Dashboard de historial y tendencias | Sebastián Zácipa | Vistas con historial de mediciones, gráficas de tendencia e historial de recomendaciones. Está terminado cuando la gráfica de línea muestra las mediciones guardadas por semana y por mes y el historial lista las recomendaciones guardadas. |
| 1.5.1 | Plantillas de prompts por perfil | Juan David García | Conjunto de prompts parametrizados (mantenimiento, pérdida de peso, hidratación, etc.). Está terminado cuando cada uno de los tres perfiles (mantenimiento, pérdida de peso, hidratación) genera un prompt en JSON con los datos del usuario y el aviso de salud. |
| 1.5.2 | Cliente de la API del modelo de IA | Juan David García | Módulo que envía el prompt a la API (OpenAI, Gemini u Ollama) y recibe la respuesta. Está terminado cuando responde en < 5 s y maneja errores de red. |
| 1.5.3 | Generador de reportes de recomendaciones | Juan David García | Módulo que convierte la respuesta del modelo en un reporte legible sobre hidratación, nutrición y hábitos. Está terminado cuando el reporte se muestra y se guarda en el historial. |
| 1.5.4 | Salvaguardas de contenido | Juan David García | Aviso de que no sustituye un diagnóstico médico y validaciones básicas contra respuestas inadecuadas. Está terminado cuando todo reporte incluye el aviso y las pruebas de validación pasan. |
| 1.6.1 | Plan y casos de prueba | Alejandro Luna | Documento con casos, datos de prueba y criterios de aceptación por indicador. Está terminado cuando hay al menos un caso por cada umbral del Acta (error < 1 %, lectura < 3 s, entrega < 2 s, reporte < 5 s) con datos de entrada y resultado esperado. |
| 1.6.2 | Informe de pruebas de hardware | Joseph Gabriel Lerma | Resultados de precisión de peso (< 1 %) y tiempo de estabilización (< 3 s) con masas patrón. Está terminado cuando el informe, en el repositorio, trae la tabla de 3 masas patrón × 3 pesajes con el error y el tiempo de estabilización, y dice si se cumple < 1 % y < 3 s. |
| 1.6.3 | Informe de pruebas BLE | Alejandro Luna | Mediciones de latencia (< 2 s), estabilidad de conexión y pérdida de paquetes. Está terminado cuando el informe trae la tabla de 100 mediciones con latencia, mediciones perdidas y desconexiones, y dice si se cumple < 2 s y ≥ 98 de 100. |
| 1.6.4 | Informe de pruebas de IA | Juan José Hincapié | Tiempos de respuesta (< 5 s) y revisión de la pertinencia de las recomendaciones. Está terminado cuando el informe trae la tabla de 10 perfiles con tiempo de respuesta, presencia del aviso médico y si la recomendación queda en rango, y dice si se cumple < 5 s y 0 fuera de rango. |
| 1.6.5 | Informe de pruebas end-to-end | Alejandro Luna | Ejecución completa (pesaje, BLE, perfil, IA, historial) sin fallas. Está terminado cuando el flujo completo corre sin fallas y cada defecto encontrado queda registrado en el tablero. |
| 1.7.1 | Documentación técnica y manual de usuario | Joseph Gabriel Lerma | Guía de arquitectura, instalación, calibración y uso. Está terminado cuando un tercero puede reproducir el prototipo con ella. |
| 1.7.2 | Presentación y video de sustentación | Sebastián Zácipa | Presentación del proyecto y video de demostración de máximo 10 minutos. Está terminado cuando ambos están listos para la entrega. |
| 1.7.3 | Informe de cierre y lecciones aprendidas | Joseph Gabriel Lerma | Resumen de resultados frente a objetivos, desviaciones y aprendizajes. Está terminado cuando el informe compara O1 a O4 con su resultado medido, lista las desviaciones e incluye al menos 3 lecciones aprendidas, y está en el repositorio. |

---

## 5. Correspondencia con el cronograma CPM

| Cuenta de control (cronograma) | Paquetes del EDT |
|---|---|
| CC-1.1 Prototipo físico y ensamblado | 1.2.1, 1.2.2, 1.2.3 |
| CC-1.2 Firmware de lectura y calibración | 1.3.1, 1.3.2, 1.3.3 |
| CC-2.1 Servidor BLE | 1.3.4 |
| CC-2.2 App móvil y receptor BLE | 1.4.1 |
| CC-3.1 Gestor de perfil y prompts | 1.4.2, 1.5.1 |
| CC-3.2 Cliente API de IA y reportes | 1.5.2, 1.5.3, 1.5.4 |
| CC-4.1 Base de datos local | 1.4.3 |
| CC-4.2 Interfaz de tendencias y registros | 1.4.4 |
| CC-5.1 Documentación y gestión | 1.1.1 a 1.1.7, 1.7.1, 1.7.3 |
| CC-5.2 Pruebas end-to-end y sustentación | 1.6.1 a 1.6.5, 1.7.2 |
