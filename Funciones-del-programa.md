### Registrarse
Lo primero que nos va a aparecer cuando ejecutemos el programa van a ser dos opciones: Registrase (si es la primera vez que lo usas) o Iniciar sesión (si es la segunda vez o más que usas el programa.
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
