En el proyecto **"decide-update-4.1"** se ha llevado a cabo una actualización a versiones recientes de **Python** y **Django** implementadas para el proyecto base **"decide"**, realizando investigación y llevando a cabo modificaciones en dependencias del fichero **requirements.txt** y librerias para las vistas, para instalación como para ejecución y test de la aplicación.

A continuación se detallan las librerías modificadas con su versión original en el proyecto y la versión a la que se ha migrado:

* Python: Usamos la versión 3.8 y 3.9 de Python para la ejecución del proyecto, al ser estas versiones compatibles con las últimas versiones de Django. Se han descartado las versiones 3.10 y 3.11 de Python debido a un problema de compatibilidad con la librería Collections.
[Documentación de Python 3.9](https://www.python.org/downloads/release/python-390/)

* Django: Se ha actualizado Django de su versión 2.0 a la versión 4.1 (versión estable reciente en el momento de actualización), compatible con las versiones de Python que detallamos en su apartado.
[Documentación de Django 4.1](https://docs.djangoproject.com/en/4.1/releases/4.1/)

* Pycryptodome: Migración en la librería de la versión 3.6.6 a la versión 3.15.0 (versión estable más reciente en el momento de actualización).
[Documentación de librería pycryptodome](https://pypi.org/project/pycryptodome/3.15.0)

* djangorestframework: Migración en la librería de la versión 3.7.7 a la versión 3.14.0 (versión estable más reciente en el momento de actualización).
[Documentación de librería djangorestframework](https://pypi.org/project/djangorestframework/3.14.0)

* django-cors-headers: Migración en la librería de la versión 2.1.0 a la versión 3.13.0 (versión estable más reciente en el momento de actualización).
[Documentación de librería django-cors-headers](https://pypi.org/project/django-cors-headers/3.13.0/)

* requests: Migración en la librería de la versión 2.18.4 a la versión 2.28.1 (versión estable más reciente en el momento de actualización).
[Documentación de librería requests](https://pypi.org/project/requests/2.28.1/)

* django-filter: Migración en la librería de la versión 1.1.0 a la versión 22.1 (versión estable más reciente en el momento de actualización).
[Documentación de librería requests](https://pypi.org/project/django-filter/22.1/)

* psycopg2: Migración en la librería de la versión 2.8.4 a la versión 2.9.4 (versión estable más reciente en el momento de actualización).
[Documentación de librería psycopg2](https://pypi.org/project/psycopg2/2.9.4/)

* django-rest-swagger: Debido a que esta librería está deprecada, se ha propuesto sustituir esta dependencia por una compatible con el resto de librerías y versiones.
[Documentación de librería django-rest-swagger](https://github.com/marcgibbons/django-rest-swagger)

* drf-spectacular: Propuesta de sustitución a la librería django-rest-swagger por estar deprecada, aunque no se ha llevado a cabo el cambio debido a no ser prioridad en el desarrollo (Implementación para futuros desarrollos).
[Documentación de librería drf-spectacular](https://github.com/tfranzel/drf-spectacular)

* coverage: Migración en la librería de la versión 4.5.2 a la versión 6.5.0 (versión estable más reciente en el momento de actualización).
[Documentación de librería coverage](https://pypi.org/project/coverage/6.5.0/)

* django-nose: No se ha modificado esta dependencia a pesar de no tener nuevas versiones compatibles con las versiones mas recientes de Python y Django usadas en el proyecto debido a que al probarse ha funcionado sin ocasionar incidencias.
[Documentación de librería django-nose](https://pypi.org/project/django-nose/1.4.6/)

* jsonnet: Migración en la librería de la versión 0.12.1 a la versión 0.18.0. Se ha usado esta versión debido a correcto funcionamiento, a pesar de no ser la más reciente en el momento de actualización.
[Documentación de librería jsonnet](https://pypi.org/project/jsonnet/0.18.0/)

* selenium: Versión 4.7.2 usada para realizar pruebas de la aplicación (versión estable más reciente en el momento de actualización).
[Documentación de librería selenium](https://pypi.org/project/selenium/4.7.2/)

* boostrap-vue: Cambiada esta librería para frontend en algunos ficheros html debido a conflictos con versiones actuales de vue (aún en desarrollo en el momento de conflictos)
[Documentación de librería boostrap-vue](https://bootstrap-vue.org/vue3)

* boostrap: Librería usada para reemplazar boostrap-vue con la versión 5.2 para el correcto funcionamiento de algunas pantallas.
[Documentación de librería boostrap v5.2](https://getbootstrap.com/docs/5.2/getting-started/introduction/)
