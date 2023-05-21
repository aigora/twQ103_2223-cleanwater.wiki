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


