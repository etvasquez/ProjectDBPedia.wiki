> **INFORME PROYECTO WIKI CHILD**
### 1.	Descripción 
Este proyecto presenta una aplicación web orientada a enseñar a los niños los diferentes tipos de animales mamíferos existentes, de una forma entretenida y amigable.
La información de los animales es extraída dinámicamente de la DBpedia. El proyecto DBpedia aloja datos de la Wikipedia para proponer una versión Web Semántica que puede ser consultada utilizando el lenguaje de consultas SPARQL. 
### 2.	Desarrollo

### 2.1.	Conexión DBPedia
Primeramente, se debe establecer la conexión con DBPedia, esta conexión se la realiza con la librería Jersey Client que proporciona un método GET que facilita el intercambio de datos entre clientes, en este caso BDpedia. 
En la Figura 1 se muestra con creación de un nuevo cliente http que realiza la conexión de DBpedia que responde como salida una consulta sparql en formato json. 

![](https://github.com/etvasquez/ProjectDBPedia/blob/master/1.png)

**Figura 1**. Conexión DBpedia

### 2.2.	Consultas SPARQL

Las consultas se las realizo utilizando el formato SPARQL, en total fueron tres consultas que se ejecutaron para el proyecto. 
La primera consulta que se presenta en la Figura 2 obtiene los primeros 500 nombres y uris de los primeros 500 animales mamíferos, además se establece un filtro que devuelve solo los nombres que tengan idioma español.

![](https://github.com/etvasquez/ProjectDBPedia/blob/master/2.png) 

**Figura 2.** Consulta SPARQL - animales mamíferos

La segunda consulta se ilustra en la Figura 3 que obtiene la descripción de un animal especifico, esta descripción contiene el abstract, la imagen y el peso correspondiente a cada animal, cabe recalcar que fue necesario utilizar comandos como “OPCIONAL” que especifique que cierta información es opcional y COALESPE para reemplazar datos que son nulos.

![](https://github.com/etvasquez/ProjectDBPedia/blob/master/3.png) 

**Figura 3.** Consulta SPARQL - animales mamíferos

La última consulta se observa en la Figura 4, esta consulta devuelve los primeros 50 nombres y uris de animales mamíferos que serán utilizados para crear un método aleatorio que obtenga solo tres animales mamíferos que servirán para el juego. 

![](https://github.com/etvasquez/ProjectDBPedia/blob/master/4.png)

Figura 4. Consulta SPARQL - animales mamíferos

### **2.3.	Intercambio de datos Controlador Vista**

Para el intercambio de datos se trabajó con la librería stereotype.Controller que permite utilizar métodos HTTP como GET y POST para el intercambio de datos entre clientes.
Como se observa en la Figura 5 se realizaron tres métodos GET para enviar los datos de los mamíferos a la vista y proceder a la presentación de los mismos utilizando html, javascript y jquery.

![](https://github.com/etvasquez/ProjectDBPedia/blob/master/5.png)

Figura 5. Intercambio de datos Controlador - Vista

### 2.4.	Presentación de resultados

La presentación de resultados se la realizó con html utilizando tymeleaf para capturar los datos y presentarlos en los elementos de la plantilla. 
Como se observa en la Figura 6 la carga de los animales mamiferos se las realiza en una tabla html. 

![](https://github.com/etvasquez/ProjectDBPedia/blob/master/6.png)

**Figura 6.** Presentación de animales mamíferos en html. 

De igual forma la presentación del juego se la realiza mediante elementos html y jquery para la interacción. 

![](https://github.com/etvasquez/ProjectDBPedia/blob/master/7.png)

**Figura 7. **Presentación de animales mamíferos en html.

### 3.	Resultados

La Figura 8 representa la vista principal de usuario. En el bloque izquierdo se observa la lista de animales mamíferos en un scroll que el usuario puede manipular para seleccionar el mamífero. En el bloque céntrico se encuentran la descripción del animal seleccionado y en el bloque derecho se encuentra la información de los colaboradores del proyecto.

![](https://github.com/etvasquez/ProjectDBPedia/blob/master/8.png)

**Figura 8. **Presentación de animales mamíferos en html. 

Al dar click en el botón JUGUEMOS se abre una ventana que nos muestra un juego, ver Figura 10, en el cual se debe seleccionar el nombre correcto del mamífero presentado.  
Si se seleccionar una opción incorrecta se mustra un mensaje de error, tal como se observa en la Figura 10, si selecciona correctamente se muestra un mensaje de éxito, ver Figura 11. 

![](https://github.com/etvasquez/ProjectDBPedia/blob/master/9.png)

**Figura 9.** Juego interactivo

![](https://github.com/etvasquez/ProjectDBPedia/blob/master/10.png)

**Figura 10.** Presentación selección errónea

![](https://github.com/etvasquez/ProjectDBPedia/blob/master/11.png)

**Figura 11.** Presentación selección correcta

