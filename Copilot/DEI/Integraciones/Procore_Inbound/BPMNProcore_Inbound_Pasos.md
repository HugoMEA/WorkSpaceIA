Pool: Proceso de Apertura de Tiendas
-------------------------------------

Lane Tririga:
[1. Activar un job programado]
→ [2. Ejecutar proceso de integración]
→ [3. Procesar cada proyecto]
→ <Gateway: 4. ¿Éxito en la integración?>
├─ Sí → [5. Enviar notificación de éxito]
│ → <Gateway: 7. ¿Es nuevo el Proyecto?>
│ ├─ Sí → [8. Crear Proyecto Capital]
│ │ → [10. Crear Contrato estándar]
│ │ → Fin
│ └─ No → [9. Actualizar Proyecto Capital y Contrato estándar]
│ → Fin
└─ No → [6. Enviar notificación de fallo]
→ Fin

Lane Procore:
[11. Actualizar Proyecto Capital o Información de contrato Standard]
→ Fin