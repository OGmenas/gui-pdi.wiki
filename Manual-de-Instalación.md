Manual de instalación

# Prerrequisitos

Cymon fue diseñado para ser utilizado en equipos de escritorio que tanto de alto rendimiento como de bajo rendimiento pero aun así se a de tener en consideración los requerimientos mínimos de uso los cuales son:

- Cpu: i3 8250U 
- Gpu: Nvidia Mx130 
- Ram: 8Gb 2400 Mhz

A nivel de Software se requiere tener Python 3.7 o superior para realizar esta tarea ver la documentaciónoficial de [python](https://www.python.org/) . Además se recomienda utilizar el ambiente de conda para no tener conflicto con las dependencias de instalación para realizar con exito esta tarea ver la documentacion de [conda](https://docs.conda.io/projects/conda/en/latest/user-guide/install/index.html) 

## Observaciónes: 
- El modelo de gpu es solo en caso que se desee utilizar Cymon con gpu. 
- Cymon ha sido diseñado para ser utilizado con gpu de nvidia por lo cual cualquier tarjeta que sea equivalente a Nvidia Mx130 de otra marca no son compatibles.


# Instalación

Una vez teniendo los requisitos de software se debe instalar Cymon para realizar esta tarea se debe seguir los siguientes pasos

Clonar el repositorio
```git clone https://github.com/OGmenas/gui-pdi.git```

Ingresar a la carpeta
```cd  gui-pdi```

Instalar dependencias de Cymon
```pip install -r requirement.txt ```

Instalar las dependencias para el uso de cuda 
```conda install -c pytorch torchvision cudatoolkit=10.1 pytorch```

# Cómo ejecutar Cymon

Para utilizar cymon solo se debe ejecutar el archivo fuente del repositorio a través de la consola usando ```python main_example.py``` Para más información revisar el [Manual de usuario](https://github.com/OGmenas/gui-pdi/wiki/Manual-de-Usuario)
