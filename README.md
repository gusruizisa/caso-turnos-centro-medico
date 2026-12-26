# Caso: automatizar los turnos de un centro médico

Automatización de los turnos de un centro médico de Tucumán, Argentina, para ahorrar tiempo de administración y ordenar la atención de los pacientes. **En curso: 4 de 7 etapas terminadas, y el sitio web del centro en preparación.** El sistema elegido todavía no está en marcha, así que las mejoras de abajo son estimaciones.

> **In English:** Automating appointment booking for a medical center to save admin time and organize patient flow: capacity analysis, vendor comparison and rollout plan. Website in preparation. Ongoing; the client is anonymized and expected results are estimates.

## La situación

El centro no necesitaba más pacientes. Necesitaba dejar de administrar a mano los que ya tenía.

| Capacidad y demanda, por semana | |
|---|---|
| Turnos disponibles (35 h, 15 min cada uno) | 140 |
| Pedidos de turno | 120 a 130 |
| **Ocupación** | **86 a 93 %** |
| Mensajes para coordinar (unos 4 por turno) | cerca de 500 |
| Cargas manuales al calendario | cerca de 125 |

## El proceso, antes y después

```mermaid
flowchart TB
    subgraph Hoy
        A1[El paciente escribe al WhatsApp del médico] --> A2[Ida y vuelta de 3 a 6 mensajes]
        A2 --> A3[El médico carga el turno a mano]
        A3 --> A4[Sin recordatorio: el lugar del que falta queda vacío]
    end
    subgraph Propuesto
        B1[El paciente entra a un enlace o QR] --> B2[Elige entre los horarios libres]
        B2 --> B3[El turno aparece solo en el calendario]
        B3 --> B4[Recordatorio: si cancela, el lugar se ofrece a la lista de espera]
    end
```

## Cómo se eligió el sistema

Se compararon cuatro opciones contra lo que pide la operación, no por cantidad de funciones.

| Requisito | ReservaSimple | Turnito | Doctoralia | Solo Google Calendar |
|---|---|---|---|---|
| Carga en Google Calendar | Sí | Sí | Sí | Nativo |
| Recordatorio por WhatsApp | Sí | Hasta 250 por mes | No | No |
| Cubre unos 520 turnos mensuales | Sí | No | No aplica | No aplica |
| Precio fijo en pesos | Sí | No, en dólares | Sí | Gratis |

**Recomendación: ReservaSimple.** El tope de la segunda opción cubre menos de la mitad de los turnos, y el valor de la tercera es atraer pacientes nuevos, algo que una agenda llena no necesita. Datos verificados en septiembre de 2026.

## Reglas de agenda propuestas

- **Duración según el trámite:** 20 minutos la primera consulta, 15 el control, 10 una receta. Libera lugar sin sumar horas.
- **Dos lugares sin publicar por franja** para quienes llegan sin turno, que hoy atrasan a los demás.
- **Cancelación desde el mismo enlace** hasta 4 horas antes.

## Datos de los pacientes

El formulario pide nombre, teléfono, cobertura y número de afiliado. No pide el motivo de la consulta: es un dato de salud, protegido por la Ley 25.326, y no hace falta para dar un turno. Por lo mismo se descartó un chatbot que responda a pacientes.

## Qué se espera y cómo se va a medir

Si 7 de cada 10 pedidos pasan al enlace, serían unas **90 conversaciones menos por semana**. Es una estimación. Para comprobarla:

| Indicador | Punto de partida | Cuándo se mide |
|---|---|---|
| Pedidos por enlace | 0 % | Mes 3 |
| Mensajes para coordinar | cerca de 500 por semana | Mes 3 |
| Ausencias | sin registro: se anotan durante 2 semanas antes de empezar | Mes 3 |

## Estado

| Etapa | |
|---|---|
| 1. Diagnóstico | Terminada |
| 2. Datos correctos en Google, Facebook e Instagram | Terminada |
| 3. Elección del sistema | Terminada |
| 4. Material para enseñar a pedir turno (carrusel y cartel con QR) | Terminada |
| 5. Número propio del centro | Espera una decisión |
| 6. Prueba y puesta en marcha de los turnos en línea | Pendiente |
| 7. Resumen diario y reporte mensual automáticos (n8n) | Pendiente |

**Próximo paso: el sitio web del centro**, con el enlace de turnos como acción principal. Está en preparación.

Un ejemplo de la etapa 2: el perfil de Google decía «abierto las 24 horas» todos los días.

## Créditos

Relevamiento, análisis y propuesta: [Gustavo Ruiz Isa](https://github.com/gusruizisa), con asistencia de IA para la investigación y la redacción. El centro no se nombra y no se incluyen datos de pacientes.

© 2026 Gustavo Ruiz Isa. Todos los derechos reservados.
