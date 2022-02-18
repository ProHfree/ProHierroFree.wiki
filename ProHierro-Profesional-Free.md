## Taba de contenidos
1. [Informacion General](#Informacion_General)
2. [Pre-requisitos ](#Pre-requisitos )
3. [Instalación](#Instalación)
4. [Ejercicio practico](#Ejercicio_practico)
5. [Versionado ](#Versionado )
6. [Autores](#Autores)
7. [Licencia](#Licencia)

### Informacion_General 
***
> ![This is an image](https://github.com/chdavid97/Prohierro-free/blob/03c07a8cb4eb96a0b49ae5584b9090530b324258/Templates/headerimg.png)



Pro-Hierro profesional es un programa que funciona al interior de AutoCAD.
Utilizando cajas de diálogo, el usuario de una manera muy gentil puede dibujar varios tipos de hierros estructurales, ya sean estos tipos I, C, O, G, o L, asignándoles a estos varias características como las de diámetro de varillas (Fi o ∅), la cantidad, marcas y dimensiones. Los datos anteriores se emplearán para calcular y dibujar automáticamente la planilla de hierros.Pro-Hierro brinda también ayudas para facilitar el dibujo de los planos estructurales como por ejemplo, las plantas de cimentación, plantas de losa, vigas, columnas, estribos, gradas, bloques para alivianamiento, etc 
***

### Pre-requisitos 
***
* Descargar programa de Autocad, compatible hasta la version 2022
* Descargar todos los archivos de ProHierro Profesional
### Instalación

* Descargar todos los archivos de este repositorio.
* En AutoCAD abrimos un nuevo dibujo.
* En la interfaz del nuevo dibujo, se procede a ejecutar el siguiente comando:
```
APPLOAD
```

* Dirigirse a la carpeta que contiene los archivos descargados y cargar aquellos que tienen extensión .lsp
![This is an image](https://github.com/chdavid97/Prohierro-free/blob/master/Fotos%20wiki/Appload.png)


Como se puede visualizar en la imagen.
Los archivos son:
  * CAMBIAR.LSP
  * datext.LSP
  * Graficos.LSP
  * LAYER-1.LSP
  * LEER.LSP
  * OBTENER.LSP
  * ph.LSP
  * plancorte.LSP
* Dentro de la misma interfaz,existe la opción cargar al incio, dar clic en contenido y agregar el archivo ph.lsp
![This is an image](https://github.com/chdavid97/Prohierro-free/blob/master/Fotos%20wiki/appload2.png)


(Ya que este archivo contiene todas las funciones del software, y es el que arranca todos los demas archivos.)
* Ejecutar el comando 
 ```
CONFIG
```
* Dirigirse a la pestaña archivos> Ruta de búsqueda de archivo de soporte, Como se observa en la imagen.
![This is an image](https://github.com/chdavid97/Prohierro-free/blob/master/Fotos%20wiki/configuracion.png)
* Dar clic en añadir>examinar y seleccionar la carpeta descargada, despues dar clic en aplicar>aceptar.

* Luego en AutoCAD ejecutar el comando.
 ```
PH
```
* Finalemente aparecera la interfaz de ProHierro Profesional.

![This is an image](https://github.com/chdavid97/Prohierro-free/blob/master/Fotos%20wiki/prohierro.PNG)
### Ejercicio_practico

Como ayuda del funcionamiento de ProHierro Profesional se recomienda realizar el siguiente ejercicio práctico.

https://1drv.ms/b/s!Am_2H-Elr5KKbltG6xtSq94brcQ?e=NN2gCj


### Versionado 
Esta es la primera version de ProHierro Profesional Free v1.
Liberacion del codigo.
Compatibilidad con AutoCad 2022.
Dentro del software


### Autores 
* Ing Gustavo Navas
* Ing Wladimir Naranjo
* Ing Alexander Gavilanes
* Ing María Teresa Flores
* Ing Alfonso López
* Ing Karla Muñoz
* Ing Pablo Herrera
* Ing Mauricio Muñoz
* Ing Leonardo Cárdenas
* Ing Katherine Ochoa
* Ing Luis Salas
* Ing Daniel Solano
* Ing Glenda Tapia

### Licencia 

MIT License

Copyright (c) 2021 ProHfree

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
