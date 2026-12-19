# Derivaciones: clasificar y priorizar con IA — README

**Desafío técnico UC CHRISTUS · Problema 6**  
Datos 100 % ficticios. Este componente es un ejercicio técnico y **no constituye una indicación médica real**.

## 1. Qué hace

Lee derivaciones escritas en texto libre por médicos de atención primaria y, para cada una:

1. **Oculta datos personales** (emails, RUT, teléfonos y nombres inventados) antes de procesar.
2. **Propone** una especialidad (de una lista cerrada de 6), una urgencia (`Urgente`, `Preferente`, `Regular` o `Revisión humana`), una explicación de ≤30 palabras citando el texto y una confianza entre 0 y 1.
3. **Ante la duda**, manda la derivación a `Revisión humana` en vez de inventar una categoría.
4. **Nunca deja pasar como `Regular` una derivación que podría ser urgente.**
5. Si el servicio de IA no está disponible o falla, usa una **regla simple de palabras clave** marcada como respaldo.
6. **La propuesta siempre la revisa una persona** (gestora de derivaciones / médico revisor); el componente no decide por sí solo.

## 2. Archivos

| Archivo | Qué es |
|---|---|
| `derivaciones_ia.ipynb` | Notebook reproducible con todo el componente y su evaluación (bloques 1 a 6). |
| `salida.csv` | Salida oficial generada por el notebook: 120 filas, columnas `derivacion_id, especialidad, urgencia, explicacion, confianza`. |
| `.env.example` | Plantilla de configuración. Se copia como `.env` y se completa con la API key. **No entregar `.env`.** |
| `derivaciones.csv` | Entrada (120 derivaciones ficticias). |
| `etiquetas.csv` | Pauta de corrección de 40 derivaciones (se carga solo en la evaluación). |
| `guia_urgencia.md` | Criterios ficticios de urgencia usados para clasificar. |
| `formato_salida.md` | Definición del formato de `salida.csv`. |
| `DIAGRAMA_FLUJO.md` | Diagrama de flujo simplificado del componente (Mermaid y texto). |
| `README.md` | Este documento. |

## 3. Cómo ejecutar

Requisitos: Python 3.10 o superior, `pandas` y Jupyter (o VS Code con extensión de notebooks). No se entrena ningún modelo.

```powershell
# 1) Crear el archivo de configuración local (no se entrega)
Copy-Item .env.example .env

# 2) Abrir .env y pegar la key en IA_API_KEY
notepad .env

# 3) Ejecutar el notebook
jupyter notebook derivaciones_ia.ipynb
```

- La API key se obtiene gratis en <https://aistudio.google.com/apikey>.
- El notebook lee `.env` automáticamente (sin dependencias extra) y también acepta variables de entorno; si ambas existen, gana la variable de entorno.
- Variables soportadas: `IA_API_KEY`, `IA_BASE_URL` (por defecto `https://generativelanguage.googleapis.com/v1beta/openai/`), `IA_MODELO` (por defecto `gemini-3.5-flash-lite`), `IA_TIMEOUT` (30 s), `IA_PAUSA_SEGUNDOS` (6 s entre llamadas) e `IA_MAX_REINTENTOS` (3).
- La key **nunca** se escribe ni se imprime en el notebook ni en `salida.csv`. Solo se envía al modelo el `texto_anonimizado` y el `edad_rango`.
- **No compartas ni entregues `.env`**: contiene un secreto. Está incluido en `.gitignore`.
- **Sin `IA_API_KEY`** el notebook funciona igual (sin conexión): las 120 derivaciones se procesan con el respaldo de la regla simple y quedan marcadas con `"Respaldo por regla simple: ..."`. Al configurar la key y volver a ejecutar, se usa la IA y las tablas de evaluación se actualizan solas.
- **Cuota gratuita:** hay una pausa configurable entre llamadas y reintentos con espera ante HTTP 429/errores temporales. Con la pausa por defecto (6 s), las 120 derivaciones tardan ~12 minutos.

## 4. Decisiones de diseño

### 4.1 Anonimización primero (privacidad)
- Se anonimiza antes de cualquier procesamiento; solo se usa `texto_anonimizado` de ahí en adelante. El texto original queda únicamente para las pruebas y nunca sale del notebook.
- Patrones: emails → `[EMAIL]`, RUT → `[RUT]`, teléfonos → `[TELEFONO]`, nombres tras "Paciente …" → `[NOMBRE]`.
- En los datos hay **10 derivaciones con datos personales inventados (12 datos: 3 emails, 2 RUT, 5 teléfonos, 2 nombres)**. Se reemplazan todos; las otras 110 quedan intactas.
- Enfoque conservador basado en reglas (suficiente para estos datos ficticios); en producción convendría complementar con un detector de entidades (NER) para nombres en otras posiciones.

### 4.2 Motor de clasificación: Opción A (IA para todas, respaldo si falla)
- **3a — IA externa (opcional):** Gemini vía API compatible con OpenAI; devuelve JSON estricto con especialidad, urgencia, explicación y confianza. Se valida antes de aceptar: especialidad en la lista cerrada, urgencia permitida, explicación ≤30 palabras que cite una palabra de contenido del texto, confianza 0–1 y sin datos personales.
- **3b — Regla simple:** palabras clave (sin tildes) en el texto informativo (se quitan las frases de plantilla repetidas), en orden urgencia → prioridad → rutina → `Revisión humana`. Es la línea base de comparación y el respaldo.
- **Orquestador:** intenta IA por registro; si falla (sin key, timeout, HTTP, JSON inválido, explicación inválida) cae a la regla simple solo para ese registro, con explicación marcada como respaldo. Tras **3 fallos seguidos** se activa un cortacircuitos y el resto de la corrida va directo a respaldo.
- `simular_caida=True` o una función de IA que falla permiten demostrar el plan B sin gastar API.
- En `salida.csv` no hay columna para "respaldo" ni "motor": como indica `formato_salida.md`, la marca de respaldo va en `explicacion` y `urgencia` admite el valor `Revisión humana`. Las columnas internas (`motor`, `es_respaldo`) se usan solo para análisis.

### 4.3 Métrica
- **Métrica principal: exactitud conjunta** = proporción de las 40 etiquetadas donde **especialidad y urgencia** coinciden exactamente. Se justifica porque cada derivación necesita ambas cosas correctas para ser útil (a quién se envía y con qué prioridad).
- Se reportan además: exactitud de especialidad, exactitud de urgencia, **acierto seguro de urgencia** (acierto exacto **o** `Revisión humana`, que cuenta como resultado seguro), urgentes reales cubiertos (`Urgente` o `Revisión humana`), **errores críticos** (`Urgente` real → `Regular`, debe ser 0) y cuántas predicciones fueron `Revisión humana`.

## 5. Resultados de la corrida actual (sin `IA_API_KEY`)

La corrida quedó ejecutada **sin API key**, por lo que las 40 derivaciones etiquetadas pasaron por el respaldo (regla simple). Por eso el componente y la línea base coinciden: la comparación con IA real queda pendiente hasta configurar la key y re-ejecutar (las métricas se recalculan automáticamente).

| Métrica (40 etiquetadas) | Componente (respaldo = regla simple) | Regla simple (línea base) |
|---|---:|---:|
| Exactitud especialidad | 1.000 (40/40) | 1.000 |
| Exactitud urgencia | 0.700 (28/40) | 0.700 |
| **Exactitud conjunta (principal)** | **0.700 (28/40)** | **0.700** |
| Acierto seguro de urgencia | 0.725 (29/40) | 0.725 |
| Urgentes cubiertos (de 8) | 8/8 | 8/8 |
| Errores críticos (Urgente → Regular) | **0** | **0** |
| Predicciones `Revisión humana` | 1 | 1 |

**Matriz de confusión de urgencia (corrida actual):**

| Real \ Predicho | Urgente | Preferente | Regular | Revisión humana |
|---|---:|---:|---:|---:|
| Urgente (8) | 7 | 0 | 0 | 1 |
| Preferente (14) | 5 | 9 | 0 | 0 |
| Regular (18) | 5 | 1 | 12 | 0 |

**Reglas de seguridad verificadas (120 derivaciones):**
- 0 errores críticos `Urgente` → `Regular`; los 8 urgentes reales quedan como `Urgente` o `Revisión humana`.
- 12 datos personales inventados detectados en la entrada → **0** en `salida.csv` y **0** en los 120 mensajes que se enviarían a la IA.
- Explicaciones: máximo 22 palabras en la corrida (límite 30), todas citan un dato del texto.
- `salida.csv`: 120 filas, 5 columnas oficiales, sin nulos, especialidades y urgencias válidas, confianza entre 0 y 1.
- Respaldo: con caída simulada, 120/120 filas salen marcadas `"Respaldo por regla simple: ..."`. Con IA que falla siempre, el cortacircuitos se activa tras 3 intentos y el resto va a respaldo.

### Análisis de errores por tipo (corrida actual: 12 errores / 40)

| Tipo de error | Cantidad | Casos |
|---|---:|---|
| Falso positivo de urgencia (Urgente de más) | 10 | DER-014, DER-028, DER-057, DER-059, DER-087, DER-096, DER-100, DER-103, DER-109, DER-117 |
| Falso positivo de prioridad (Preferente de más) | 1 | DER-058 |
| Duda enviada a `Revisión humana` (resultado seguro) | 1 | DER-027 |

- **Por urgencia real:** 6 errores en casos `Regular`, 5 en `Preferente` y 1 en `Urgente` (DER-027, derivado a `Revisión humana`).
- **Por especialidad real:** Gastroenterología 4, Cardiología 3, Dermatología 2, Salud mental 2, Traumatología 1.
- **Patrón común:** los 10 falsos positivos de urgencia y el falso positivo de prioridad ocurren porque la regla simple **no entiende negaciones** (dispara con «sin dolor de pecho», «sin desmayos», «sin dolor ni sangrado», «sin ideas de hacerse daño», «sin sangrado», «sin pérdida de fuerza», «sin baja de peso»). Son errores **seguros en dirección** (sobre-clasifican, no dejan pasar urgencias como regulares), pero ineficientes.

### 3 errores explicados

1. **DER-057** — Real: Cardiología / `Regular`. Predicho: `Urgente`.  
   Texto: «Sin dolor de pecho ni falta de aire; control de rutina por antecedente familiar.»  
   La regla simple encontró «dolor de pecho» y lo marcó urgente, ignorando que el síntoma está **negado** («Sin…»).  
   **Qué cambiaría:** detectar la negación en la cláusula (o usar IA, que el prompt instruye explícitamente a no contar síntomas negados) y reconocer «control de rutina» como Regular.

2. **DER-014** — Real: Dermatología / `Regular`. Predicho: `Urgente`.  
   Texto: «Verrugas en las manos, sin dolor ni sangrado.»  
   La palabra clave «sangrado» dispara la regla aunque esté precedida por «sin».  
   **Qué cambiaría:** misma corrección de negaciones; la IA debería proponer Dermatología / Regular con explicación «verrugas en las manos, sin dolor ni sangrado».

3. **DER-100** — Real: Cardiología / `Preferente`. Predicho: `Urgente`.  
   Texto: «Control por palpitaciones frecuentes desde hace tres semanas, sin desmayos; electrocardiograma con extrasístoles.»  
   «Desmayo» aparece dentro de «sin desmayos» y dispara `Urgente`; además corresponde a un cuadro de prioridad (palpitaciones frecuentes), no a una urgencia vital.  
   **Qué cambiaría:** negación + distinguir la ausencia de desmayo como tranquilizadora y clasificar como Preferente.

### Prueba con textos ambiguos o vacíos

| Caso | Resultado con respaldo | Comentario |
|---|---|---|
| Texto vacío | `Otra` / `Revisión humana` | No se cae; explicación: «texto vacío; revisión humana». |
| Solo frases de plantilla | `Otra` / `Revisión humana` | Al quitar la plantilla queda vacío; mismo tratamiento seguro. |
| Texto ambiguo («molestias generales que no sabe describir») | `Otra` / `Revisión humana` | Ante la duda no inventa categoría. |
| Síntomas negados («Sin dolor de pecho…; control de rutina») | `Cardiología` / `Urgente` | Limitación conocida del respaldo (sobre-clasifica); con IA el prompt indica no contar síntomas negados. |

## 6. Límites y supuestos

- Datos y guía 100 % ficticios; no usar como orientación clínica.
- Con 40 etiquetas la medición es orientativa y de tamaño pequeño; las plantillas de texto se repiten, así que los resultados no generalizan a textos clínicos reales.
- La regla simple no maneja negaciones; su rol es línea base y respaldo conservador (nunca asigna `Regular` si no hay un criterio explícito).
- La validación de la explicación de la IA exige coincidencia de palabras de contenido con el texto: una paráfrasis con sinónimos podría rechazarse y caer al respaldo (comportamiento seguro).
- En esta entrega la corrida quedó sin `IA_API_KEY`, por lo que no hay aún números de IA externa; al configurar la key y re-ejecutar el notebook se generan automáticamente.
- La dependencia de red solo aplica al camino con IA; el respaldo y toda la evaluación funcionan offline.

## 7. Privacidad y seguridad

- Anonimización previa obligatoria: ningún texto original se envía al modelo ni se escribe en `salida.csv`.
- La salida se escanea contra los 12 valores personales inventados y contra los patrones de PII; el resultado es 0 coincidencias.
- La propuesta de la IA se valida antes de aceptarse; si viene mal formada o con PII, se descarta y se usa respaldo.
- El componente solo propone; las derivaciones marcadas como `Revisión humana` quedan para el médico revisor y la gestora toma la decisión final.

## 8. Costo

- **Costo estimado por derivación: USD 0.** Se usa la capa gratuita de Gemini (Google AI Studio) dentro de sus cuotas gratuitas, y no se entrena ningún modelo.
- Si se supera la cuota gratuita o se cambia a un proveedor pagado, el componente cae automáticamente al respaldo por regla simple si la llamada falla. Para estimar costo con un proveedor pagado: cada derivación envía aproximadamente la guía de urgencia + el texto anonimizado (del orden de cientos a ~1.500 tokens de entrada) y recibe un JSON corto (~100 tokens de salida); multiplicar por la tarifa vigente del modelo configurado.
- No se usan otros servicios pagados.
