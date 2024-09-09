# Explicación del Algoritmo

# Código Implementado en C++

```
void iterativoCubico(const vector<vector<int>>& A, 
                     const vector<vector<int>>& B, 
                     vector<vector<int>>& C, 
                     int N) {
    for (int i = 0; i < N; ++i) {
        for (int j = 0; j < N; ++j) {
            C[i][j] = 0;
            for (int k = 0; k < N; ++k) {
                C[i][j] += A[i][k] * B[k][j]; /*Aquí se nota el cambio con el algoritmo tradicional*/
            }
        }
    }
}