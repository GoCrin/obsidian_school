Sortierverfahren können grundsätzlich in stabile und instabile Verfahren unterteilt werden. Bei stabilen Sortierverfahren wird die relative Reihenfolge von Elementen, die bezüglich der Ordnung gleich sind, nicht verändert. Bei Verfahren die ==in-place== arbeiten ist der Speicherplatz unabhängig von der Anzahl der zu sortierenden Elemente, wenn der Speicherplatz von der Anzahl der Elemente abhängig ist, arbeiten die Verfahren ==out-of-place==.

## Komplexität und Stabilität im Vergleich

| Algorithmus | Best-Case      | Average-Case   | Worst-Case     | stabil | in-place |
| ----------- | -------------- | -------------- | -------------- | ------ | -------- |
| Bubblesort  | O(n)           | O(n²)          | O(n²)          | ja     | ja       |
| Mergesort   | O(n \* log(n)) | O(n \* log(n)) | O(n \* log(n)) | ja     | nein     |
| Quicksort   | O(n \* log(n)) | O(n \* log(n)) | O(n²)          | nein   | ja       |

- [Mergesort studyflix](https://studyflix.de/informatik/mergesort-1324)
- [Quicksort studyflix](https://studyflix.de/informatik/quicksort-1322)
- [Quicksort ausprobieren](https://algorithmen-lernen.de/quicksort)
- [Merge ausprobieren](https://algorithmen-lernen.de/mergesort/)

