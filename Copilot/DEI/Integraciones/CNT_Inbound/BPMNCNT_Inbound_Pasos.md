Pool: Apertura de Tiendas
Lane Tririga:
[Inicio]
→ [1. Activar un job programado]
→ [2. Ejecutar proceso de integración]
→ [3. Procesar cada proyecto]
→ <Gateway: ¿Éxito en la integración?>
├─ Sí → [5. Enviar notificación de éxito]
│ → <Gateway: ¿El Plan de Transacción está completado?>
│ ├─ Sí → [7. Avanzar sin cambios]
│ │ → Fin
│ └─ No → [8. Actualizar Ubicación (Retail) y Plan de Transacción]
│ → Fin
└─ No → [4. Enviar notificación de error]
→ Fin

Lane CNT:
[Inicio]
→ [10. Mantenimiento a los atributos de la tienda]
→ Fin