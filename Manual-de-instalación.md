# Manual de instalación
## Importante: Antes de realizar la instalación del juego asegurarse de que estamos actualizados a java 11;

-Nota: para crear el .JAR lo que he hecho a sido crearme un fichero manifest.txt que contiene la clase principal y la versión 
después en un terminal he puesto estos dos comandos:
javac -cp  src/ src/*.java -d bin
jar -cvfm buscaminas.jar manifest.txt -C bin/ . src/
Los dos en ese orden

Para el usuario normal lo único que tendrá que hacer es descargarse el proyecto completo y guardarlo donde mejor le convenga, después
dentro del proyecto damos doble click en el archivo buscaminas.jar y a jugar!!

![](https://github.com/rgarciaG01/3-Base-Buscaminas-Github/blob/master/imagenesWiki/abrir.PNG)

Como consejo personal recomiendo guardar la carpeta del proyecto en un lugar donde sepamos que está a salvo y después crear un acceso directo
en el escritorio para ahorrarnos el tener que buscar dentro de la carpeta y además el poder modificar algún fichero accidentalmente 
### [Volver a indice](https://github.com/rgarciaG01/3-Base-Buscaminas-Github/wiki)