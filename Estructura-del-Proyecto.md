## Template utilizado

El proyecto utiliza el template **webpack** de [vuejs-templates](https://github.com/vuejs-templates/webpack).

## Archivos / Directorios

- **/dist/**: directorio donde se guarda el proyecto final, listo para ser subido.
- **/config/**: configuración base de webpack.
- **/src/**: todo lo relacionado al desarrollo, se encuentra en este lugar.
- **/src/components/**: componentes generados.
- **/src/pages/**: páginas generadas.
- **/src/router/**: navegación del proyecto.
- **/static/**: archivos estáticos.
- **/index.html**: página base del proyecto (donde luego se inyecta todo el sitio).

## Git / Ramas

Para tener una mejor organización del proyecto, vamos a dividirlo en:

- **Master**: versión estable del proyecto. Lo que esté en este branch, debería estar libre de errores y subido a producción.
- **Develop**: es donde van a tener lo último en fase de desarrollo.
- **Feature**: en caso de necesitar hacer una funcionalidad específica o querer probar algo sin perjudicar al resto, van a tener que salir desde el branch _develop_ y hacer un branch específico con la siguiente nomenclatura: _feature-integraciongooglemaps_.

