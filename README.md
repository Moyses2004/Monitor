# EXAMEN 2do parcial: Monitor del Sistema   
**Universidad Tecnológica de Honduras (UTH)**  
**Clase:** Arquitectura de Computadoras (8:00 a.m. – 11:00 a.m.)  
**Catedrático:** Ing. Ricardo Lagos  
**Estudiante:** Freddys Moyses Villanueva Cortés  
**Código:** 202330010315  


## Descripción  

Este proyecto es una aplicación desarrollada en **Python** con el framework **Django** y la librería **psutil**, que permite **monitorear el estado del sistema en tiempo real**.  
El sistema muestra información detallada del **uso del CPU, memoria RAM, disco duro**, y también los **datos del sistema operativo** como versión y número de núcleos.   

Además, cuenta con una **interfaz web sencilla y moderna**, que permite actualizar los datos **manualmente** mediante un botón o **automáticamente** cada cierto intervalo de tiempo con JavaScript.


##  Objetivo General  

Implementar una aplicación práctica que demuestre el uso de herramientas de monitoreo del sistema a través de programación en Python y la integración con Django, aplicando conceptos de arquitectura de computadoras.


## Tecnologías Utilizadas  

- **Python 3.12+**  
- **Django 5.2+**  
- **psutil 7.1.3+**  
- **HTML5 / CSS3**  
- **JavaScript (fetch, actualización automática)**  

## Instrucciones para Ejecutar el Proyecto  

# parte1. - Clonar o descargar el repositorio:  
git clone https://github.com/Moyses2004/Monitor.git
 

# parte2. - Entrar al directorio del proyecto:
- cd Monitor

# parte3. - Crear entorno virtual:

- python -m venv venv
- venv\Scripts\activate

# parte4. - Instalar dependencias:
- pip install -r requirements.txt

# parte5. - Ejecutar el servidor:
- python manage.py runserver
- abrir en el navegador http://127.0.0.1:8000/


## Dependencias (requirements.txt)

- Django: Framework web de Python que permite crear aplicaciones dinámicas de forma rápida y estructurada.
- psutil: Librería de Python que obtiene información del sistema como CPU, RAM, disco, red y procesos en tiempo real.
- tzdata: Proporciona la información de zonas horarias necesarias para que Django y Python manejen correctamente fechas y horas en distintos lugares del mundo.
- sqlparse: Librería usada por Django para analizar y formatear consultas SQL de forma legible y segura.
- asgiref: Proporciona soporte para aplicaciones asíncronas en Django (como WebSockets o tareas en segundo plano). 

## Logica del Sistema

- utils.py: obtiene datos de uso de CPU, memoria, disco y sistema operativo mediante psutil.
- views.py: envía los datos al navegador en formato JSON para ser actualizados dinámicamente.
- index.html: muestra los datos en una interfaz limpia con colores indicadores (verde, negro, rojo).
- JavaScript: realiza peticiones periódicas a /api/status/ para actualizar la información en tiempo real.

## Validacion y Seguridad

- Si la librería psutil no se encuentra disponible, la aplicación devuelve un mensaje de error controlado.
- No existen errores de ejecución al iniciar el servidor ni al mostrar los datos.
- La interfaz es completamente funcional y clara.

## Proposito academico 

- Este proyecto/examen tiene fines educativos y forma parte de mi evaluación práctica del curso Arquitectura de Computadoras.
- Su objetivo es demostrar la interacción entre el software de alto nivel (Python/Django) y la lectura de información de hardware mediante librerías del sistema operativo.

# hecho por:
Freddys Moyses Villanueva Cortés
Código: 202330010315
Clase: Arquitectura de Computadoras (8:00 a.m. – 11:00 a.m.)
Catedrático: Ing. Ricardo Lagos
Universidad Tecnológica de Honduras (UTH)
