## Algoritmo de Huffman
El Algoritmo de Huffman es un algoritmo utilizado para construir códigos de Huffman, donde se pueden codificar _n_ cantidad de palabras a números binarios. En TEC File System, este algoritmo se utiliza para la codificación de las palabras ingresadas al sistema.


    void arbolHuffman(string texto){

    if (texto == CADENA_VACIA) {
        return;
    }


    unordered_map<char, int> freq;
    for (char ch: texto) {
        freq[ch]++;
    }


    priority_queue<Nodo*, vector<Nodo*>, comparar> pq;


    for (auto pair: freq) {
        pq.push(getNode(pair.first, pair.second, nullptr, nullptr));
    }


    while (pq.size() != 1)
    {
        Nodo* izquierda = pq.top(); pq.pop();
        Nodo* derecha = pq.top();    pq.pop();

        int sum = izquierda->frequiencia + derecha->frequiencia;
        pq.push(getNode('\0', sum, izquierda, derecha));
    }
