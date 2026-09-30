# Proyecto

## Arquitectura del sistema

El proyecto está compuesto por varias clases que dividen las responsabilidades de la aplicación.

### Persona

Clase abstracta que contiene los atributos comunes utilizados por Doctor y Paciente.

Variables principales:

- id
- nombreCompleto

Métodos principales:

- getId()
- getNombreCompleto()

### Doctor

Hereda de Persona.

Representa a los doctores registrados en el sistema.

Variables:

- especialidad

Métodos:

- getEspecialidad()

### Paciente

Hereda de Persona.

Representa a los pacientes registrados en el sistema.

Utiliza los atributos heredados:

- id
- nombreCompleto

### Cita

Representa una cita médica.

Variables principales:

- id
- fechaHora
- motivo
- doctor
- paciente

Cada cita está relacionada con un Doctor y un Paciente.

### Administrador

Representa los usuarios autorizados para acceder al sistema.

Variables:

- id
- password

Métodos principales:

- autenticar()
- getId()
- getPassword()

### SistemaCitas

Es la clase encargada de administrar la lógica principal de la aplicación.

Gestiona:

- Doctores.
- Pacientes.
- Citas.
- Administradores.

Métodos principales:

- registrarDoctor()
- registrarPaciente()
- registrarAdministrador()
- autenticarAdministrador()
- buscarDoctor()
- buscarPaciente()
- crearCita()
- mostrarDoctores()
- mostrarPacientes()
- mostrarCitas()

También realiza validaciones para evitar datos incompletos e identificadores duplicados.

### ArchivoCSV

Se encarga de administrar la persistencia de información.

Funciones principales:

- Crear los archivos CSV si no existen.
- Guardar doctores.
- Guardar pacientes.
- Guardar citas.
- Guardar administradores.
- Cargar doctores.
- Cargar pacientes.
- Cargar citas.
- Cargar administradores.

La información es almacenada dentro de la carpeta:

db/

### Main

Es el punto de entrada de la aplicación.

La clase Main:

- Inicializa SistemaCitas.
- Controla el inicio de sesión.
- Presenta el menú principal.
- Recibe las opciones del usuario.
- Ejecuta las diferentes funciones del sistema.
- Maneja errores para evitar que el programa finalice inesperadamente.

## Flujo general

El funcionamiento general del programa es el siguiente:

1. Se inicia la aplicación.
2. Se cargan los archivos CSV.
3. Se solicitan las credenciales del administrador.
4. Se validan las credenciales.
5. Se muestra el menú principal.
6. El usuario selecciona una opción.
7. El sistema ejecuta la operación seleccionada.
8. Los cambios son almacenados en archivos CSV.
9. El menú continúa ejecutándose hasta seleccionar la opción Salir.

## Diagrama de flujo
<img width="947" height="631" alt="image" src="https://github.com/user-attachments/assets/c8240f68-2c86-461f-be53-de506579d611" />


El diagrama de flujo desarrollado durante el primer avance representa el proceso de autenticación, menú principal, registro de doctores, registro de pacientes, creación de citas y consulta de información.

## Diagrama de clases
<img width="975" height="414" alt="image" src="https://github.com/user-attachments/assets/bdb934c5-cfa5-4303-913d-afd369d8131a" />


El diseño utiliza programación orientada a objetos.

Persona funciona como clase abstracta y es heredada por Doctor y Paciente.

Cita mantiene una relación con Doctor y Paciente.

SistemaCitas administra las colecciones de objetos y ArchivoCSV administra la persistencia de información.