# Primer Código de Análisis

Este código me ayudó a realizar gráficos de puntos, donde podía ver la curva que generaban el tamaño de los arreglos en función del tiempo que se demoraba en ejecutar.

```
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt

# Leer el archivo CSV
df = pd.read_csv('Mergesort_test2.csv')

# Reemplazar el valor 1 por NaN y eliminar filas con NaN

# Mostrar las primeras filas del DataFrame
print(df.head())

# Crear el gráfico de dispersión (solo puntos)
plt.figure(figsize=(10, 6))
plt.scatter(df['TamañoArreglo'], df['Tiempo'], color='b', marker='o')
plt.title('Gráfico de Datos')
plt.xlabel('Tamaño del Arreglo')
plt.ylabel('Tiempo de Ejecución (ms)')
plt.grid(True)
plt.show()

```
# Segundo Código de Análisis

Este código me ayudó a generar gráficos, sobre todo para los algoritmos de multiplicación cuadráticas, debido a que tenian el mismo tamaño de filas y columnas. El gráfico comparaba el tamaño de las matrices en función del tiempo que se demoraban en multiplicar.

``` import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

# Leer el archivo CSV
df = pd.read_csv('tiempos_multiplicacion10.csv')

# Ordenar los datos por tamaño
df = df.sort_values(by='Tamaño A')

# Obtener los tamaños y tiempos
tamanos = df['Tamaño A']
tiempos = df['Tiempo(ms)']

# Ajustar una curva cúbica
coeficientes = np.polyfit(tamanos, tiempos, 3)
polinomio = np.poly1d(coeficientes)
ajuste = polinomio(tamanos)

# Calcular el promedio del tiempo en base al ajuste cúbico
promedio_ajuste = np.mean(ajuste)

# Calcular el promedio del tamaño
promedio_tamano = np.mean(tamanos)

# Crear el gráfico
plt.figure(figsize=(12, 8))

# Graficar los puntos
plt.scatter(tamanos, tiempos, color='b', label='Datos Medidos', s=100)

# Graficar la curva cúbica ajustada
plt.plot(tamanos, ajuste, color='r', linestyle='--', label='Ajuste Cúbico')

# Agregar la línea de promedio del ajuste cúbico
plt.axhline(y=promedio_ajuste, color='g', linestyle='--', label=f'Promedio Ajuste Cúbico: {promedio_ajuste:.2f} ms')

# Agregar la línea de promedio del tamaño
plt.axvline(x=promedio_tamano, color='purple', linestyle='--', label=f'Promedio Tamaño: {promedio_tamano:.2f}')

# Agregar el valor numérico del promedio del ajuste cúbico
plt.text(tamanos.max(), promedio_ajuste, f'{promedio_ajuste:.2f} ms',
         horizontalalignment='left', verticalalignment='bottom', color='g', fontsize=12)

# Agregar el valor numérico del promedio del tamaño
plt.text(promedio_tamano, tiempos.max(), f'{promedio_tamano:.2f}',
         horizontalalignment='left', verticalalignment='bottom', color='purple', fontsize=12, rotation=90)

# Configurar la gráfica
plt.xlabel('Tamaño')
plt.ylabel('Tiempo (ms)')
plt.title('Tiempo de Ejecución en Función del Tamaño')
plt.legend()
plt.grid(True)

# Mostrar la gráfica
plt.show()

```
# Tercer Código de Análisis

Este código me ayudó a graficar multiplicaciones de matrices no cuadradas, y mi primer instinto fue graficar en base al producto de las matrices, sin embargo el tamaño de datos no aportaba para mostrar la tendencia cúbica del algoritmo, por lo que el código toma el mayor tamaño de matriz, por eso en el informe se ve el área de la curva rellenada.

```import pandas as pd
import matplotlib.pyplot as plt

# Leer el archivo CSV
df = pd.read_csv('tiempos_multiplicacion10.csv')

# Función para extraer el número de filas y columnas de una matriz dada en formato 'filasxcolumnas'
def extraer_filas(tamaño):
    filas, _ = map(int, tamaño.split('x'))
    return filas

def extraer_columnas(tamaño):
    _, columnas = map(int, tamaño.split('x'))
    return columnas

# Aplicar la función para obtener las filas y columnas de A y B
df['Filas A'] = df['Tamaño A'].apply(extraer_filas)
df['Columnas A'] = df['Tamaño A'].apply(extraer_columnas)
df['Filas B'] = df['Tamaño B'].apply(extraer_filas)
df['Columnas B'] = df['Tamaño B'].apply(extraer_columnas)

# Calcular el índice matricial más grande
df['Índice Máximo A'] = df[['Filas A', 'Columnas A']].max(axis=1)
df['Índice Máximo B'] = df[['Filas B', 'Columnas B']].max(axis=1)
df['Índice Máximo'] = df[['Índice Máximo A', 'Índice Máximo B']].max(axis=1)

# Graficar el tiempo en función del índice matricial más grande
plt.figure(figsize=(10, 6))

# Graficar el índice máximo (filas o columnas más grandes) vs Tiempo
plt.scatter(df['Índice Máximo'], df['Tiempo(ms)'], color='blue', label='Tiempo de Ejecución')

# Ajustar el gráfico
plt.title('Tiempo de Multiplicación de Matrices en función del Índice Matricial Más Grande')
plt.xlabel('Índice Matricial Más Grande (Máx de Filas o Columnas)')
plt.ylabel('Tiempo (s)')
plt.grid(True)
plt.legend()
plt.show()

 ```