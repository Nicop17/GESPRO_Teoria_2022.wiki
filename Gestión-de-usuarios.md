# Gestión de usuario

## Registrarse

| Identificador              |               1                |
|----------------------------|--------------------------------|
| Nombre                     | Registrarse                    |
| Descripción                | Los usuarios podrán registrarse en la aplicación introduciendo el DNI del usuario, un correo electrónico, un nombre de usuario y una contraseña|
| Condiciones de satisfacción|  
|                            |-Introducir DNI con 8 números y una letra|
|-El usuario tendrá que verificar su correo electrónico 
|-Nombre de usuario único que no esté registrado 
|- Contraseña con más de 8 caracteres, y al menos, una letra mayúscula, otra minúscula, un número y un símbolo|
| Estimación                 | 2,5 días                         |
| Dependencias               | + Que el DNI exista y sea válido, que sea mayor de edad + Que el correo electrónico exista + El nombre de usuario no está registrado + Contraseña introducida válida |


## Iniciar Sesión

| Identificador              |               2                |
|----------------------------|--------------------------------|
| Nombre                     | Iniciar sesión                 |
| Descripción                | Se podrá acceder a la función de iniciar sesión una vez se haya registrado el usuario en la aplicación. Cada vez que cierre la aplicación será necesario que el usuario inicie sesión|
| Condiciones de satisfacción| * El usuario tendrá que introducir su usuario y contraseña correctamente * El usuario introducido tiene que coincidir junto a su contraseña|
| Estimación                 | 1,5 días                         |
| Dependencias               | * El usuario se ha registrado previamente * Que el usuario y la contraseña sean del mismo usuario |

## Hacer Apuesta


| Identificador              |               3                |
|----------------------------|--------------------------------|
| Nombre                     | Hacer Apuesta                  |
| Descripción                | El usuario podrá crear una apuesta una vez haya iniciado sesión. El usuario podrá añadir el número de cuotas que este mismo quiera.                    |
| Condiciones de satisfacción| 1. El usuario tiene dinero introducido en la aplicación 2. El usuario establece el dinero apostado y la(s) cuota(s)               |
| Estimación                 | 3 días                         |