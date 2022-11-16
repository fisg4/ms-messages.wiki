# Ramas

Para trabajar en el desarrollo del código del microservicio vamos a aplicar un flujo sencillo de ramas.

## Tipos

- **main**. Esta rama contiene el código que se enviará a producción, por lo que será en ella donde se realicen las distintas _releases_ del servicio.
- **Ramas de trabajo**. Con estas ramas se realizarán las distintas aportaciones al producto por parte de los desarrolladores. El nombrado de ramas sigue el siguiente formato: **"\<type\>/\<title\>"**. **\<type\>** puede tomar el valor de **feature** si sirve para añadir una o más funcionalidades, **fix** si se encarga de arreglar problemas o **conf** si se usa para realizar tareas de configuración o despliegue. Para la parte **\<title\>** se resumirá el alcance de la rama con pocas palabras en minúscula (no más de tres o cuatro) separadas por guiones.

## Flujo

El desarrollador creará una nueva rama a partir de **main** siguiendo el formato previamente explicado. Luego, trabajará con esa rama en local haciendo todos los commits y nuevas ramas que estime oportunas. En el momento en el que este considere que la tarea está completada deberá realizar una pull request (PR) sobre la rama de la que partió. Con el sistema de CI/CD implementado está PR realizará las pruebas y, si estas son correctas, se mezclará con la rama.

**Todas las PR deberán ser revisadas por el miembro de la pareja que no ha sido el creador de la misma**

# Commits

Los commits a las ramas deben explicar de forma clara el proceso que ha seguido el código. Para ello deben tener un título descriptivo y consiso, escrito en inglés y usando una forma verbal en presente. Si el título no fuera suficiente para entender qué se ha hecho sería importante incluir una descripción detallada en el cuerpo. Además, para completar la información de los títulos se añadirá una especie de etiqueta que puede tomar valores como _NEW_, _UPDATE_, _DELETE_ o _REFACTOR_. Con todo dicho, un commit seguiría el formato **[\<label\>] <title>**.
