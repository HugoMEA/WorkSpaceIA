Pool: Proceso de Apertura de Tiendas
-------------------------------------
Lane Tririga :
    → Inicio
    → [1. Crear un plan de transacciones]
    → <Gateway: ¿2. Aprobado?>
        ├─ NO → Fin
        └─ Sí → [3. Crear solicitud de financiación]
                  → <Gateway: ¿4. Se completa segunda evaluación?>
                      ├─ NO → [5. Continuar trabajando en Plan de Transacción y Solicitud de Financiación]
                      │     → Fin
                      ├─ Sí → [6. Envíar Plan de Transacción]
                      │     →  <Gateway: 7. ¿Aprobado?>
                      │            ├─ SI → [8. Crear Proyecto inmobiliario]
                      │            │     → [9. Crear una ubicación monirista]
                      │            └─ No → Fin
                      └─ Sí → [10. Envíar Solicitud de Financiación]
                            →  <Gateway: ¿11. Aprobado?>
                                  ├─ SI → [12. Crear Proyecto de capital]
                                  └─ No → Fin        