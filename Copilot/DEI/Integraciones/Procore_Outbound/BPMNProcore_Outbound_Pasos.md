Pool: Proceso de Apertura de Tiendas
-------------------------------------

Lane Tririga:
[Inicio]
→ [1. Activar un job programado]
→ [2. Ejecutar proceso de integración]
→ [3. Procesar cada proyecto]
→ <Gateway: 4.¿Éxito en la integración?>
      ├─ Sí → [5. Enviar notificación de éxito]    
      └─ No → [6. Enviar notificación de fallo]
            → Fin
[Inicio]
→ [7. Crear nuevo Proyecto Capital]
→ Fin
[Inicio]
→ [8. Actualizar Proyecto Capital]
→ Fin

Lane Procore:
→ <Gateway: 9.¿Es nuevo el Proyecto?>
├─ Sí → [10. Crear Proyecto]
│     → Fin
└─ No → [11. Actualizar Proyecto]
      → Fin