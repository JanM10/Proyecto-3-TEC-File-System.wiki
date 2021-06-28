## Arreglos
En TEC File System, lso arreglos se implementan en los json, utilizados para la metadata de los archivos ingresados al sistema.

## Nodos
Se utilizan en el algoritmo de Huffman, el nodo contiene adentro un dato, la frecuencia y un puntero hacia el nodo izquierdo y derecho. Estos nodos son utilizados para el árbol binario de Huffman.

    struct Nodo{
        char dato;
        int frequiencia;
        Nodo *izquierda, *derecha;
    };


        Nodo* getNode(char dato, int freq, Nodo* izq, Nodo* der){
        Nodo* nodo = new Nodo();
 
        nodo->dato = dato;
        nodo->frequiencia = freq;
        nodo->izquierda = izq;
        nodo->derecha = der;

        return nodo;
    }