## Contenido

* <a href="#introducción">Introducción</a>
* <a href="#instalación-de-git-nodejs-virtual-box-y-vagrant">Instalación de Git, NodeJs, Virtual Box y Vagrant</a>
* <a href="#administradores-de-paquetes">Administradores de paquetes</a>
   * <a href="#instalación-de-composer">Instalación de Composer</a>
      * <a href="#nota-para-mac">Nota para Mac</a>
   * <a href="#instalación-de-bower">Instalación de Bower.</a>

## Introducción

Aqui se describe únicamente como instalar las herramientas minimas para desarrollar el proyecto y no como usar cada una de estás.

## Instalación de Git, NodeJs, Virtual Box y Vagrant

Todos estos paquete son faciles de instalar porque todos tienen un instalador comun y corriente para Mac y Linux Así que el procedimiento de instlación consiste en descargar el instalador correspondiente al tu sistema y usarlo.

Los enlaces de descarga para cada uno ellos se lista abajo.

* Git: [http://git-scm.com/download/](http://git-scm.com/download/)
* NodeJs: [http://nodejs.org/](http://nodejs.org/)
* Virtual Box: [https://www.virtualbox.org/wiki/Downloads](https://www.virtualbox.org/wiki/Downloads)
* Vagrant: https://www.vagrantup.com/downloads](https://www.vagrantup.com/downloads)

## Administradores de paquetes

*Composer* y *Bower* se encargan de administrar los paquetes de los cuales depende tu proyecto. Sin ellos se tendrían que descargar todos estos paquetes a mano. Algo muy laborioso. 

Composer se encarga de administrar aquellos paquetes de PHP, mientras que Bower se encarga de administrar los de *front-end*, es decir, bibliotecas Javascript, CSS, Sass, Fonts, o cualquier otra cosa que pueda ir en una sitio web.

Se puede ver la lista de dependencias de Composer y Bower en `composer.json` y `public/bower.json` respectivamente.

### Instalación de Composer

**Requerimientos**: PHP, curl

Para instalar composer en Linux o Mac (ver nota) se debem de correr los siguientes dos comandos:

```bash
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
```
El ultimo comando te solicitara tu contraseña. Sí corres `composer -v ` se te mostrará un mensaje muy claro de que compser esta instalado.

### Nota para Mac

A partir de la versión *Lion 10.7*, *OS X* viene con *PHP* instalado. *Composer* no puede correr con la configuración por defecto, y más aun, si se está utilizando *MAMP* *OS X* usará su versión de PHP y no la de MAMP.

Así que para usar el PHP de MAMP y no el de *OS X* se debera hacer lo siguiente:

1. Abrir una terminal.
* Correr `vim ~/.bash_profile`. Abrira un editor de terminal.
* Presiona `i` y pega `export PATH=/Applications/MAMP/bin/php/php5.4.10/bin:$PATH` hasta arriba de la ventana.
* Presiona `ESC`, luego `:wq` y por ultimo `enter`. Cerrara el editor de terminal.
* Correr `source ~/.bash_profile`

Una ves echo esto, podras instalar composer con las instrucciones anteriores.

### Instalación de Bower

**Requerimientos**: Git y NodeJs.

En Linux, hay que correr el comando `sudo apt-get install git nodejs` para instalar ambos.

Una ves instalador basta correr `sudo npm install -g bower` para instalar bower en el sistema. Para verificar la instalación correr el comando `bower -v` para ver la version instalada.