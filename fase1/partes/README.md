# Sumativa 1: Avance proyecto Fase 1, definición y orientación de la situación

**MCDI504 Machine Learning I · Grupo 5**
**Ponderación:** 33% · **Puntaje:** 81 pts · **1 intento**

El trabajo está dividido en 3 partes, una por integrante. Todas usan los mismos acuerdos base (sección 3), que no se cambian sin avisar al grupo. Víctor junta las partes en la plantilla institucional.

## Estado y pendientes

Cada uno avanza lo antes posible y avisa en el grupo cuando termine.

| Integrante | Apartados | Instrucciones | Estado | Qué falta |
|---|---|---|---|---|
| Víctor | Portada, índice, 1, 2, 3, 8, Referencias y carga del dataset en el notebook | `parte_victor.md` | Redactado (`parte_victor.docx`) y carga del dataset lista | Nombre del docente, plantilla institucional, ensamblaje y entrega |
| Mauricio | 4 y 6 | `parte_mauricio.md` | Sin iniciar | Diagrama KDD, tabla de función del modelo por etapa, tabla de los 3 tipos de aprendizaje, comparación con K-means y refuerzo. Entregar `parte_mauricio.docx` y `diagrama_kdd.png` |
| Nayadeth | 5, 7 y Anexos, más exploración en el notebook | `parte_nayadeth.md` | Sin iniciar | Completar el notebook desde `df.info()`, gráficos en `fase1/figuras/`, textos de los apartados 5 y 7, y anexos. Entregar `parte_nayadeth.docx` |

---

## 1. Qué hay que entregar

| Componente | Detalle |
|---|---|
| Informe PDF | En la plantilla institucional, tamaño carta, Arial o Calibri 11, APA 7 |
| Nombre del archivo | `MCDI504_S1_1_GRUPO5.pdf` (sin tildes, ñ ni símbolos, máx. 20 caracteres) |
| Notebook | `fase1/F1_Definicion.ipynb` en el repositorio |
| Repositorio | `MCDI504-proyecto-machine-learning`, con el link en el informe |
| Quién sube | Un solo integrante, por Canvas, en "Entrega de actividad" |

En esta fase **no se entrena ningún modelo**. Se define el problema, se elige el tipo de aprendizaje, se relaciona con KDD y se compara con alternativas.

---

## 2. Rúbrica (81 pts)

| N.° en el informe | Criterio | Pts | Responsable |
|---|---|---|---|
| — | Portada e índice | 3 | Víctor |
| 1 | Introducción y contextualización | 6 | Víctor |
| 2 | Definición de la problemática y objetivos | 6 | Víctor |
| 3 | Clasificación del tipo de aprendizaje | 9 | Víctor |
| 4 | Relación entre ML y metodología KDD | 6 | Mauricio |
| 5 | Notebook F1_Definicion.ipynb | 9 | Nayadeth |
| 6 | Comparación de enfoques y justificación de descarte | 9 | Mauricio |
| 7 | Documentación del proceso | 6 | Nayadeth |
| 8 | Conclusiones | 9 | Víctor |
| — | Uso de fuentes, citación y referencias | 9 | Víctor (listado) + todos (citas en su texto) |
| — | Anexos | 3 | Nayadeth |
| — | Formato institucional | 3 | Víctor |
| — | Ortografía y gramática | 3 | Todos, revisión final Víctor |

---

## 3. Acuerdos base (todos usan exactamente esto)

### 3.1 Dataset

- **Iris** (Fisher, 1936a), recomendado por el profesor en clase.
- Fuente oficial para citar: UCI Machine Learning Repository.
- Carga: `load_iris()` de scikit-learn, ya implementada en el notebook y guardada en `data/iris.csv`. Columnas: `sepal_length`, `sepal_width`, `petal_length`, `petal_width` y `especie`.
- **150 observaciones**, **4 características** numéricas continuas en cm: largo del sépalo, ancho del sépalo, largo del pétalo y ancho del pétalo.
- **Variable objetivo:** `especie`, categórica (discreta) con 3 clases: *setosa*, *versicolor* y *virginica*.
- Clases balanceadas: 50 observaciones por especie.
- 0 valores nulos y **1 registro duplicado**.

### 3.2 Contexto del caso

Un vivero dedicado a la venta de plantas ornamentales recibe ejemplares de iris sin identificar. Hoy la especie la determina un especialista mediante inspección visual, lo que es lento y depende de la disponibilidad de esa persona. El vivero ha registrado las medidas del sépalo y del pétalo de 150 ejemplares ya identificados y quiere saber si esas medidas permiten identificar la especie de forma automática.

### 3.3 Definición del problema

- **Problema:** identificar la especie de una flor de iris a partir de cuatro medidas morfológicas.
- **Pregunta analítica:** ¿Permiten las medidas de largo y ancho del sépalo y del pétalo identificar correctamente la especie de una flor de iris entre *setosa*, *versicolor* y *virginica*?
- **Objetivo general:** definir el enfoque de Machine Learning adecuado para clasificar la especie de flores de iris a partir de sus medidas morfológicas, en el marco de la metodología KDD.
- **Objetivos específicos:**
  1. Caracterizar el dataset Iris: variables, tipos de datos, calidad y distribución de la variable objetivo.
  2. Clasificar el tipo de aprendizaje según la naturaleza de los datos y el objetivo del problema.
  3. Relacionar el enfoque seleccionado con las etapas del proceso KDD.
  4. Comparar el enfoque seleccionado con enfoques alternativos y justificar su descarte.
- **Alcance:** la Fase 1 abarca la definición del problema, la exploración inicial y la elección del enfoque. El modelamiento y la evaluación quedan para las fases 2 a 4.

### 3.4 Decisión metodológica

- **Tipo de aprendizaje:** supervisado.
- **Tarea:** clasificación multiclase (3 clases).
- **Justificación:** los datos incluyen la etiqueta (`especie`) y el objetivo es predecir una variable categórica conocida.
- **Alternativa principal descartada:** no supervisado (clustering con K-means, k = 3). Podría agrupar flores parecidas, pero ignora la etiqueta disponible y no garantiza que los grupos coincidan con las especies.
- **Alternativa descartada:** aprendizaje por refuerzo. No hay un agente que interactúe con un entorno ni recompensas en el tiempo; los datos son observaciones estáticas.
- **Dentro del supervisado se descarta la regresión**, porque la variable objetivo no es numérica continua.

### 3.5 Lenguaje y entorno

Python 3 en Jupyter o Google Colab, con pandas, numpy, matplotlib, seaborn y scikit-learn.

### 3.6 Fuentes comunes (APA 7)

Cada uno cita en su texto las que use; Víctor arma el listado final. Como hay dos obras de Fisher de 1936, se distinguen como 1936a (dataset) y 1936b (artículo).

| Tipo exigido | Fuente |
|---|---|
| Material docente | Ruete, D. (2026a). *Introducción al Machine Learning* [Apunte]. Universidad Andrés Bello. |
| Material docente | Ruete, D. (2026b). *Relación entre ML y metodología KDD* [Apunte]. Universidad Andrés Bello. |
| Documentación técnica oficial | scikit-learn developers. (s.f.). *sklearn.datasets.load_iris*. scikit-learn. https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_iris.html |
| Documentación técnica oficial | pandas development team. (s.f.). *pandas documentation*. https://pandas.pydata.org/docs/ |
| Académica | Fayyad, U., Piatetsky-Shapiro, G., & Smyth, P. (1996). From data mining to knowledge discovery in databases. *AI Magazine, 17*(3), 37–54. |
| Académica | Fisher, R. A. (1936b). The use of multiple measurements in taxonomic problems. *Annals of Eugenics, 7*(2), 179–188. |
| Dataset | Fisher, R. A. (1936a). *Iris* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C56C76 |

También se pueden usar Alpaydin (2010) y Géron (2019), que vienen en la bibliografía de los apuntes. Quien los use, avisa a Víctor para sumarlos al listado.

### 3.7 Formato de lo que entrega cada uno

- Un documento Word con solo sus apartados, guardado en `fase1/partes/parte_<nombre>.docx`, con títulos numerados según esta tabla (subtítulos como 3.1, 3.2).
- Numeración del informe, igual para todos:

  | N.° | Apartado | Responsable |
  |---|---|---|
  | — | Portada e índice | Víctor |
  | 1 | Introducción y contextualización | Víctor |
  | 2 | Definición de la problemática y objetivos del proyecto | Víctor |
  | 3 | Clasificación del tipo de aprendizaje | Víctor |
  | 4 | Relación entre Machine Learning y metodología KDD | Mauricio |
  | 5 | Notebook F1_Definicion.ipynb | Nayadeth |
  | 6 | Comparación de enfoques | Mauricio |
  | 7 | Documentación del proceso | Nayadeth |
  | 8 | Conclusiones | Víctor |
  | — | Referencias | Víctor |
  | — | Anexos | Nayadeth |

- Tablas y figuras con título arriba ("Tabla 1. ...") y fuente abajo ("Fuente: elaboración propia (2026)"). La numeración final la ajusta Víctor al ensamblar.
- Citas en el texto en formato APA: (Ruete, 2026a), (Fayyad et al., 1996).
- Lenguaje técnico, en tercera persona impersonal ("se selecciona", "se observa").

---

## 4. Ensamblaje final (Víctor)

1. Juntar los tres documentos en la plantilla institucional, en orden: portada, índice, apartados 1 a 8, Referencias y Anexos.
2. Renumerar tablas, figuras y anexos de forma correlativa.
3. Actualizar el índice.
4. Revisar coherencia: mismo contexto, misma pregunta, mismos objetivos y misma decisión en todo el informe y en el notebook.
5. Revisar ortografía, tipografía (Arial o Calibri 11), títulos y márgenes.
6. Exportar como `MCDI504_S1_1_GRUPO5.pdf`, abrirlo para revisar y subirlo.

## 5. Orden de trabajo

1. Mauricio y Nayadeth trabajan en paralelo; ninguno depende del otro.
2. Mauricio comparte en el grupo el diagrama KDD y la tabla de los 3 tipos apenas los tenga, para revisarlos antes de cerrar su documento.
3. Cada uno sube su documento a `fase1/partes/` y avisa en el grupo.
4. Con ambas partes, Víctor ensambla, revisa y sube el PDF a Canvas.

## 6. Checklist antes de subir

- [ ] Portada con curso, docente, integrantes, grupo 5 y fecha
- [ ] Índice numerado y coherente con los apartados
- [ ] Contexto, pregunta analítica, objetivo general y específicos
- [ ] Tipo de aprendizaje con variable objetivo, tipo de datos y su relación
- [ ] Diagrama KDD con 5 etapas rotuladas y descripción de 1 o 2 líneas
- [ ] Función del modelo en cada etapa KDD
- [ ] Tabla de síntesis de los 3 tipos de aprendizaje
- [ ] Comparación con K-means y refuerzo, con justificación del descarte
- [ ] Notebook con salidas, en el repositorio, y link en el informe
- [ ] Tabla de decisiones y de correspondencia informe–notebook–repositorio
- [ ] Conclusiones con relación a KDD y proyección
- [ ] Mínimo 5 fuentes (2 docentes, 2 técnicas, 1 académica), citadas en el texto y en el listado APA 7
- [ ] Anexos referenciados desde el texto
- [ ] Arial o Calibri 11, tamaño carta, plantilla institucional
- [ ] Archivo `MCDI504_S1_1_GRUPO5.pdf`
