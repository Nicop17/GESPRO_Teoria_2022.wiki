# Gestión de usuario

## Registrarse

| Id                         |               1                |
|----------------------------|--------------------------------|
| Nombre                     | Registrarse                    |
| Descripción                | Los usuarios podrán registrarse en la aplicación introduciendo el DNI del usuario, un correo electrónico, un nombre de usuario y una contraseña|
| Condiciones de satisfacción| <ul><li>Introducir DNI con 8 números y una letra</li><li>El usuario tendrá que verificar su correo electrónico</li><li>Nombre de usuario único que no esté registrado</li><li>Contraseña con más de 8 caracteres, y al menos, una letra mayúscula, otra minúscula, un número y un símbolo</li></ul>|
| Estimación                 | 2,5 días                         |
| Dependencias               | <ul><li>Que el DNI exista y sea válido, que sea mayor de edad</li><li>Que el correo electrónico exista</li><li>El nombre de usuario no está registrado</li><li>Contraseña introducida válida</li></ul>|


## Iniciar Sesión

| Id                         |               2                |
|----------------------------|--------------------------------|
| Nombre                     | Iniciar sesión                 |
| Descripción                | Se podrá acceder a la función de iniciar sesión una vez se haya registrado el usuario en la aplicación. Cada vez que cierre la aplicación será necesario que el usuario inicie sesión|
| Condiciones de satisfacción| <ul><li>El usuario tendrá que introducir su usuario y contraseña correctamente</li><li>El usuario introducido tiene que coincidir junto a su contraseña</li></ul>|
| Estimación                 | 1,5 días                         |
| Dependencias               | <ul><li>El usuario se ha registrado previamente</li><li>Que el usuario y la contraseña sean del mismo usuario</li></ul>|

## Hacer Apuesta


| Id                         |               3                |
|----------------------------|--------------------------------|
| Nombre                     | Hacer Apuesta                  |
| Descripción                | El usuario podrá crear una apuesta una vez haya iniciado sesión. El usuario podrá añadir el número de cuotas que este mismo quiera.                    |
| Condiciones de satisfacción| <ul><li>El usuario tiene dinero introducido en la aplicación</li><li>El usuario establece el dinero apostado y la(s) cuota(s)</li></ul>|
| Estimación                 | 3 días                         |
| Dependencias               | <ul><li>Que el usuario tenga dinero suficiente ingresado en la cuenta</li><li>Que haya apuestas disponibles</li></ul>|