La memoria estatica es la memoria donde ser guardan las constantes,variables, funciones etc.
Cuando se compila un programa, se hace una reserva de memoria para los elementos recien mencionados, y luego en tiempo de ejecucion se puede guardar informacion en dicha localidades de memoria.
Este tipo de memoria se utiliza cuando el tamaño de variable es conocido, por ej un arreglo con 5 elementos, una variable del tipo caracter o cualquier tipo aritmetico y la informacion se guarda en forma secuencial.
Una vez finalizado el programa esa memoria si libera.

En cambio la memoria dinamica, es una memoria que se reserva en tiempo de ejecución a traves de la función malloc en cualquier momento.
Para reservar memoria dinamica lo tenemos que hacer a traves de un puntero con la función malloc.
Este tipo de reserva se usa cuando no conocemos de entrada el tamaño de la variable que queremos declarar.
En este tipo de memoria la informacion se guarda direcciones aleatoreas.
Antes de finalizar el programa, el programador debe encargarse de liberar la memoria solicitada.

