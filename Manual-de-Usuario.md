# Cómo usar Cymon

## Cómo ejecutar una instancia de cymon 

Una vez instaladas las dependencias, ejecutar la aplicación es sencillo. En el directorio de cymon se debe ejecutar la línea python ```main_example.py``` y esta línea desplegará la interfaz del programa.

## Cómo abrir una imagen

Para cargar una imagen, se debe clickear el botón “abrir imagen” el cual desplegará un explorador de archivos que solo permite ingresar archivos PNG, JPG. Luego, sólo basta seleccionar la imagen la cual se mostrará en la interfaz cargada en el lado derecho de la pantalla.

## Como crear una área de interés para la imagen

Para crear un área de interés, se debe clickear el botón que dice “ajustar”, lo cual llevará al usuario a una nueva ventana donde se puede ajustar. Aquí, se debe usar el botón “refrescar”     que obtendrá la imagen original y luego la ventana esperará clicks que representarán la forma del cuadrilátero, dibujandolo con los últimos dos clicks en la imagen y colocándola en la ventana.

Si no gusta de la selección, se puede volver a cargar usando el botón “refrescar” y volver a realizar la selección.

## Cómo aplicar el filtro a la imagen
Una vez cargada la imagen, seleccionar filtro del contenedor dropdown y clickear el botón “doble flecha”, finalmente la imagen con el filtro escogido será generada. 

## Dónde encontrar tu imagen resultante
La imagen final se encontrará en el directorio ```./modules/cycleGAN/samples``` en formato JPG. el nombre de esta depende del modelo que se esté utilizando para realizar la transferencia de estilo. Una vez procesada puede ser renombrada si es que se desea. 



# Posibles acciones de interacción en la vista principal
<div style="text-align:center" class="something" markdown="1">
![Vista Principal](https://github.com/OGmenas/gui-pdi/blob/master/media-docs/vp.png)
</div>
|                Evento               | Interacción                 | Acción Resultante al Evento                                                           | Objeto Afectado                                                          |
|:-----------------------------------:|-----------------------------|---------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| Cargar Imagen                       | Presionar Botón             | Abrir explorador de archivo                                                           | Botón Abrir Imagen                                                       |
| Delimitar área de aplicación filtro | Presionar "Imagen Original" | Abrir ventana para seleccionar área                                                   | Área de la imagen original                                               |
| Guardar Imagen                      | Presionar Botón             | Guardar imagen en el área  de post aplicación del filtro                              | Botón "Guardar Imagen"                                                   |
| Aplicar Filtro                      | Presionar Botón             | Aplicar filtro en el área indicada o en toda la imagen                                | Botón con Flecha entre espacios para imagen original e imagen con filtro |
| Seleccionar Estilo                  | Presionar Botón             | Lista desplegable con los estilos posibles que se le puede aplicar a la imagen original. | Botón de estilos.                                                        |
| Cerrar Aplicación                   | Presionar Botón             | Cerrar ventana                                                                        | Botón para cerrar ventana                                                |

# Diagrama de flujo de Cymon


![image info](https://github.com/OGmenas/gui-pdi/blob/master/media-docs/flujo.png)