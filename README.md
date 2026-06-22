# Spark / AWS Glue Workshop

Pipeline ETL distribuido Bronze → Silver → Gold sobre el dataset Online Retail II,
construido con AWS Glue Studio, Step Functions y Athena.

## Evidencia del taller

### Paso 0 — Alerta de presupuesto
### <Alerta de presupuesto>
![Budget creado en Billing](evidence/step_0_budget.png)

### <Crear DataLake (Bucket S3)>
### Paso 2 — Bucket S3 con las 5 carpetas
![Bucket del Data Lake](evidence/step_2_s3_bucket.png)

### <Glue Jobs: Bronze -> Silver>
### Step 5 — Job Bronze → Silver completado
![Job Bronze a Silver con estado Succeeded](evidence/step_5_glue_silver_succeeded.png)

### <Glue Jobs: Silver → Gold>
### Paso 6 — Job Silver → Gold completado (modelo estrella)
![Job Silver a Gold con estado Succeeded](evidence/step_6_glue_gold_succeeded.png)

### <Orquestación con Step Functions>
### Paso 7 — Orquestación con Step Functions
![Pipeline orquestado con ambos estados completados](evidence/step_7_step_functions.png)

### <Queries analíticas con Athena>
### Paso 8 — Consultas analíticas en Athena
![Consulta de negocio ejecutada sobre el modelo Gold](evidence/step_8_athena_queries.png)

