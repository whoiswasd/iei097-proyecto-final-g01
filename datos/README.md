# Extracto de la Encuesta Nacional de Empleo

## Fuente

Encuesta Nacional de Empleo (ENE) del Instituto Nacional de Estadísticas de Chile, microdatos
2022-2025.

- Portal: https://www.ine.gob.cl/estadisticas/sociales/mercado-laboral/ocupacion-y-desocupacion
- Sección: Microdatos de la ENE.
- Archivos de origen: `ano-2022 (1).csv`, `ano-2023 (1).csv`, `ano-2024 (1).csv` y `ano-2025.csv`.
- Licencia: CC BY-SA 4.0.

## Construcción del extracto

1. Se descargaron los cuatro archivos anuales de microdatos de la ENE.
2. Se filtraron las personas ocupadas en la rama 10, Información y comunicaciones.
3. Se conservaron los cuatro trimestres móviles no traslapados de cada año, centrados en
   febrero, mayo, agosto y noviembre.
4. Se seleccionaron 25 variables y se conservó `archivo_origen` para poder auditar el archivo
   de procedencia.
5. Se verificó que no hubiera duplicados exactos ni duplicados de persona y trimestre.

El script de extracción no se incluye porque los nombres de columna cambian entre entregas de
microdatos. Los pasos anteriores permiten reconstruirlo; el SHA-256 de este archivo fija la
versión exacta que usa el notebook.

## Contenido

| Dato | Valor |
|---|---|
| Filas | 8.400 |
| Columnas | 25 |
| Personas | 4.260 |
| Años | 2022-2025 |
| Trimestres móviles | 16, con centro en 2, 5, 8 y 11 |
| Tasa de informalidad simple | 9,61 % |
| Tasa de informalidad ponderada | 7,39 % |

Variables:

`anio`, `mes`, `trimestre_central`, `id_persona`, `region`, `tipo_area`, `sexo`, `edad`,
`educacion_cine`, `grupo_ocupacional`, `categoria_ocupacion`, `formalidad`, `horas_habituales`,
`horas_efectivas`, `condicion_actividad`, `rama_economica`, `factor_anual`, `estrato`,
`conglomerado`, `horas_habituales_original`, `horas_efectivas_original`, `educacion_superior`,
`grupo_edad`, `grupo_jornada`, `archivo_origen`.

La variable `informal` no está en el archivo: el notebook la deriva de `formalidad == 2`.

## Verificación

```powershell
Get-FileHash datos\ene_informacion_comunicaciones_2022_2025.csv -Algorithm SHA256
```

El hash debe ser:

```
A0CB66839DC9D00C4252F6A030B42C59600355769C2EBE98D4B60FC5389C43C3
```

El notebook detiene la ejecución si el hash no coincide.

## Privacidad

`id_persona` es un identificador seudónimo. Se usa solo para agrupar la validación y aplicar la
regla de contacto; no se muestra en las salidas y los resultados se reportan agregados. El
repositorio es privado y el extracto se elimina al cierre del semestre. No se intenta identificar
a ninguna persona.
