# Explicación del Algoritmo

# Código Implementado en C++

```int partition(vector<int>& arr, int low, int high) {
    int pivot = arr[high]; // Usar el último elemento como pivote
    int i = low - 1;

    for (int j = low; j <= high - 1; j++) {
        if (arr[j] <= pivot) {
            i++;
            swap(arr[i], arr[j]);
        }
    }

    swap(arr[i + 1], arr[high]);
    return i + 1;
}

void quickSort(vector<int>& arr, int low, int high) {
    if (low < high) {
        int pi = partition(arr, low, high);
        quickSort(arr, low, pi - 1);
        quickSort(arr, pi + 1, high);
    }
}


/*Opcional por si se quiere usar un cout*/
void printQuickSort(const vector<int>& arr){
    for(int i : arr){
        cout << i << " ";
    }
    cout << endl;
}