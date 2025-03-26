### Cambiar de usuario
su nombre_usuario

### Crear directorio
mkdir directorio

### Copiar todos los archivos de la ruta actual a otro directorio
cp * nombredirectorio

### Borrar archivo
rm -r nombre_directorio

### Copiar archivo
cp -r nombre_archivo ../ruta_directorio

### Cambiar nombre archivo
mv nombre_archivo_viejo nombre_archivo_nuevo

### Dar permisos a un Script Sh
 chmod +x nombre_archivo.sh

### Mostrar contenido de un directorio
ls

### Comprimir archivos
gzip -9 nombre-archivo-no-directorio
tar -zcvf nombre-archivo-resultante.tar.gz nombre-directorio-o-archivo

### Descomprimir archivos
gzip -d nombre-archivo-comprimido.gz
tar -xvzf archivo-comprimido.tar.gz

### Imprmir la ruta del directorio actual
pwd

### Limpiar archivos .log
> output.log

### Mover varios archivos
mv [OPTIONS] source(Puede usar patrones (*)) destination

### Procesos que corren sobre un puerto
 ps -fea |grep 9090

### Dividir archivo en varios
 split [opciones] archivo_original.ext prefijo

* Opciones
* -l (de "lineas")
* -b (de "byte")
* -n (de "partes")

### Permisos a carpeta
Cambiar la propiedad de la carpeta para que sea propiedad de "tomcat":
sudo chown tomcat:tomcat /ruta/de/la/carpeta

Asignar permisos adecuados (por ejemplo, lectura, escritura y ejecución):
sudo chmod 755 /ruta/de/la/carpeta

777: rwxrwxrwx
Propietario: lectura, escritura, ejecución.
Grupo: lectura, escritura, ejecución.
Otros: lectura, escritura, ejecución.
Descripción: Todos tienen permisos completos sobre el archivo o directorio (no recomendado por razones de seguridad).

755: rwxr-xr-x
Propietario: lectura, escritura, ejecución.
Grupo: lectura, ejecución.
Otros: lectura, ejecución.
Descripción: El propietario tiene permisos completos, mientras que los demás solo pueden leer y ejecutar (comúnmente usado para directorios y archivos ejecutables).

644: rw-r--r--
Propietario: lectura, escritura.
Grupo: lectura.
Otros: lectura.
Descripción: El propietario tiene permisos de lectura y escritura, mientras que el grupo y otros solo pueden leer. Este es un permiso común para archivos de texto o archivos de configuración.

700: rwx------
Propietario: lectura, escritura, ejecución.
Grupo: sin permisos.
Otros: sin permisos.
Descripción: Solo el propietario tiene acceso completo al archivo o directorio.

750: rwxr-x---
Propietario: lectura, escritura, ejecución.
Grupo: lectura, ejecución.
Otros: sin permisos.
Descripción: El propietario tiene permisos completos, el grupo puede leer y ejecutar, pero los demás no tienen acceso.

600: rw-------
Propietario: lectura, escritura.
Grupo: sin permisos.
Otros: sin permisos.
Descripción: Solo el propietario puede leer y escribir; nadie más tiene acceso.

555: r-xr-xr-x
Propietario: lectura, ejecución.
Grupo: lectura, ejecución.
Otros: lectura, ejecución.
Descripción: Todos pueden leer y ejecutar, pero nadie puede modificar el archivo.

444: r--r--r--
Propietario: lectura.
Grupo: lectura.
Otros: lectura.
Descripción: Solo lectura para todos, nadie puede escribir o ejecutar.
