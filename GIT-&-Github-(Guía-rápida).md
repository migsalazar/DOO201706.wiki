Git es un sistema de control de versiones distribuido. Es libre y de código abierto, diseñado para manejar todo, desde proyectos pequeños hasta muy grandes con rapidez y eficiencia. Puedes encontrar más información en su página oficial: [https://git-scm.com/](https://git-scm.com/).

El objetivo de esta guía es explicar la instalación y uso **básico** de GIT vía terminal en un ambiente windows, apoyándose del cliente Github. 

*Nota 1: Aunque usar la terminal es divertido, puedes [optar por lo descrito al final de esta guía](https://github.com/migsalazar/DOO201709/wiki/GIT-&-Github-(Gu%C3%ADa-r%C3%A1pida)#mas-informaci%C3%B3n).*

*Nota 2: Esta guía esta enfocada para usuarios de Windows por ser mayormente usado, pero funciona prácticamente igual para cualquier otro O.S.*

## Instalación

Acceder a la página de [Git](https://git-scm.com/), descargar e instalar la versión según el sistema operativo deseado.

<img src="https://github.com/migsalazar/DOO201709/blob/master/docs/assets/wiki-img/gitguide/0.png" />
<img src="https://github.com/migsalazar/DOO201709/blob/master/docs/assets/wiki-img/gitguide/1.png" />

Asegurar que se ha seleccionado, durante la instalación, el uso de Windows Commnand Prompt y cmd.exe.

<img src="https://github.com/migsalazar/DOO201709/blob/master/docs/assets/wiki-img/gitguide/2.png" />


## Github

Acceder a tu cuenta de [github](https://github.com/), y en la parte superior derecha crear un repositorio nuevo a través del menú.

<img src="https://github.com/migsalazar/DOO201709/blob/master/docs/assets/wiki-img/gitguide/3.png" />

Agregar el nombre y descripción del repositorio. 

<img src="https://github.com/migsalazar/DOO201709/blob/master/docs/assets/wiki-img/gitguide/4.png" />

Copiar la url del repositorio creado.

<img src="https://github.com/migsalazar/DOO201709/blob/master/docs/assets/wiki-img/gitguide/5.png" />

## Git

Crear una carpeta (ya sea de manera física o con `mkdir`) para almacenar este y futuros repositorios.

<img src="https://github.com/migsalazar/DOO201709/blob/master/docs/assets/wiki-img/gitguide/6.png" />

Navegar dentro de la carpeta donde se almacenarán los repositorios mediante `cd foldername`.

<img src="https://github.com/migsalazar/DOO201709/blob/master/docs/assets/wiki-img/gitguide/7.png" />

Dentro de la carpeta, ejecutar `git clone urlrepositorio.git`. Esto hará que se descargue el repositorio a tu PC, la cual se convertirá en tu repositorio local. Aparecerá únicamente una carpeta, dado que hasta este punto el repositorio se encuentra sin archivos.

<img src="https://github.com/migsalazar/DOO201709/blob/master/docs/assets/wiki-img/gitguide/8.png" />

En este punto, podemos trabajar. Agregaremos los archivos que requiramos, probaremos nuestros cambios, etc. Y una vez listo para subir los cambios, agregamos los archivos que sean necesarios mediante `git add archivo.extension`. *Podemos hacer uso de `git add .` para agregar todo el contenido del directorio*.

<img src="https://github.com/migsalazar/DOO201709/blob/master/docs/assets/wiki-img/gitguide/9.png" />

Entonces, intentamos hacer un commit para agregar los cambios a nuestro repositorio local. Durante el primer intento, git no tiene información de quien está subiendo los cambios. Por lo cual, nos aparecerá el siguiente mensaje:

<img src="https://github.com/migsalazar/DOO201709/blob/master/docs/assets/wiki-img/gitguide/11.png" />

Para agregar esta información debemos ejecutar las instrucciones que nos indica (imagen anterior), las cuales se describen a continuación:

```
> git config --global user.email "you@email.com"
> git config --global user.name "Nombre Apellido"
```

Nuevamente ejecutamos nuestro `commit` y recibiremos un mensaje confirmando los archivos agregados.

<img src="https://github.com/migsalazar/DOO201709/blob/master/docs/assets/wiki-img/gitguide/12.png" />

Hasta este punto, nuestros cambios solo están registrados en el servidor git local. Debemos ejecutar un `push` para sincronizarlos en el servidor (Github). Nos pedira nuestro usuario de github, dado que es la url a la que estamos apuntando.

<img src="https://github.com/migsalazar/DOO201709/blob/master/docs/assets/wiki-img/gitguide/13.png" />

Finalmente, al ejecutar el `push` nos arrojará un mensaje con nuestros cambios afectados en el servidor de github.

<img src="https://github.com/migsalazar/DOO201709/blob/master/docs/assets/wiki-img/gitguide/14.png" />

## Mas información

¿No te gusta usar la terminal? 
- Existe [otra opción con ambiente gráfico para Windows y Mac OS](https://desktop.github.com/)

¿No te gusta usar la terminal y tampoco deseas descargar software? 
- En escenarios donde solo subimos un par de archivos, solo para un evento, [se puede realizar mediante la web de github](https://github.com/blog/2105-upload-files-to-your-repositories). Sin embargo, no es una opción viable para el trabajo día a día.

