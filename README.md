RELATÓRIO – ALGORITMOS DE ORDENAÇÃO EM
C
1. Introdução
Este trabalho teve como objetivo implementar e analisar diferentes algoritmos de ordenação na
linguagem C. Foram desenvolvidos seis algoritmos clássicos e realizados testes comparativos de
desempenho.
2. Algoritmos Implementados
• Bubble Sort
• Selection Sort
• Insertion Sort
• Quick Sort
• Merge Sort
• Shell Sort
Cada algoritmo foi implementado em uma função separada dentro do arquivo sorting_algorithms.c.
Também foi criada uma função auxiliar printArray() para exibir os arrays antes e depois da
ordenação.
3. Metodologia de Testes
• Arrays de 100 elementos
• Arrays de 1000 elementos
• Arrays de 10000 elementos
Os vetores foram preenchidos com números aleatórios usando a função rand(). Para medir o
desempenho, foi utilizada a função clock() da biblioteca .
4. Resultados Obtidos
• Bubble Sort apresentou desempenho lento em arrays grandes.
• Selection Sort também apresentou tempo elevado.
• Insertion Sort teve desempenho razoável para arrays pequenos.
• Quick Sort apresentou excelente desempenho.
• Merge Sort também apresentou ótimo desempenho.
• Shell Sort apresentou desempenho intermediário.
5. Comparação de Complexidade
Algoritmos com complexidade O(n²):
• Bubble Sort
• Selection Sort
• Insertion Sort
Algoritmos com complexidade O(n log n):
• Quick Sort
• Merge Sort
Quick Sort apresentou o melhor tempo médio de execução.
6. Conclusão
Foi possível observar claramente a diferença de desempenho entre algoritmos quadráticos e
algoritmos O(n log n). Para grandes volumes de dados, Quick Sort e Merge Sort são mais
eficientes e recomendados.
