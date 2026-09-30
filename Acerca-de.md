# Acerca de

fbcmd4j es una aplicación desarrollada en Java que simula un sistema de administración de citas para un consultorio médico.

El sistema permite registrar doctores y pacientes, crear citas y relacionar cada cita con un doctor y un paciente.

La aplicación también implementa un sistema de autenticación mediante administradores, por lo que el acceso al sistema está protegido mediante un identificador y una contraseña.

## Objetivo

El objetivo principal del proyecto es aplicar conceptos de programación orientada a objetos utilizando Java.

Durante el desarrollo se utilizaron conceptos como:

- Clases.
- Objetos.
- Herencia.
- Encapsulamiento.
- Colecciones.
- Manejo de archivos.
- Manejo de excepciones.
- Persistencia de datos.
- Control de versiones con Git.

## Almacenamiento

La información se almacena utilizando archivos CSV dentro de la carpeta:

db/

Los archivos utilizados son:

administradores.csv
doctores.csv
pacientes.csv
citas.csv

Estos archivos son creados automáticamente por la aplicación si no existen.

## Portabilidad

La aplicación puede ser compilada como un archivo JAR ejecutable para poder ejecutarse en cualquier sistema que tenga instalada una versión compatible de Java.