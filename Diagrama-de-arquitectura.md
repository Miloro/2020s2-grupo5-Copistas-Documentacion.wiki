  <img src="https://raw.githubusercontent.com/Miloro/2020s2-grupo5-Copistas-Documentacion/master/imagenes/Diagrama%20de%20arquitectura.png" />

`1`   
El form recibe un string para realizar la busqueda.   

`2`   
El handleSumbit usa levanta modal y llama a funcion getLibros(titulo) de api.

`3`   
Api se conecta se conecta con el back end y hace la respectiva consulta.

`4`   
El libroControler solicita las ordenes a el libroService.

`5`   
El libroService le hace una consulta a la DB pidiendole los libros que machean en el titulo con el string dado. 

`6`   
La DB retorna una lista con los resultados.   

`7`   
El Servicio le devuelve el resultado al Controler.

`8`   
El Controler le devuelve el resultado a api.

`9`   
Api le devuelve el resultado a handleSumbit.

`10`   
HandleSumbit muestra los resultados en el modal.

