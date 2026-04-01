Pool: Proceso de Apertura de Tiendas
-------------------------------------

Lane Tririga:
  [1. Activar un job programado]
    → [2. Ejecutar proceso de integración]
      ↘
Lane ArcGIS:
  [3. Crear o actualizar puntos potenciales]
    → Fin

(La tarea "3. Ejecutar proceso de integración" en Tririga está conectada con "3. Crear o actualizar puntos potenciales" en ArcGIS)

Lane Tririga (continuación):
    → [4. Procesar cada punto potencial]
    → <Gateway: 5. ¿Éxito en la integración?>
        ├─ Sí → [6. Enviar notificación de éxito]
        │         → <Gateway: 7. ¿Es nuevo el Punto potencial?>
        │             ├─ Sí → [8. Crear borrador de Solicitud de acción de RE y un borrador de ubicación minorista propuesta]
        │             │         → Fin
        │             └─ No → <Gateway: 9. ¿El estado del punto ha cambiado a 'En negociación'?>
        │                         ├─ No  → [10. Actualizar el borrador de Solicitud de acción de RE y borrador de ubicación minorista propuesta]
        │                         │         → Fin
        │                         └─ Sí → [11. Envíar solicitud de acción RE para su aprobación]
        │                                   → <Gateway: 12. ¿Aprobado?>
        │                                       ├─ Sí → [13. Crear un plan de transacciones]
        │                                       │         → Fin
        │                                       └─ No → Fin
        └─ No → [14. Enviar notificación de fallo]
                → Fin