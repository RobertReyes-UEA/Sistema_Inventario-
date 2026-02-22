#  Sistema de Gestión de Inventarios Mejorado

## Descripción

Este proyecto consiste en un **Sistema de Gestión de Inventarios desarrollado en Python**, que permite administrar productos mediante una interfaz de consola.

El sistema ha sido mejorado para:

* Guardar la información en archivos de texto.
* Recuperar automáticamente los datos al iniciar el programa.
* Manejar excepciones durante la lectura y escritura de archivos.
* Notificar al usuario sobre el éxito o fallo de las operaciones.

Este proyecto aplica conceptos fundamentales de:

* Programación Orientada a Objetos (POO)
* Encapsulación
* Manipulación de archivos
* Manejo de excepciones
* Estructuras de datos (diccionarios)


## Objetivos del Proyecto

* Implementar almacenamiento persistente en archivos.
* Aplicar manejo robusto de excepciones.
* Desarrollar una aplicación resiliente y mantenible.
* Organizar el código con claridad y buena documentación.


## Funcionalidades

El sistema permite:

1. Añadir productos.
2. Actualizar productos.
3. Eliminar productos.
4. Buscar productos.
5. Mostrar todo el inventario.
6. Guardar automáticamente los cambios en un archivo `inventario.txt`.
7. Cargar automáticamente los productos guardados al iniciar el programa.


## Estructura del Proyecto

SistemaInventario/
│
├── inventario.py
├── inventario.txt
└── README.md

## Almacenamiento en Archivo

Los productos se guardan en el archivo:


inventario.txt

Formato de almacenamiento:


ID,Nombre,Cantidad,Precio


Ejemplo:


001,Teclado,10,25.50
002,Mouse,15,12.00

##  Manejo de Excepciones Implementado

El sistema maneja correctamente:

* `FileNotFoundError` → Se crea automáticamente el archivo si no existe.
* `PermissionError` → Notifica si no hay permisos de lectura o escritura.
* `ValueError` → Controla errores al ingresar datos numéricos.
* Líneas corruptas en el archivo → Se ignoran sin detener el programa.


## Pruebas Realizadas

* Ejecución sin archivo existente.
* Prueba con archivo corrupto.
* Prueba con permisos restringidos.
* Ingreso de datos inválidos.
* Intento de duplicar ID.
* Eliminación y actualización de productos.



## Principios Aplicados

* Encapsulación mediante atributos privados.
* Uso de diccionario para gestión eficiente de productos.
* Separación de responsabilidades entre clases.
* Persistencia de datos.
* Manejo robusto de errores.


## Aprendizajes Obtenidos

Este proyecto permitió reforzar:

* Manipulación de archivos en Python.
* Manejo de excepciones.
* Organización de código en proyectos reales.
* Desarrollo de aplicaciones resistentes a fallos.



## Autor

Robert Reyes
