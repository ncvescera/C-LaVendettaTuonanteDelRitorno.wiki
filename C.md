Ecco le principali funzioni che ho usato per scrivere questo codice!
# STRCMP
`int strcmp(const char *s1, const char *s2);`

Questa funzione permette di confrontare 2 stringhe e restituisce:
* un intero minore di 0 se s1 è minore di s2
* un intero maggiore di 0 se s1 è maggiore di s2
* 0 se s1 e s2 sono uguali

# STRLEN
`size_t strlen(const char *s);`

Questa funzione restituisce la lunghezza di una stringa.
# FOPEN
`FILE *fopen(const char *path, const char *mode);`

Questa funzione consente di aprire un file con le seguenti modalità:
* r ---> lettura
* w ---> scrittura, se il file non esiste viene creato
* rb --> lettura binaria
* wb --> scrittura binaria, se il file non esiste viene creato

#FSCANF
`int fscanf(FILE *stream, const char *format, ...)`

Questa funzione permette di leggere un imput da un file.
#GETENV
`char *getenv(const char *name)`

Questa funzione permette di leggere una variabile d'ambiente, nel miio caso "QUERY_STRING" e ritorna un puntatore a char.
#SSCANF
`int sscanf(char *s, char *format, punt1, punt2, ...)`

Con questa funzione possiamo formattare ciò che restituisce getenv() per convertirlo in una stringa.

#FSEEK
`PROTOTIPO`

Questa funzione permette di accedere casualmente ad un file e posizionarsi in qualunqe posizione al suo interno. 

In questoprogramma è stata usata per posizionarsi in cima al file.
[DA FINIRE]

#ORDINADATI
`PROTOTIPO`

Questa funzione implementa l'algoritmo bubbleSort per ordinare un vettore di record.[DA FINIRE]