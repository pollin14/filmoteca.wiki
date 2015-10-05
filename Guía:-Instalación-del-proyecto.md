## Contenido

* <a href="#introducción">Introducción</a>
* <a href="#requisitos">Requisitos</a>
* <a href="#instalación-de-github">Configuración de github</a>
* <a href="#instalación-del-proyecto">Instalación del proyecto</a>
* <a href="#configuración">Configuración</a>
* <a href="#notas-finales">Notas finales</a>

## Introducción

Aquí se describe como instalar este proyecto para ser probado y desarrollado.

## Requisitos.

Se debe de tener instalado *Git* y *Vagrant* (ver [Guía: Instalación de herramientas de desarrollo](https://github.com/pollin14/filmoteca/wiki/Gu%C3%ADa:-Instalaci%C3%B3n-de-herramientas-de-desarrollo))

## Configuración de github

Para poder compartir el código con el resto del equipo se utilizará el servicio [Github](https://github.com) el cual es como un _dropbox_ de código. Entonces se deberá crear una cuenta en _github_ y generar las llaves publicas y privadas para poder subir y bajar cambios en el almacén (repository en inglés) de código.

Una vez que se tenga la cuenta en _github_ hay que generar las llaves. Primeramente debemos estar parados en el directorio __.ssh__. Para hacer esto ejecutamos el comando:

```bash
cd ~/.ssh 
```

Ahora podemos generar las llaves con el comando (pon tu email):

```bash
ssh-keygen -t rsa -C "your_email@example.com" 
```

Este comando te pedirá un nombre para las llaves, a este archivo le llamaremos **github_rsa**. Después te pedirá una *frase de paso* (passphrase en inglés) la cual es una *contraseña* y es opcional. Presionar *enter* para no usar una *passphrase*.

Ahora agregamos las llaves al agente de llaves con los siguientes comandos

```bash
eval 'ssh-agent -s' 
```

```bash
 ssh-add ~/.ssh/github_rsa 
```

Por último, debemos copiar al portapapeles todo el contenido **github_rsa.pub** dentro de la carpeta **.ssh**.

Podemos hacerlo con el comando

```bash
xclip -sel clip < ~/.ssh/github_rsa.pub 

o en Mac con el comando
pbcopy < ~/.ssh/github_rsa.pub 
```
o abriendo y copiando manualmente el archivo.

Ahora hay que agregar el contenido copiado previamente al panel de control de Github. La siguiente secuencia de imágenes describe el proceso.

Entrando al panel de control. ![panel de control](https://github-images.s3.amazonaws.com/help/settings/userbar-account-settings.png)

Entrando al SSH keys. ![entrada del menú SSH keys](https://github-images.s3.amazonaws.com/help/settings/settings-sidebar-ssh-keys.png)

Agregando una llave SSH. ![agregando una llave](https://github-images.s3.amazonaws.com/help/settings/ssh-add-ssh-key.png)

Pegar la llave y ponerle un título. ![pegando la llave](https://github-images.s3.amazonaws.com/help/settings/ssh-key-paste.png) 

Guardar la llave. ![guardando la llave](https://github-images.s3.amazonaws.com/help/settings/ssh-add-key.png)

Verificar la configuración de la llave pública en GitHub:

```bash
ssh -T git@github.com
```

Referencia: [Generando llaves de SSH](https://help.github.com/articles/generating-ssh-keys)

## Instalación del proyecto

Estando en la carpeta donde se desea almacenar el proyecto ejecutar

```bash
 git clone git@github.com:pollin14/filmoteca.git 
```

Este comando creará una carpeta llamada __filmoteca__ la cual contendrá todo el código necesario para hacer andar el proyecto.

Después entramos a la carpeta __filmoteca__ y ejecutar

``` bash
vagrant up 
```

Este comando creará y configurará la máquina virtual donde correrá el proyecto, incluyendo el servidor web, el de base de datos y todos los paquetes necesarios para poder desarrollar el proyecto.

Cuando el comando termine, tenemos que apagar y reiniciar la máquina virtual (esto se tiene que hacer cada vez que se apague o encienda la máquina real). Para lograr esto usamos ```vagrant halt``` y ```vagrant up``` parara apagarla y encenderla respectivamente.

Una vez que la máquina virtual esté iniciada se podrán ver los archivos de servidor poniendo la IP **192.168.33.11** en el navegador. Podremos ver el sitio entrando a **192.168.33.11/filmoteca/public**. No obstante, deseamos entrar al sitio escribiendo en el navegador **filmoteca.dev** (dev es la abreviación de *development*, desarrollo en español). Para lograr esto debemos correr el primer comando si usamos *linux* y el segundo si usamos *mac*

```bash
sudo echo '192.168.33.11 filmoteca.dev' >> /etc/hosts
```

``` bash
sudo echo '192.168.33.11 filmoteca.dev' >> /private/etc/hosts
```

## Configuración

Hay que realizar un par de configuraciones manualmente. La primera es crear el usuario que sera el administrador.

Para lograr esto correr el comando con la información adecuada.

```bash
php artisan create:user username email password Admin
```

## Notas finales

La máquina virtual tiene todo lo necesario para desarrollar el proyecto, pero debería usarse únicamente como servidor web y servisor de base de datos. Así que se recomienda instalar todas las herramientas de desarrollo listadas en la [Guía de instalación de herramientas de desarrollo](https://github.com/pollin14/filmoteca/wiki/Gu%C3%ADa:-Instalaci%C3%B3n-de-herramientas-de-desarrollo). 

Además, es importante saber, que cuando se hacen cambios en los archivos de la máquina real, esto automáticamente se actualizan el servidor de la máquina virtual y no es necesario copiarlos o modificarlo hacia o en la máquina virtual. 