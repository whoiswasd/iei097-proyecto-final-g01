# Actividad 3.5. Proyecto final: priorización de la formalización laboral en el sector TIC

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/whoiswasd/iei097-proyecto-final-g01/blob/main/IEI097_Proyecto_Final_G01.ipynb)

**IEI097 Minería de Datos · Unidad III · Laboratorio**
**Grupo G01:** Sebastián Espinoza y Pohla López

Notebook del proyecto final: clasificación binaria de la informalidad laboral en el sector
Información y comunicaciones (Encuesta Nacional de Empleo, INE, 2022-2025), con partición
temporal, validación agrupada por persona y una métrica de cobertura de personas que respeta
el cupo trimestral y la regla de no repetición.

| Archivo | Contenido |
|---|---|
| `IEI097_Proyecto_Final_G01.ipynb` | Notebook ejecutado: EDA, preparación, modelado, evaluación y contraste |
| `IEI097_Informe_G01.pdf` | Informe CRISP-DM de la Actividad 2.13 |
| `datos/ene_informacion_comunicaciones_2022_2025.csv` | Extracto de la ENE, 8.400 × 25 |
| `datos/README.md` | Fuente, construcción, hash y privacidad del extracto |
| `figuras/` | Diez gráficos generados por el notebook y el protocolo en JSON |
| `evidencias_mlflow/` | Capturas de la interfaz de MLflow |
| `mlflow.db`, `mlruns/` | Backend SQLite, artefactos y modelos del experimento `IEI097-G01` |
| `requirements.txt` | Versiones con que se ejecutó el notebook |

## Resultados

Partición temporal 2022-2023 / 2024-2025. El cupo es el 20 % de las personas por trimestre y
la regla de no repetición impide volver a contactar a la misma persona dentro de un año. La
cobertura y las demás métricas se miden sobre las personas de prueba que no aparecen en
entrenamiento (319 personas informales).

El modelo se eligió como pide el informe: por cobertura y sin tocar la prueba, en una validación
temporal dentro de entrenamiento (2022 → 2023). El Random Forest llegó a 0,660 y la regresión logística a 0,636.

| Modelo | Contactos | Cobertura | Precisión | F1 | PR-AUC | ROC-AUC |
|---|---:|---:|---:|---:|---:|---:|
| Random Forest | 749 | **0,708** | 0,306 | 0,403 | 0,394 | 0,815 |
| Regresión logística | 749 | 0,652 | 0,282 | 0,371 | 0,374 | 0,772 |
| Regla cuenta propia, cupo completo | 749 | 0,448 | 0,191 | 0,252 | 0,163 | 0,616 |
| Regla solo cuenta propia (versión del informe) | 340 | 0,345 | 0,324 | 0,303 | 0,163 | 0,616 |
| Azar (media de 500 sorteos) | 749 | 0,258 | 0,110 | 0,146 | 0,105 | 0,500 |
| Dummy (un solo orden al azar) | 749 | 0,229 | 0,097 | 0,129 | 0,103 | 0,500 |

Criterio de éxito del informe: cobertura ≥ 0,65. Se cumple con el Random Forest (0,708; media de
cinco semillas 0,700, mínimo 0,693) y, por poco, con la regresión logística. La cobertura ponderada por
`factor_anual` del Random Forest es 0,658. La mejora esperada de +30 puntos sobre la regla de
negocio se cumple contra la regla del informe (+36), pero no contra la regla con el cupo completo
(+26). La precisión por contacto (0,306) es tres veces la tasa base del universo evaluado (0,103).

| # | Hipótesis | Resultado |
|---|---|---|
| H1 | El Random Forest supera a la regresión logística | Se confirma: +5,6 puntos, IC 95 % [2,2; 9,1]; las cinco semillas quedan sobre la regresión logística |
| H2 | Excluir `categoria_ocupacion` cuesta menos de 3 puntos | No concluyente: cuesta 1,6 puntos, pero el IC 95 % [-1,6; 5,0] no descarta más de 3 |
| H3 | La regla de no repetición no reduce la cobertura | Se confirma: +3,4 puntos, IC 95 % [0,3; 6,6] |
| H4 | La partición temporal da menos cobertura que la aleatoria | No concluyente: +2,0 puntos sobre las mismas 596 personas, IC 95 % [-2,9; 7,8] |

Una hipótesis se confirma solo si el valor puntual va en el sentido previsto y el intervalo
bootstrap pareado lo respalda completo.

Controles de sensibilidad:

- Recortar las jornadas en 84 horas no cambia ningún contacto.
- Sin `mes`, la variable de control que se agregó respecto del informe, la cobertura baja a 0,693.
  Esa diferencia es del tamaño de la variación entre semillas.

## Cómo ejecutar

Local, desde la raíz del repositorio:

```powershell
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
.venv\Scripts\jupyter lab IEI097_Proyecto_Final_G01.ipynb
```

Colab: el botón *Open in Colab* abre el notebook. Como el repositorio es privado, la primera vez
Colab pide autorizar GitHub con la opción «Include private repos», y solo funciona para cuentas con
acceso al repositorio. El botón no trae `datos/`: la primera celda clona con un token de GitHub guardado
en Colab Secrets como `GITHUB_TOKEN` y luego quita el token de la configuración del clon. Después
se ejecuta Entorno de ejecución → Reiniciar sesión y ejecutar todo. Colab usa sus propias versiones
de las librerías, que pueden mover levemente las cifras. El notebook verifica el SHA-256 del CSV
antes de cargarlo.

## MLflow

El experimento `IEI097-G01` tiene 18 runs:

- un run por modelo (`dummy-most-frequent`, `logistica-balanceada`, `random-forest-balanced`), con
  parámetros, métricas, etiquetas, matriz de confusión, protocolo JSON y el modelo ajustado como
  *logged model*;
- runs anidados por cada combinación de hiperparámetros de la búsqueda (3 de la regresión logística y 4 del
  Random Forest) y por cada semilla de la réplica del Random Forest (5);
- tres runs de referencia sin modelo: las dos versiones de la regla de cuenta propia y el azar.

Para abrir la interfaz desde la raíz del repositorio:

```powershell
mlflow ui --backend-store-uri sqlite:///mlflow.db --port 5050
```

El puerto 5000 está ocupado por un servicio de Windows, por eso se usa 5050. Las rutas de
artefactos quedan relativas a la raíz del repositorio, así que la interfaz debe abrirse desde ahí.
Los modelos ajustados (`mlruns/*/models/`, unos 18 MB) no se suben al repositorio: la interfaz los
lista, pero sus archivos aparecen recién al ejecutar el notebook. Los runs, las métricas y los
artefactos (gráficos y protocolo) sí están versionados.

La celda de MLflow reconstruye `mlflow.db` y `mlruns/` desde cero en cada ejecución. Hay que cerrar
la interfaz antes de reejecutarla, porque en Windows la base queda bloqueada mientras está abierta.

## Datos

Extracto de elaboración propia sobre los microdatos de la Encuesta Nacional de Empleo del INE,
filtrado a la rama 10, Información y comunicaciones. Los registros provienen de cuatro archivos,
uno por año de 2022 a 2025, y conservan los cuatro trimestres móviles no traslapados de cada año
(centrados en febrero, mayo, agosto y noviembre).

| Dato | Valor |
|---|---|
| Filas × columnas | 8.400 × 25 |
| Personas | 4.260 |
| Trimestres | 16 (4 por año) |
| Tasa de informalidad | 9,61 % simple, 7,39 % ponderada |
| Fuente | INE, ENE, microdatos |
| Licencia | CC BY-SA 4.0 |
| SHA-256 | `A0CB66839DC9D00C4252F6A030B42C59600355769C2EBE98D4B60FC5389C43C3` |

`tipo_area` solo trae los códigos 1 (ciudad) y 3 (rural). `educacion_cine` es una recodificación
de 0 a 6 del extracto, no los niveles 0 a 8 de la CINE 2011.

**Desviación respecto del informe.** El informe (sección 7) comprometía no distribuir el extracto
con `id_persona`. El repositorio es privado, se comparte solo con el equipo y el docente, e incluye
el extracto con ese identificador para que se puedan reproducir la validación agrupada y la regla
de contacto. El identificador es seudónimo: no se muestra en las salidas, los resultados se
reportan agregados, no se intenta identificar a nadie y el extracto se elimina al cierre del
semestre.
