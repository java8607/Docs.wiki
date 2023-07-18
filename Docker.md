wsl (entrar a distribución Docker)
wsl -d <<Distribución>> (Para entrar en una distribución determinada)
wsl -l  (listar distribuciones de Docker)
wsl -l -o (distribuciones disponibles para instalar)
wsl --install -d <<Distribución> (Instalar la distribución)
ubuntu config --default-user <<username>> (Permite iniciar el sistema con un usuario determinado)
passwd <<username>> (modifica la contraseña de un usuario determinado)

################### Docker ###################

docker version

docker ps (Muestra los contenedores activos)

docker ps -a (Muestra los contenedores detenidos)

docker ps -l (Muestra el último contenedor usado)

docker images (Listado con imagenes en local)

docker run (Ejecutar una imagen y crear un contenedor)

docker run -it --rm --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3.10-management

docker run --name <<nombre del contenedor>> ubuntu (Crea un contenedor con un nombre que deseemos)

docker run --name ubuntu3 -it ubuntu <<bash poner esta palabra es opcional para algunos SO>>(Modo interactivo)

docker run -d <<nombre de la imagen>> (Modo Background) (Si la imagen esta lista para correr en Background)

docker run --name <<nombre del contenedor>> o <<nombre de la imagen>> -d -it <<nombre de la imagen>>  (Modo Background) (Si no esta lista para correr en Background)

docker run --name apache -d httpd:<<nombre Tag>> (Descargar una imagen con un Tag especifico)


docker stop <<nombre del contenedor>> (Detener contenedor)

docker start <<nombre del contenedor>> (Iniciar contenedor)

docker start -i <<nombre del contenedor>> (Iniciar contenedor y además en modo interactivo)


docker rm <<ID Contenedor, Name Contenedor>>(Borrar contenedor)

docker rmi <<ID Imagen>>(Borrar imagen)

docker rmi -f <<ID Imagen>>(Borrar imagen y forzar el borrado de los contenedores asociados)


docker exec <<nombre contenedor>> <<comando>> (Ejecutar comandos en Contenedores interactivos en Background) (date, uname -a)

docker exec -it <<nombre contenedor>> bash


docker run --name ubuntu3 -d -it ubuntu top

docker attach <<nombre contenedor>> (Ejecutar el bash y ver el ultimo comando que se ha ejecutado en el container)

docker run -d ubuntu sh -c "while true; do date; done"


docker logs <<nombre contenedor>> (Se utiliza para mostrar el log de un contenedor)

docker logs <<nombre contenedor>> --tail <<numero de lineas a mostrar>>

docker logs <<nombre contenedor>> -f

docker kill <<nombre contenedor>>  (Mata los procesos de un contenedor)

docker top <<nombre contenedor>> (proceso que mas esta consumiendo recursos)

docker stats <<nombre contenedor>> (Datos del contenedor)

docker inspect <<contenedor o imagen>> (Recuperar información de imagen o contenedor)

docker inspect bd7aa > container1.txt (Enviar a un archivo con "> nombre archivo")

docker system (Ver la insfraestructura, df: Show docker disk usage, events: Get real time events from the server, info: Display system-wide information, prune: Remove unused data)

docker cp <<ubicación Nombre del archivo en disco duro>> <<contenedor>>:<<Ubicación Ej: /tmp>> (Copiar archivos del disco duro al contenedor)

docker cp <<contenedor>>:<<Ubicación Ej: /tmp/ejemplo1.txt>> <<Nombre del archivo y ubicación en el disco duro Ej: ".">> (Copiar archivos del contenedor al disco duro )

docker-compose up <> extraer imágenes configuradas en el nodo /services y luego las descarga y las monta. 