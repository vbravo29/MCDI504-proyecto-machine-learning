# Nayadeth: notebook, repositorio, documentación del proceso y anexos

| | |
|---|---|
| Apartados | 5, 7 y Anexos |
| Archivos | `fase1/F1_Definicion.ipynb` (ejecutado), `fase1/figuras/` y `fase1/partes/parte_nayadeth.docx` |
| Entrega | Lo antes posible, avisando en el grupo |
| Dudas del repositorio | Directo con Víctor |

Antes de empezar, leer la sección 3 del `README.md`. El caso, la pregunta y la decisión metodológica ya están definidos y no se cambian.

## Notebook `fase1/F1_Definicion.ipynb`

El archivo ya tiene los títulos y la carga del dataset funcionando (la hizo Víctor). Esa celda carga Iris desde scikit-learn, deja las columnas `sepal_length`, `sepal_width`, `petal_length`, `petal_width` y `especie` (con los nombres `setosa`, `versicolor` y `virginica`) y guarda `data/iris.csv`. No modificar esa celda; continuar desde `df.info()`.

Completar cada sección:

- [x] Encabezado: título, curso, grupo 5 e integrantes.
- [x] 1. Definición del problema y pregunta analítica (copiar de la sección 3.3 del README).
- [x] 2. Objetivo general y objetivos específicos.
- [x] 3. Estructura del flujo: las 5 etapas KDD y qué se hace en esta fase y en las siguientes.
- [x] 4. Código base:
  - `info()` y `describe()` (ya están las celdas, solo ejecutarlas);
  - nulos por columna (debe dar 0) y registros duplicados (debe dar 1);
  - conteo por especie (debe dar 50, 50 y 50);
  - gráficos: conteo por especie, boxplot de cada medida por especie y `pairplot` coloreado por especie. Guardar cada uno en `fase1/figuras/` como PNG.
- [x] 5. Correspondencia con el enfoque: celda de texto que explique que `especie` es la etiqueta, que es categórica con 3 clases y que por eso el enfoque es clasificación supervisada.
- [x] Reiniciar el kernel y ejecutar todo de corrido, para que queden las salidas guardadas.

## Repositorio

- [x] Subir el notebook ejecutado y `fase1/figuras/`. `data/iris.csv` ya está en el repositorio.
- [x] Un commit por avance, con mensajes que describan el cambio (por ejemplo, "Agrega exploración inicial de Iris"). El historial sirve como evidencia del apartado 7.

## 5. Notebook F1_Definicion.ipynb (texto del informe)

- [x] Descripción de la estructura del notebook, sección por sección.
- [x] Explicación del código base y de lo que muestra (dimensiones, tipos, nulos, duplicado y balance de clases).
- [x] Cómo el notebook refleja el enfoque elegido: la etiqueta, su tipo y la tarea de clasificación.
- [x] Ruta del notebook en el repositorio.

## 7. Documentación del proceso

- [x] **Tabla de decisiones técnicas** con columnas decisión, alternativa considerada y motivo. Incluir al menos: dataset, lenguaje y entorno, tipo de aprendizaje, tratamiento del registro duplicado (se define en la Fase 2) y estructura del repositorio.
- [x] **Cambios realizados durante la fase**, por ejemplo la elección de Iris tras la recomendación del profesor en clase.
- [x] **Tabla de correspondencia** con columnas apartado del informe, sección del notebook y archivo del repositorio.
- [x] Link al repositorio.

## Anexos

- [x] Anexo A: salida de `describe()`.
- [x] Anexo B: conteo por especie, nulos y duplicados.
- [x] Anexo C en adelante: los gráficos de `fase1/figuras/`.
- [x] Cada anexo con título y "Fuente: elaboración propia (2026)." Mencionarlos desde el texto de los apartados 5 y 7 ("ver Anexo A").

## Citas obligatorias en tu texto

- (scikit-learn developers, s.f.) al describir la carga del dataset.
- (pandas development team, s.f.) al describir la exploración con pandas.
- (Fisher, 1936a) al mencionar el dataset.

Si usas otra fuente, anótala al final de tu documento con su referencia completa.

## Formato

- Arial 11. Títulos numerados: "5. Notebook F1_Definicion.ipynb", "5.1 ...", "7. Documentación del proceso", "7.1 ...".
- Tablas y figuras con título arriba y "Fuente: elaboración propia (2026)." abajo. Víctor ajusta la numeración al ensamblar.
- Redacción en tercera persona ("se carga", "se observa").


## Estado del aporte al 13 de diciembre de 2026

Notebook ejecutado desde un kernel nuevo: 11 celdas de código sin errores. La celda de carga de Víctor y data/iris.csv se conservan sin cambios. El Word incluye los apartados 5 y 7 y los anexos A a E. Se exportaron siete PNG, tablas en fase1/tablas/ y el registro de ejecución en fase1/evidencias/ejecucion_f1.json. El aporte se registra en la rama desarrollo, después de actualizarla desde origin/desarrollo e incorporar el avance previo de Víctor existente en main. El ensamblaje institucional y la entrega del PDF corresponden a Víctor.
