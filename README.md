# Gestor_DeNotas_Academicas
El proyecto Gestor de Notas Académicas tiene como objetivo principal crear un programa que funcione desde la consola y permita llevar un control ordenado de los cursos y calificaciones de un estudiante.
A través de un menú interactivo con diferentes opciones, el usuario podrá registrar, consultar, modificar, eliminar y revisar notas de forma sencilla y rápida.
Además de ser práctico, este proyecto pone en acción conceptos clave de programación como estructuras de datos (pilas, colas), búsquedas y métodos de ordenamiento.
Por ejemplo, se utilizará una cola para manejar solicitudes de revisión de notas y otra estructura para almacenar un historial de cambios, con el fin de mantener un registro ordenado.
Todo el sistema estará desarrollado en Python, aplicando bucles y condicionales sin el uso de librerías externas.
Funcionales:
Agregar un curso con su respectiva nota.
Ver todas las notas guardadas.
Modificar la nota de un curso existente.
Eliminar un curso con su nota.
Revisar el historial de cambios realizados.
No funcionales:
El programa se ejecutará en consola.
No utilizará librerías externas.
Funcionará con bucles y condicionales.
Antes de realizar cambios, pedirá confirmación al usuario.
INICIO
    MIENTRAS opcion = 6 HACER
        IMPRIMIR "===== GESTOR DE NOTAS ACADÉMICAS ====="
        IMPRIMIR "1. Agregar curso y nota"
        IMPRIMIR "2. Ver todas las notas"
        IMPRIMIR "3. Modificar nota de un curso"
        IMPRIMIR "4. Eliminar curso"
        IMPRIMIR "5. Revisar historial de cambios"
        IMPRIMIR "6. Salir"
        LEER opcion

        SI opcion == 1 ENTONCES
            <lógica para agregar curso y nota>
        SINO SI opcion == 2 ENTONCES
            <lógica para mostrar todas las notas>
        SINO SI opcion == 3 ENTONCES
            <lógica para modificar nota>
        SINO SI opcion == 4 ENTONCES
            <lógica para eliminar curso>
        SINO SI opcion == 5 ENTONCES
            <lógica para mostrar historial>
        SINO SI opcion == 6 ENTONCES
            IMPRIMIR "Saliendo del sistema..."
        SINO
            IMPRIMIR "Opción no válida"
        FIN_SI
    FIN_MIENTRAS
FIN
