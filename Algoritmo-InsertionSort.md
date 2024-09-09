# Explicación Algoritmo

La siguiente función toma como parametros lo siguiente:

* Vector de enteros
* Un entero "n"

Donde n es el tamaño del arreglo de vectores. La idea de este algoritmo es sencilla, Partimos guardando en una variable llave el segundo elemento de nuestro arreglo y, además, guardamos el primer elemento en una variable j. Si j, que es nuestro primer elemento, es mayor que 0 y además es mayor que el segundo elemento

# Código en C++ del Algoritmo

```void insertionSort(vector<int> arr, int n){
    for(int i = 1; i < n; i++){
        int key = arr[i];
        int j = i - 1;

        while (j >= 0 && arr[j] > key){
            arr[j+1] = arr[j];
            j = j - 1;
        }
        arr[j+1] = key;
    }
}

//Opcional Por si se quiere agregar un cout
void printArreglo(int arr[], int n){
    for(int i = 0; i < n; i++){
        cout << arr[i] << " ";
    }
    cout << endl;
}