# Diagrama de flujo — Derivaciones con IA

Vista simplificada: solo los bloques principales del componente.

```mermaid
flowchart TD
    A["Entrada: derivaciones.csv"] --> B["Anonimizar datos personales"]
    B --> C{"¿IA disponible y respuesta válida?"}
    C -->|Sí| D["Propuesta de IA"]
    C -->|No o falla| E["Regla simple de respaldo"]
    D --> F["Generar salida.csv"]
    E --> F
    F --> G["Revisión humana"]
    F --> H["Evaluación contra etiquetas.csv"]
```

## Respaldo en texto

```text
Entrada: derivaciones.csv
        │
        ▼
Anonimizar datos personales
        │
        ▼
¿IA disponible y respuesta válida?
   │ Sí                    │ No o falla
   ▼                       ▼
Propuesta de IA      Regla simple de respaldo
   └──────────┬────────────┘
              ▼
      Generar salida.csv
         │            │
         ▼            ▼
Revisión humana   Evaluación contra etiquetas.csv
```
