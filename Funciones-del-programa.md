### Registrarse
Lo primero que nos va a aparecer cuando ejecutemos el programa van a ser tres opciones: Registrase (si es la primera vez que lo usas), Iniciar sesión (si es la segunda vez o más que usas el programa) o Salir del programa.
En la opción de registrarse, por la que alguna vez pasaremos todos alguna vez, lo primero que tendrás que elegir es un nombre y una contraseña para que así quede guardado en el fichero de usuarios.txt y la próxima vez que lo uses no tengas que volver a registrarte.
```
printf("Introduzca su nombre de usuario o salir si quiere salir:\t");
fflush(stdin);
gets(usuarios[i].nombre);
printf("Introduzca su contrasenya:\t");
fflush(stdin);
gets(usuarios[i].contrasennya);
```
Aun así, queda una opción, y es que el nombre de usuario que elijas ya esté en uso, por lo que no podrias usarlo y tendrías que cambiar de nombre.
```
                for(a=0;a<numeroUsuarios;a++){ 
                    
                    for(j=0;j<i;j++){ //en este caso estaremos comparando el nuevo usuario con los ya existentes
                        if(strcmp(usuarios[i].nombre,usuarios[j].nombre)==0){
                            printf("El nombre de usuario escogido ya existe. Por favor elija otro:\t");
                            fflush(stdin);
                            gets(usuarios[i].nombre);
                        }
                    }
                }
```
### Inicio de sesión
En la opción de iniciar sesión, lo que nos va a pedir el programa va a ser el nombre de usuario y la contraseña utilizados cuando el usuario se registro en el programa. En el caso de que el usuario o la contraseña no estén guardados en el fichero por no haberse registrado antes, o que sean incorrectos, nos saltará un mensaje indicándonoslo y nos dará la opción de intentarlo otra vez, o si lo necesitamos salir del programa para volver a entrar y registrarse.

`printf("El nombre de usuario o la contrasennya introducidos ha sido incorrecto, por favor introduzcalos de nuevo.\n");`

### Consultar datos

Una vez iniciado la sesión y haber guardado tus datos en el fichero de usuarios.txt, el propio programa de dará cinco opciones distintas: Consultar los datos ya introducidos, Añadir más datos al fichero, Obtener la media de los parámetros, Acerca de la aplicación, o Información sobre los parámetros.

Si elegimos la opción de Consultar los datos, en este caso la opción 1, el programa nos abrirá el fichero de parámetros.txt, el cual está organizado por Distrito, y para Distrito de Madrid, tenemos distintas propiedades del agua como puede ser el pH, la Conductividad, la Turbidez, los Coliformes, y la Temperatura a la que se encuentra. 

Esta opción es la indicada si tu intención es investigar que Distrito de Madrid tiene un agua de mejor calidad, si tu Distrito tiene un agua de alta calidad, o simplemente si te interesa la calidad del agua de Madrid.
```
            for (i = 0; i < numParametros; i++) {
                printf("Distrito: %s\n", parametros[i].distrito);
                printf("pH: %.2f\n", parametros[i].ph);
                printf("Conductividad: %.2f\n", parametros[i].conductividad);
                printf("Turbidez: %.2f\n", parametros[i].turbidez);
                printf("Coliformes: %d\n", parametros[i].coliformes);
                printf("Temperatura: %.2f\n", parametros[i].temperatura);
                printf("\n");
            }
```

### Añadir datos

La opción número dos consiste en añadir datos al fichero de parametros.txt, para ello introducimos una función para poder introducir los datos que queramos. Para poder utilizar esta opción, debes de saber de que Distrito es la fuente de la cual has cogido el agua que has analizado; una vez has puesto el distrito tienes que ir rellenando los datos pedidos, que en este caso son el pH, la conductividad, la turbidez, los coliformes y la temperatura. 

Esta opción es la indicada si eres un experto, si te dedicas al mundo del análisis del agua, o si eres un ayudante de los distintos investigadores que quieren saber la calidad del agua, y para ello utilizan este programa porque ayuda a observar los datos obtenidos por otros investigadores y a compararlos con los tuyos, a hacer la media entre ellos y obtener un valor medio, o añadir tus propios datos para que otra gente pueda comprobarlos.
```
            i=0;
            printf("Distrito:\t");
            fflush(stdin);
            gets(parametros[i].distrito);
            printf("pH:\t");
            fflush(stdin);
            scanf("%f", &parametros[i].ph);
            printf("Conductividad:\t");
            fflush(stdin);
            scanf("%f", &parametros[i].conductividad);
            printf("Turbidez:\t");
            fflush(stdin);
            scanf("%f", &parametros[i].turbidez);
            printf("Coliformes:\t");
            fflush(stdin);
            scanf("%d", &parametros[i].coliformes);
            printf("Temperatura:\t");
            fflush(stdin);
            scanf("%f", &parametros[i].temperatura);
```

### Media de los parámetros

En esta opción se muestra por pantalla la media de los parámetros existentes en el fichero, para ello comprobamos que el fichero de donde vamos a leer los datos funcione correctamente. Una vez comprobado declaramos un vector por cada variable a calcular en el que vamos a almacenar los valores correspondientes a cada uno de ellos.
```
           float phTotal=0, conducTotal=0, turbTotal=0, tempTotal=0;
            float phTot[numParametros],condTot[numParametros],turbTot[numParametros],tempTot[numParametros];
```
A continuación, procedemos a recorrer el vector y a sumar cada uno de los valores. El sumatorio total de cada vector quedará guardado en otra variable que será dividida entre el numero de elemento danto lugar a la media.
```
            for (i = 0; i < numParametros; i++) {
                phTot[i]=parametros[i].ph;
                condTot[i]=parametros[i].conductividad;
                turbTot[i]=parametros[i].turbidez;
                tempTot[i]=parametros[i].temperatura;
                
            }
``` 


### Acerca del programa

La cuarta opción, trata de que se sepa un poco más de la historia de nuestro programa, todo lo que hay detrás, y como pensamos que ayuda la información dada en nuestro programa a los demás ciudadanos, he aquí un ejemplo:
```
void imprimirInfo(){
    printf("CLEAN WATER\n\nÂ¡Bienvenidos a CleanWater!\n Somos una pagina web dedicada a recopilar datos sobre la calidad del agua en los distintos distritos de Madrid. Nuestra mision es proporcionar informacion precisa y actualizada sobre el estado del agua en cada area, para que los ciudadanos puedan tomar decisiones informadas sobre su consumo y uso.\n")
}
```

### Información de los parámetros

La quinta opción consiste en dar información sobre los parámetros que puedes anotar en este programa, así como su definición, para que sirve, y como afecta a los ciudadanos que toman un agua de baja calidad.

### Salir

La sexta y última opción del programa.






