# Guias

## Requisitos

Para ejecutar el proyecto se necesita:

- Java Development Kit 11.
- IntelliJ IDEA o un IDE compatible con Java.
- Git, si se desea trabajar con el repositorio.

## Clonar el proyecto

Abrir una terminal y ejecutar:

git clone https://github.com/DLionSys/fbcmd4j.git

Luego acceder a la carpeta:

cd fbcmd4j

## Configurar en IntelliJ IDEA

1. Abrir IntelliJ IDEA.
2. Seleccionar Open.
3. Seleccionar la carpeta fbcmd4j.
4. Abrir Project Structure.
5. Configurar JDK 11 como SDK del proyecto.
6. Ejecutar la clase Main.

## Iniciar sesión

Al ejecutar el programa se solicitará:

Identificador
Contraseña

El administrador inicial es:

Identificador: admin
Contraseña: admin123

## Menú principal

Después de iniciar sesión correctamente se mostrará:

1. Registrar doctor
2. Registrar paciente
3. Crear cita
4. Mostrar doctores
5. Mostrar pacientes
6. Mostrar citas
0. Salir

## Generar el JAR ejecutable

El proyecto incluye el archivo:

build-fat-jar.bat

Este archivo automatiza el proceso de compilación utilizando JDK 11.

Para generar el JAR en Windows ejecutar:

build-fat-jar.bat

El programa generará:

dist/fbcmd4j.jar

## Ejecutar el JAR

Para ejecutar el programa desde una terminal:

java -jar dist/fbcmd4j.jar

Si Java no está configurado en PATH se puede ejecutar directamente utilizando el JDK instalado.

Ejemplo:

"%USERPROFILE%\.jdks\temurin-11.0.32.1\bin\java.exe" -jar dist\fbcmd4j.jar

## Archivos de datos

Los archivos de datos se almacenan dentro de:

db/

La aplicación utiliza:

administradores.csv
doctores.csv
pacientes.csv
citas.csv

Si estos archivos no existen, la aplicación los crea automáticamente.

Los archivos CSV no son almacenados en GitHub porque están incluidos en .gitignore.

## Manejo de errores

La aplicación utiliza validaciones y manejo de excepciones.

Entre las validaciones se encuentran:

- Campos obligatorios.
- IDs de doctores duplicados.
- IDs de pacientes duplicados.
- IDs de citas duplicados.
- Doctor inexistente al crear una cita.
- Paciente inexistente al crear una cita.
- Credenciales incorrectas.
- Errores durante la lectura o escritura de archivos.