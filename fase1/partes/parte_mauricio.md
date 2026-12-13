# Mauricio: relación entre Machine Learning y KDD, y comparación de enfoques

| | |
|---|---|
| Apartados | 4 y 6 |
| Archivo | `fase1/partes/parte_mauricio.docx` (si no puedes subirlo al repositorio, envíaselo a Víctor) |
| Avance | Enviar al grupo el diagrama KDD y la tabla de los 3 tipos de aprendizaje apenas estén listos |
| Entrega | Lo antes posible, avisando en el grupo |

Antes de empezar, leer la sección 3 del `README.md`. El caso, la pregunta y la decisión metodológica ya están definidos y no se cambian.

## 4. Relación entre Machine Learning y metodología KDD

- [ ] **Figura: diagrama de flujo del proceso KDD** con las 5 etapas rotuladas: Selección, Preprocesamiento, Transformación, Minería de datos e Interpretación y evaluación. Cada etapa con una descripción de 1 o 2 líneas. Hacerlo en draw.io, PowerPoint o Canva, exportarlo como PNG y guardarlo como `fase1/partes/diagrama_kdd.png`.
- [ ] **Tabla: función del modelo en cada etapa**, aplicada al caso Iris:

  | Etapa | Función en el caso Iris |
  |---|---|
  | Selección | Se eligen las 4 medidas como características y la especie como variable objetivo |
  | Preprocesamiento | Se revisan los valores faltantes (0) y se trata el registro duplicado |
  | Transformación | Se escalan las 4 medidas y se codifica la especie |
  | Minería de datos | Se entrena el clasificador supervisado (fase posterior). Es la etapa donde actúa el Machine Learning |
  | Interpretación y evaluación | Se evalúa si el modelo identifica bien las especies y qué medidas las distinguen mejor |

- [ ] Un párrafo por etapa que desarrolle la tabla.
- [ ] Párrafo de cierre: el Machine Learning es el componente técnico de la etapa de minería de datos, y el proceso KDD es el marco completo que va desde los datos hasta el conocimiento.

## 6. Comparación de enfoques

- [ ] **Tabla de síntesis de los 3 tipos de aprendizaje**, con estas columnas: tipo, definición operativa, tipo de dato o señal, ejemplo típico y aplicación al caso Iris.
- [ ] **Comparación entre clasificación supervisada y clustering con K-means (k = 3)**: uso de la etiqueta, objetivo, cómo se evalúa el resultado y qué entregaría cada uno en el caso del vivero.
- [ ] **Justificación del descarte de K-means**: no usa la especie, que ya está disponible, y no garantiza que los 3 grupos coincidan con las 3 especies.
- [ ] **Justificación del descarte del aprendizaje por refuerzo**: no hay un agente que interactúe con un entorno ni recompensas en el tiempo; los datos son mediciones fijas.
- [ ] Cierre: por qué la clasificación supervisada es la opción que responde la pregunta analítica.

## Citas obligatorias en tu texto

- (Ruete, 2026a) al definir los tipos de aprendizaje.
- (Ruete, 2026b) al describir las etapas KDD.
- (Fayyad et al., 1996) al presentar el proceso KDD.

Si usas otra fuente, anótala al final de tu documento con su referencia completa.

## Formato

- Arial 11. Títulos numerados: "4. Relación entre Machine Learning y metodología KDD", "4.1 ...", "6. Comparación de enfoques", "6.1 ...".
- Tablas y figuras con título arriba ("Tabla 1. ...", "Figura 1. ...") y "Fuente: elaboración propia (2026)." abajo. Víctor ajusta la numeración al ensamblar.
- Redacción en tercera persona ("se selecciona", "se observa").
