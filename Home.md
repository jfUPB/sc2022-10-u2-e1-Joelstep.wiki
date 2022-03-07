Welcome to the sc2022-10-u2-e1-Joelstep wiki!
###Sustentacion para el parcial N 2 de sistemas computacionales
## Aquí se encuentra el método y la explicación para mi solución del ejercicio, lamentablemente no logre completar la condición de los caracteres repetidos, así que lo deje a tiempo por lo menos con el sistema principal funcionando.

#Faltaba poco para la media noche, me encontraba enfrente de la pantalla de mi pc observando como se cargaba la ultima escena de mi parcial de rigging, quería descansar, pero ahora ,mañana, a la misma hora tendría que tener terminado el de sistemas computacionales, me pare y camine para descansar la mente, ahora si quería terminarlo tendría que terminar todas las lecturas y ejercicios, a eso dedicaría mayor parte de mi tiempo. Si me dieran 1 hora para salvar el mundo, dedicaría 50 min a analizar el problema -Albert Einstein.

#Ya terminadas las lecturas y ejercicios pase a la acción, y me dedique a pensar la mejor forma para las funciones:
#1.Analice primero la estructura del código, donde empezaba a copilar, donde llamaba las funciones y como lo hacia, y de allí pasaba a la función para ver como estaba estructurada y funcionaba
#2.Ahora sabiendo como se conectaba el código, me dedique a escribir las funciones, cabe resaltar que como muestran los push, hice varios intentos de formas, un tanto, perdidas, pues no entendía muy bien algunos conceptos y me dedique a escribir de maneras sencillas, ya después da varios errores y repasadas a las lecturas fue que me di cuenta que me faltaba crear las variables en el HEAP, dure como 2 horas usando variables locales e intentando que funcionara así
#3.Despues de entender como funcionaba el Malloc, sobrescribí las estructuras para que concordaran con él, cabe resaltar que también me ayudo a entender como funcionaban los otros datos graciass al resto del código.
#4.Ahora me tocaba ver si funcionaba, antes hice pruebas con el depurador y ahora las seguía haciendo, hacia push poco a poco para ver si pasaba los vectores de prueba, ya tenia las funciones hechas y estaba puliendo como estaban escrita
#5.Faltaba poquitico para las 12 y no me quería pasar las pruebas de elementos repetidos, ya había hecho push varias veces, y sin darme cuenta ya se había pasado, dure hasta poco mas de la 1 am intentando que funcionara con los arreglos iguales y elementos repetidos, pero al ver la hora lo deje, sobrescribí el código para que estuviera como el push mas bueno que salió antes(el que todo funcionaba menos los repetidos) y lo deje como el push final

#ahi lo tiene profesor, mi proceso, lamento no haber completado todo al cien por cien, abajo dejo la explicación del código, muchas graciasss y feliz día.

#include <stdio.h>
#include <string.h>
#include <stdlib.h>

#ifdef DOLOG
#define LOG(...) fprintf(log, __VA_ARGS__);
#else
#define LOG(...)
#endif

struct array
{
    int *pdata;
    int size;
};

void printArray(struct array *parr)
{
    for (int i = 0; i < parr->size; i++)
    {
        printf("%d ", parr->pdata[i]);
    }
    printf("\n");
}

void getArray(struct array *parr)
{
    //printf("Introdusca el tamaño por favor:) \n"); #Añadido que después quite por los vectores
    scanf("%d", &(parr->size));                      #Recibe la entrada del teclado, y lo almacena en la dirección del size
    int *arr = malloc(sizeof(int)* parr->size);      #Crea y reserva un arr en el HEAP con el tamaño que pedimos anteriormente

    for(int i = 0; i < parr->size; i++)              #Ciclo for para recibir los datos del arreglo
    {
        scanf("%d", &arr[i]);
    }

    parr->pdata = arr;                               #Almacenar la dirección del arreglo en el array parr
}

void arrayCommon(struct array *arrIn1, struct array *arrIn2, struct array *arrOut)
{
    int lib = 0;                                    #Contador de tamaño repetidos
    for (int i = 0; i < arrIn1->size; i++)          #Ciclo para verificar cuales enteros están repetidos, uno por uno
    {
        for (int j = 0; j < arrIn2->size; j++)
        {
            int t = arrIn1->pdata[i];

            int f = arrIn2->pdata[j];

            if(t==f)                                 #verificaion de igualdad(cree variables así para que me fuera mas fácil revisarlas en el depurador)
            {
                lib++;                               #Aumenta el tamaño de repetidos
            }
        }
    } 
    arrOut->size = lib;                              #Guarda el tamaño
    int *arrC = malloc(sizeof(int)* arrOut->size);   #Crea y reserva
    int a = 0;                                       #Contador de enteros
    
    for (int i = 0; i < arrIn1->size; i++)           #Ciclo de nuevo para ingresar los datos iguales
    {
        for (int j = 0; j < arrIn2->size; j++)
        {
            int t = arrIn1->pdata[i];

            int f = arrIn2->pdata[j];
            

            if(t==f)
            {
                if(a>lib)                                   #Condicion para romper el ciclo en caso de que ya se haya pasado el tamaño del arreglo
                {
                    break;
                }
                    arrC[a] = arrIn1->pdata[i];             #Guarda cualquiera de los dos enteros repetidos en el arreglo
                    a++;
                
            }
        }
    }
    arrOut->pdata = arrC;                                    #Recibe la dirección 
}

void freeMemory(struct array *arr1, struct array *arr2, struct array *arr3)
{
    free(arr1->pdata);
    free(arr1);

    free(arr2->pdata);
    free(arr2);

    free(arr3->pdata);
    free(arr3);
}

int main(void)
{

#ifdef DOLOG
    FILE *log = fopen("log", "w");
    if (log == NULL)
    {
        perror("log file creation fails: ");
        return EXIT_FAILURE;
    }
#endif

    char commandBuf[64];

    LOG("creating an object for each array\n");

    struct array *arr1 = malloc(sizeof(struct array) * 1);
    initArray(arr1);
    struct array *arr2 = malloc(sizeof(struct array) * 1);
    initArray(arr2);    
    struct array *arr3 = malloc(sizeof(struct array) * 1);
    initArray(arr3);


    LOG("Init command loop\n");

    while (fgets(commandBuf, sizeof(commandBuf), stdin) != NULL)
    {
        commandBuf[strlen(commandBuf) - 1] = 0;

        if (strncmp(commandBuf, "arr1", strlen("arr1")) == 0)
        {
            LOG("getting array1\n");
            getArray(arr1);
        }
        else if (strncmp(commandBuf, "arr2", strlen("arr2")) == 0)
        {
            LOG("getting array2\n");
            getArray(arr2);
        }
        else if (strncmp(commandBuf, "printArr1", strlen("printArr1")) == 0)
        {
            LOG("printing arr1\n");
            printArray(arr1);
        }
        else if (strncmp(commandBuf, "printArr2", strlen("printArr2")) == 0)
        {
            LOG("printing arr2\n");
            printArray(arr2);
        }
        else if (strncmp(commandBuf, "compare", strlen("compare")) == 0)
        {
            LOG("Compare arrays\n");
            arrayCommon(arr1, arr2, arr3);
        }
        else if (strncmp(commandBuf, "printResult", strlen("printResult")) == 0)
        {
            LOG("printing compare result\n");
            printf("%d\n", arr3->size);
            if (arr3->size != 0)
            {
                printArray(arr3);
            }
        }
        else if (strncmp(commandBuf, "exit", strlen("exit")) == 0)
        {
            LOG("running exit command\n");
            freeMemory(arr1,arr2,arr3);
            break;
        }
    }

    return EXIT_SUCCESS;
}