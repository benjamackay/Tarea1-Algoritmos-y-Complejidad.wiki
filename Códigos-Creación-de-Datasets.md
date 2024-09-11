# Aclaración

Todos los algoritmos escriben en archivos ".csv" o excel más coloquialmente. Debido a que luego se quería analizar la data con .ipynb, usando las librerias numpy, matplotlib y pandas.

# Primer Generador de Dataset Para los Algoritmos de Inserción 

Este algoritmo me ayudó a crear todos los datasets de inserción, lo único que se fue modificando para generar distintos el numArrays, maxSize y los elementos que van dentro del array.

```
#include <iostream>
#include <vector>
#include <fstream>
#include <cstdlib> // Para std::rand y std::srand
#include <ctime>   // Para std::time

// Función para generar un arreglo de tamaño variable
std::vector<int> generateArray(int size) {
    std::vector<int> arr(size);
    for (int i = 0; i < size; ++i) {
        arr[i] = i; // Esto se fue modificando para crear arrays ordenadas y desordenadas
    }
    return arr;
}

int main() {
    std::srand(static_cast<unsigned>(std::time(0))); // Inicializa la semilla para números aleatorios

    std::vector<std::vector<int>> dataset;

    // Número de arreglos en el dataset
    const size_t numArrays = 100;
    const size_t maxSize = 1000000;

    // Genera arreglos de tamaños variados
    for (int i = 0; i < numArrays; ++i) {
        int size = std::rand() % maxSize + 1; // Tamaño aleatorio entre 1 y 10000
        dataset.push_back(generateArray(size));
    }

    // Abre el archivo para escribir el dataset
    std::ofstream file("dataset6.csv");
    if (!file) {
        std::cerr << "No se pudo abrir el archivo para escribir.\n";
        return 1;
    }

    // Escribe el dataset en el archivo
    for (const auto& arr : dataset) {
        file << arr.size() << '\n'; // Escribe el tamaño del arreglo
        for (int elem : arr) {
            file << elem << ' '; // Escribe cada elemento del arreglo
        }
        file << '\n'; // Nueva línea al final de cada arreglo
    }

    file.close();
    std::cout << "Dataset guardado en 'dataset.txt'.\n";

    return 0;
}
```

# Segundo Generador de Dataset Para los Algoritmos de Matrices

Este algoritmo me ayudo a crear matrices cuadradas, pudiendo cambiar el tamaño de las matrices, los números generados dentro y la cantidad de datos a generar

```
#include <iostream>
#include <vector>
#include <fstream>
#include <cstdlib>  // Para la generación de números aleatorios
#include <ctime>    // Para la semilla de random

using namespace std;

// Función para generar una matriz aleatoria de tamaño N x N
vector<vector<int>> generarMatriz(int N, int maxValor) {
    vector<vector<int>> matriz(N, vector<int>(N));
    for (int i = 0; i < N; ++i) {
        for (int j = 0; j < N; ++j) {
            matriz[i][j] = rand() % maxValor;  // Genera un número aleatorio entre 0 y maxValor-1
        }
    }
    return matriz;
}

// Función para guardar múltiples pares de matrices en un archivo .csv con tamaños aleatorios
void guardarEnCSV(int numMatrices, const string& nombreArchivo) {
    ofstream archivo(nombreArchivo);

    if (!archivo.is_open()) {
        cout << "No se pudo abrir el archivo para escritura." << endl;
        return;
    }

    srand(time(0));  // Semilla para la generación de números aleatorios

    archivo << "Tamaño,Matriz A,Matriz B" << endl;

    for (int idx = 0; idx < numMatrices; ++idx) {
        int N = 1 + rand() % 1000;  // Tamaño aleatorio entre 1 y 10
        int maxValor = 1000000;       // Valor máximo de los números en las matrices

        vector<vector<int>> A = generarMatriz(N, maxValor);
        vector<vector<int>> B = generarMatriz(N, maxValor);

        archivo << N << endl;  // Guardar tamaño de la matriz

        // Guardar matriz A
        for (const auto& fila : A) {
            for (size_t j = 0; j < fila.size(); ++j) {
                archivo << fila[j];
                if (j < fila.size() - 1) archivo << ",";
            }
            archivo << endl;
        }

        archivo << endl;

        // Guardar matriz B
        for (const auto& fila : B) {
            for (size_t j = 0; j < fila.size(); ++j) {
                archivo << fila[j];
                if (j < fila.size() - 1) archivo << ",";
            }
            archivo << endl;
        }

        archivo << endl << endl; // Línea en blanco para separar pares de matrices
    }

    archivo.close();
    cout << "Matrices guardadas en " << nombreArchivo << endl;
}

int main() {
    int numMatrices = 1000;  // Número de pares de matrices a generar
    string nombreArchivo = "matrices_dataset2.csv";
    guardarEnCSV(numMatrices, nombreArchivo);
    return 0;
}
```
# Tercer Generador de Dataset para Algoritmos de Multiplicación

Este algoritmo me ayudó a crear matrices no cuadradas, pudiendoi cambiar el tamaño de los arreglos, los números que iban dentro de los array y el número de matrices a generar

```
#include <iostream>
#include <vector>
#include <fstream>
#include <cstdlib>  // Para la generación de números aleatorios
#include <ctime>    // Para la semilla de random

using namespace std;

// Función para generar una matriz aleatoria de tamaño rows x cols
vector<vector<int>> generarMatriz(int rows, int cols, int maxValor) {
    vector<vector<int>> matriz(rows, vector<int>(cols));
    for (int i = 0; i < rows; ++i) {
        for (int j = 0; j < cols; ++j) {
            matriz[i][j] = rand() % maxValor;  // Genera un número aleatorio entre 0 y maxValor-1
        }
    }
    return matriz;
}

// Función para guardar múltiples pares de matrices en un archivo .csv con tamaños aleatorios
void guardarEnCSV(int numMatrices, const string& nombreArchivo) {
    ofstream archivo(nombreArchivo);

    if (!archivo.is_open()) {
        cout << "No se pudo abrir el archivo para escritura." << endl;
        return;
    }

    srand(time(0));  // Semilla para la generación de números aleatorios

    archivo << "FilasA,ColumnasA,FilasB,ColumnasB,Matriz A,Matriz B" << endl;

    for (int idx = 0; idx < numMatrices; ++idx) {
        int filasA = 1 + rand() % 500;   // Tamaño de filas de A aleatorio entre 1 y 100
        int columnasA = 1 + rand() % 500; // Tamaño de columnas de A aleatorio entre 1 y 100
        int filasB = columnasA;           // Filas de B deben ser iguales a las columnas de A
        int columnasB = 1 + rand() % 500; // Tamaño de columnas de B aleatorio entre 1 y 100

        int maxValor = 1000000;  // Valor máximo de los números en las matrices

        vector<vector<int>> A = generarMatriz(filasA, columnasA, maxValor);
        vector<vector<int>> B = generarMatriz(filasB, columnasB, maxValor);

        // Guardar dimensiones de las matrices
        archivo << filasA << "," << columnasA << "," << filasB << "," << columnasB << endl;

        // Guardar matriz A
        for (const auto& fila : A) {
            for (size_t j = 0; j < fila.size(); ++j) {
                archivo << fila[j];
                if (j < fila.size() - 1) archivo << ",";
            }
            archivo << endl;
        }

        archivo << "---" << endl;  // Separador entre matrices

        // Guardar matriz B
        for (const auto& fila : B) {
            for (size_t j = 0; j < fila.size(); ++j) {
                archivo << fila[j];
                if (j < fila.size() - 1) archivo << ",";
            }
            archivo << endl;
        }

        archivo << "===" << endl;  // Separador entre pares de matrices
    }

    archivo.close();
    cout << "Matrices guardadas en " << nombreArchivo << endl;
}

int main() {
    int numMatrices = 3000;  // Número de pares de matrices a generar
    string nombreArchivo = "matrices_dataset_no_cuadradas7.csv";
    guardarEnCSV(numMatrices, nombreArchivo);
    return 0;
}

```
