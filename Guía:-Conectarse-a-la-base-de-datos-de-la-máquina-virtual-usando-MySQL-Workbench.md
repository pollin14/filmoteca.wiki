Para conectase a la máquina virtual utilizando el programa MySql Workbench hay que hacer lo siguiente

+ Crear una nueva conexión.
+ Asígnale un nombre en **Connection Name**.
+ Elegir **Standard TCP/IP over SSH** en **Connection Method**.
+ En la pestaña **Parameters** poner los siguiente datos:
    + SSH Hostname **filmoteca.dev**
    + SSH Username **vagrant**
    + SSH Password **vagrant**
    + SSH key file *dejar vacío*
    + MySQL Hostname **127.0.0.1**
    + MySQL Server Port **3306**
    + Username **homestead**
    + Password **homestead**
    + Default Schema **filmoteca**
    
+ Precionar el botón **Ok**

Con esto podremos tener acceso a la base de datos dentro de la máquina virtual.