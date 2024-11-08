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
