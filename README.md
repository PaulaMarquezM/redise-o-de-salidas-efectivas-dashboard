# ✚ Centro de Mando de Emergencias

> Rediseño de salidas efectivas para la sala de emergencias de la **Clínica San José**.

![Vista del dashboard](design/dashboard-preview.svg)

## Descripción del caso

El Dr. Alejandro Silva, director médico, necesita decidir con rapidez cómo asignar camas, médicos de guardia y traslados a UCI durante la saturación de la sala de emergencias. El sistema heredado mostraba los 12 registros en un bloque de texto plano, dificultando identificar pacientes críticos y recursos agotados.

Esta propuesta transforma ese reporte en un **dashboard web interactivo**, pensado como una central de mando: primero comunica riesgo y capacidad; luego permite profundizar en cada paciente.

## 📁 Estructura

```text
.
├── index.html                 # Dashboard interactivo
├── styles.css                 # Sistema visual responsive
├── script.js                  # Datos, filtros y detalle de pacientes
└── design/dashboard-preview.svg  # Evidencia visual del diseño
```

## Paso 1 · Análisis y selección tecnológica

### Deficiencias críticas del reporte antiguo

| Deficiencia | Impacto en la decisión clínica | Respuesta del rediseño |
|---|---|---|
| **Sin jerarquía visual** | Los casos críticos, graves y leves compiten visualmente en el mismo bloque. El director debe leer línea por línea para detectar riesgos. | Banner crítico, KPIs y colores semafóricos hacen visible la prioridad en segundos. |
| **Sobrecarga cognitiva** | Signos vitales, comentarios extensos, recursos y metadatos se mezclan, aumentando el tiempo y el riesgo de omitir información. | Se resume el estado en capas: indicadores → lista prioritaria → tabla filtrable → ficha de detalle. |
| **Datos estáticos y poco accionables** | No permite filtrar ni ordenar; tampoco relaciona una condición con una acción posible. | Buscador, filtros por prioridad/alta y botones de acción hacen que el usuario pueda enfocarse inmediatamente. |
| **Recursos invisibles en el flujo** | La disponibilidad de camas aparece al final, separada de los pacientes que necesitan traslado. | Panel de recursos siempre visible y alerta que conecta los críticos con la única cama UCI disponible. |

### Criterios para seleccionar la tecnología

1. **¿Quién recibe la información?** El Dr. Silva es un usuario experto que necesita una síntesis ejecutiva y, al mismo tiempo, acceso rápido al detalle clínico. Por ello se priorizan KPIs y alertas, sin eliminar signos vitales y situación actual.
2. **¿Cómo accede?** Desde una estación de trabajo de la clínica y eventualmente una tableta en un entorno de presión, con conexión a la red interna. Una interfaz web responsive permite ambos escenarios sin instalación adicional.
3. **¿Con qué rapidez se requiere?** En tiempo real o con actualización frecuente: la condición del paciente y las camas pueden cambiar en minutos. El prototipo muestra hora de actualización y está preparado conceptualmente para conectarse a una fuente en vivo.
4. **¿Qué nivel de interacción requiere?** Alto: búsqueda, filtros por prioridad, acceso a ficha y acciones contextualizadas. Estas operaciones reducen exploración manual sin ocultar información relevante.

## Paso 2 · Fundamentación teórica

### Modelo conceptual: Información, Presentación y Contexto

| Dimensión | Aplicación en el dashboard |
|---|---|
| **Información — qué mostrar** | Se priorizaron número de pacientes, severidad, disponibilidad de camas, médico de guardia, signos vitales, tiempo de estancia y situación actual. Se condensaron los comentarios clínicos en frases de acción y se dejó el detalle tras el botón de ficha. |
| **Presentación — cómo mostrar** | Los KPIs dan una lectura general; la franja roja comunica urgencia; la lista de prioridad coloca los críticos primero; la tabla da comparación de pacientes. La semaforización usa rojo (crítico), naranja (grave), azul (moderado) y verde (leve/alta). El color siempre se acompaña de texto, por lo que no es el único canal de información. |
| **Contexto — a quién y cuándo** | La interfaz está diseñada para decisiones rápidas en un entorno de emergencia: etiquetas concisas, alto contraste, acciones visibles y contenido por capas. La advertencia de capacidad evita decidir un traslado sin considerar las camas reales. |

### Principios de diseño aplicados

- **Jerarquía visual:** el recorrido natural es alerta crítica → indicadores → prioridades → recursos → detalle. Tamaño, ubicación y contraste expresan qué atender primero.
- **Simplicidad y divulgación progresiva:** se reemplaza el bloque denso por resúmenes; la información completa aparece solo al solicitarla en una ficha.
- **Consistencia:** estados, puntos de color, tipografía y botones emplean el mismo vocabulario visual en toda la pantalla.
- **Accesibilidad y prevención de errores:** etiquetas textuales refuerzan los colores, los controles tienen nombres accesibles y se incluyen avisos explícitos de capacidad agotada. El pie indica que son datos de demostración y no soporte clínico real.

## Paso 3 · Evidencia del diseño digital

- **Tecnología:** HTML5, CSS3 y JavaScript Vanilla.
- **Interacciones:** filtro de críticos, graves y altas posibles; búsqueda por paciente; modal con datos de la ficha; acceso rápido desde la lista prioritaria.
- **Visualización:** abre [`index.html`](index.html) en un navegador moderno. No requiere instalación ni servidor.

## Nota académica

Los datos son los del caso de estudio y se usan exclusivamente con fines didácticos. Un uso clínico real requeriría validación médica, control de acceso, auditoría y conexión segura con el sistema hospitalario.
