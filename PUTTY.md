Es un servidor que permite que desde windows nos conectemos al ubuntu. 

Desde el servidor Putty nos conectamos e instalamos VSFTPD (es como un explorador de windows)

**sudo apt-get install vsftpd**

Una vez instalado hay que configurarlo, nos vamos al raiz **cd**, la configuración la realizamos desde **etc**, lo listamos **ls** para comprobar que aparece **vsftpd**. 

Hemos comprobado que aparece listado y le vamos a hacer una copia de seguridad. 

**sudo cp vsftpd.conf vsftpd.old**

si volvemos a realizar un listado nos deben de aparecer los dos. Despues editaremos el fichero desde **nano** para asi configurarlo (fijarse en las lineas no comentadas, es decir sin #)

**sudo nano vsftpd.conf**

Lo primero que tenemos que hacer es desactivar el usuario anonimo porque si no lo hacemos puede facilitar el acceso de intrusos. 
El anonimo aparece en la siguiente linea: 

(#)allow anonymous FTP?, si ponemos (#) al lado de anonymous =YES, quiere decir que estamos comentando la linea, lo cambiamos y lo quitamos, no elimina la linea pero la desactiva. 

Lo segundo que haremos es buscar la linea (#) write_enable=YES, esta linea esta comentada, la vamos a descomentar quitando el asterisco, asi los usuarios que se conecten a la red podran descargar cosas pero no podran subir cosas nuevas. 
A continuación vamos a descomentar la linea que pone (#)local_ umask=022, descomentamos, asi permitimos a los usuarios que vean su carpeta personal y que no sean capaces de navegar por el resto del sistema, haciendo esto prohibimos que cualquier usuario pueda modificar cualquier archivo del sistema. 
Para apoyar la configuración anterior vamos a buscar una linea llamada chroot_local_usur= YES que aparece sin comentar y la comentamos, esta linea es la que tambien nos va ayudar a que cada usuario pueda acceder unicamente a su carpeta personal. 
Ya tenemos la configuración realizada por lo tanto tenemos que guardarla con CTRL O y despues salimos con CTRL X. 
Y por ultimo tenemos que reiniciar el servidor para que asi tenga en cuenta los cambios que hemos hecho en el archivo de configuración. 

**sudo/etc/init.d/vsftpd restart