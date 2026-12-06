# Plan de Calidad

**Proyecto:** Báscula Digital Inteligente con ESP32, Conectividad BLE y Sistema de Recomendaciones por IA
**Equipo:** Juan David García, Juan José Hincapié, Alejandro Luna, Joseph Gabriel Lerma, Sebastián Zácipa

Los códigos 1.1 a 5.2 son las cuentas de control de `EDT_actualizado.md` (sección 5). Los atributos traducen lo que esperan los interesados del Acta: usuarios (números claros y confiables), nutricionistas (recomendaciones seguras), profesores (objetivos O1 a O4) y compañeros beta (facilidad de uso).

## 1. Atributos de calidad y umbrales

| Atributo | Estándar / umbral | Cómo se verifica | Quién y cuándo | Qué se hace si falla |
| :--- | :--- | :--- | :--- | :--- |
| **Precisión del peso** | Error < 1 % frente a masas patrón | 3 masas patrón, 3 pesajes cada una, contra el valor nominal | Alejandro Luna y Joseph Lerma, al cerrar 1.2 (día 12) y antes de la sustentación | Recalibrar y repetir; sin la prueba el paquete no se acepta (EV = 0) |
| **Transmisión** | Lectura estable < 3 s, llegada a la app < 2 s y ≥ 98 de 100 mediciones completas | Cronometrar y contar 100 mediciones con un celular real y un log con tiempos | Alejandro Luna, cada viernes desde el día 16 | Abrir el defecto en el tablero y corregirlo antes de la siguiente tarea de la ruta crítica |
| **Seguridad de la IA** | Respuesta < 5 s, 100 % de reportes con aviso de no sustituir un diagnóstico médico y 0 recomendaciones fuera de rango en 10 perfiles | 10 reportes con perfiles distintos, revisados contra rangos de agua diaria | Juan José Hincapié, al cerrar 3.2 (día 33) y antes de la sustentación | Ajustar el prompt o la validación y repetir con 10 perfiles nuevos |
| **Facilidad de uso** | Usuario nuevo pesa y lee su reporte sin ayuda en < 2 min; lo logran ≥ 4 de 5 | Prueba cronometrada con 5 compañeros ajenos al desarrollo | Juan José Hincapié, al cerrar 4.2 (día 37) | Simplificar la pantalla donde pidieron ayuda y repetir con 2 usuarios nuevos antes de 5.2 |

## 2. Definición de terminado

Un paquete está terminado solo si cumple las cinco condiciones; si falta una, su valor ganado es 0 (regla 0/100).

1. Cumple el criterio de aceptación de su paquete en el diccionario de la EDT, con un número medido.
2. Otro integrante revisó el cambio y lo aprobó antes de mezclarlo a la rama principal.
3. Está en la rama principal y la integración continua compila sin errores.
4. Pasó la prueba de humo (pesar, enviar por BLE, ver en la app, generar el reporte) y hay evidencia en el repositorio.
5. Su documentación está actualizada y quien tiene la 'A' en el RACI lo marcó como aceptado en el tablero.

**Acuerdo del equipo** (se marca ☑ cuando cada integrante la acepta sin excepciones):
☐ Juan David García ☐ Juan José Hincapié ☐ Alejandro Luna ☐ Joseph Gabriel Lerma ☐ Sebastián Zácipa

Publicada en este repositorio y en el tablero de Jira del equipo.

## 3. Prácticas a las que nos comprometemos

| Práctica | Compromiso | Por qué podemos sostenerla |
| :--- | :--- | :--- |
| **Definición de terminado** | Se aplica a los 10 paquetes de la EDT | Costó media hora, una sola vez |
| **Revisión entre pares** | Nadie aprueba su propio cambio (unos 15 min) | Corregir un defecto a tiempo cuesta diez veces menos |
| **Integración continua** | Nadie pasa 5 días hábiles sin integrar; GitHub Actions compila app y firmware | Casi sin costo una vez configurada; evita la integración de última semana (R15) |

No adoptamos la prueba con usuario real en cada entrega, para no abandonarla: solo en 4.2.

## 4. Métricas de calidad

| Métrica | Cómo se calcula | Meta | Quién la registra | Cada cuánto |
| :--- | :--- | :---: | :--- | :--- |
| **Defectos escapados** | Defectos hallados después de marcar un paquete como terminado | ≤ 2 por hito | Alejandro Luna, en el tablero | Cada viernes |
| **Tasa de retrabajo** | Horas de corrección de paquetes aceptados ÷ horas totales de la semana | < 10 % | Juan David García, en la hoja de horas del EVM | Cada semana |
| **Aceptados a la primera** | Paquetes que cumplen la definición de terminado en su primera revisión ÷ paquetes revisados | ≥ 80 % | Juan José Hincapié (Product Owner) | Al cerrar cada paquete |
