# Análisis de Competencias y Salarios en Ciencia de Datos, utilizando DAX (Medidas, Parámetros y Power Query) con Power BI

![Dashboard](/Imagenes/1%20Dashboard.png)

## Introducción

Ejercicio de análisis de la la relación entre competencias, paises y salarios en el mercado de empleos de ciencia de datos. Apoyados de distintas funciones DAX.

## Habilidades Utilizadas:

- **Power Query (ETL)**
    - Se utilizó Power Query para limpiar, ordenar y agregar columnas al Modelo de Datos.

- **Visualizaciones:**
    - Se utilizaron visualizaciones varias para analizar y ver tendencias y comportamientos entre las variables, como número de competencias, salario y país.

- **Funciones DAX** 
    - Se utilizaron distintas funciones DAX para crear medidas explícitas para una mejor estructuración del dashboard.

- **Parámetros**
    - Se utilizó DAX para crear y modificar parámetros de valores y de campos.

- **Diseño de Dashboard:**
    - Se diseñó un dashboard intuitivo y atractivo, utilizando visualizaciones con el fin de contar la historia a través de la data de la mejor manera, utilizando DAX para personalizar y mejorar la presentación del dashboard asi como su funcionamiento.


## Analisis del Dashboard 

![Dashboard](/Imagenes/1%20Dashboard.png)

Se diseñó el dashboard buscando que sea intuitivo y fácil de visualizar y tener una imagen clara de la data que se está analizando así como los análisis realizados, contando así la historia y resumiendo la data para tener una idea mucho más clara de lo que está ocurriendo en este mercado. 

- **Matrix para Análisis Granular**

![Matrix](/Imagenes/3%20Matrix.png)

Se puede observar que no hay una relación directa entre el número de competencias con la media de salario anual, lo que indica que otros factores como experiencia y educación son importantes para el salario a devengar para alguien en ciencia de datos. En esta matriz se utilizaron cuatro funciones DAX para conformarla, **Job Count**,**Median Yearly Salary**,**Skill Count** y **Skills per Job**.


- **Dispersión entre trabajos y competencias** Utilizando una Scatter Chart.

![Scatter Chart](/Imagenes/4%20Scatter%20Chart.png)

Si bien se puede observar una tendencia a el alza entre la relación de competencias y salario, también podemos ver que no es estrictamente lineal.  En esta visualización se utilizaron las funciones DAX **Median Yearly Salary**, **Skills Per Job**

- **Media de Salaro Anual versus Media de Salario Anual de Estados Unidos** Utilizando una Clustered Bar Chart.

![Clustered Bar](/Imagenes/5%20Clustered%20Bar.png)


Se utilizó una gráfica de Barras Agrupadas para comparar la media del salario anual mundial versus la media del salario en estados unidos, agrupado por número de competencias. Podemos observar que la media de estados unidos es muy parecida a la mundial, con menores diferencias. En esta visualización se utilizaron las funciones DAX **Median Yearly Salary**,
**Median Yearly Salary US**

Utilizando esta misma gráfica y comparación agregamos  parámetros de valores utilizando DAX **Select Distribution Rate** y una función DAX **Median Year Salary Take-Home Pay** para calcular el salario - la deducción y obtener el líquido a recibir.

![Numeric Parameter 1](/Imagenes/8%20Numeric%20Parameter%201.png)

Aquí podemos observar que el parámetro numérico a deducir es 0.10, así que el valor del líquido a recibir es mas alto.

![Numeric Parameter 2](/Imagenes/9%20Numeric%20Parameter%202.png)

Aquí colocamos el parámetro con un valor de 0.40 por lo que el líquido a recibir es mucho menor.

- **Parámetros de Campo en gráfica de Barras** Utilizando parámetros de campo DAX.

Se crearon dos parámetros de campo para crear una combinación muy dinámica de gráfica, en la cual con una sola visualización podemos tener varias combinaciones de datos. Estos parámetros DAX son **Select Category** para el eje Y y **Select Measure** para el eje X.

![Fields Parameters 1](/Imagenes/6%20Fields%20Parameters%201.png)

Podemos observar una de las multiples opciones que nos da este tipo de combinación de parámetros, en este caso teniendo una selección y por ende visualización de conteo de trabajos por tipo de trabajo.

![Fields Parameters 2](/Imagenes/7%20Fields%20Parameters%202.png)

En esta segunda selección observamos el resultado de media de salario anual por compañia.


## DAX: Medidas, Parámetros y Power Query

- **Funciones (Medidas)**

Anteriormente mencionamos las funciones (medidas) DAX que se crearon para las visualizaciones y cálculos, aquí quedan definidas:

**Job Count**

![Job Count](/Imagenes/10%20Job%20Count.png)

**Median Yearly Salary**

![Median Yearly Salary](/Imagenes/11%20Median%20Yearly%20Salary.png)

**Skill Count**

![Skill Count](/Imagenes/12%20Skill%20Count.png)

**Skills per Job**

![Skills per Job](/Imagenes/13%20Skills%20per%20Job.png)

**Median Yearly Salary US**

![Median Yearly Salary US](/Imagenes/14%20Median%20Yearly%20Salary%20US.png)

**Median Yearly Salary Take-Home Pay**

![Median Yearly Salary Take-Home Pay](/Imagenes/23%20Median%20Yearly%20Salary%20Take-Home%20Pay.png)

- **Parámetros**

Se utilizaron los siguientes parámetros DAX

**Select Category**

![Select Category](/Imagenes/15%20Select%20Category.png)

**Select Measure**

![Select Measure](/Imagenes/18%20Select%20Measure.png)

**Select Deduction Rate**

![Select Deduction Rate](/Imagenes/16%20Select%20Deduction%20Rate.png)

**Select Deduction Value**

![Select Deduction Value](/Imagenes/17%20Select%20Deduction%20Value.png)

- **Power Query**

Se utilizaron distintias funciones para limpiar y formatear la data, aquí dos ejemplos.

Se colocó mayúscula a cada palabra en el campo de Skills

![Clean](/Imagenes/21%20Clean.png)

Se utilizó la función Trim para eliminar espacios en blanco antes y después del valor en el tipo de trabajo.

![Clean 2](/Imagenes/22%20Clean%202.png)

Se agregó una columna calculada para ajustar el salario por hora a anual.

![Multiplication](/Imagenes/21%20Multiplication.png)

## Esquema

Se utilizó para todas las visualizaciones y cálculos del dashboard un esquema de estrella, con una tabla de data con varias tablas de dimensiones relacionadas.

![Star Source](/Imagenes/20%20Star%20Source.png)

Podemos observar la fuente de datos.

![Star](/Imagenes/19%20Star.png)

Y el esquema/modelo de estrella con sus relaciones.

