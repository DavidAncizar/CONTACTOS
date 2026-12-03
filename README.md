# Directorio de contactos

Aplicación web para registrar, listar, buscar por nombre y eliminar contactos. La interfaz usa JSP y estilos de SB Admin 2. Los formularios envían las operaciones a servlets de Java.

## Tecnologías y estructura

- Java 8 y Java EE 8, con Maven para generar un archivo WAR.
- [Servlets](src/main/java/servlets) para las operaciones sobre el directorio.
- [Modelo y controlador](src/main/java/com/mycompany/directorio) para representar contactos y gestionar la búsqueda y el almacenamiento.
- [Página principal](src/main/webapp/index.jsp) con los formularios y el listado.

## Ejecutar en local

1. Instala un JDK compatible con Java 8, Maven y un servidor compatible con Java EE 8.
2. Ejecuta `mvn clean package` desde la raíz.
3. Despliega `target/Directorio-1.0-SNAPSHOT.war` y abre el contexto asignado en el navegador.
4. Agrega un contacto de prueba y búscalo por nombre.

El controlador usa archivos en el directorio de la aplicación desplegada. El proceso del servidor necesita acceso de escritura a esa ubicación.
