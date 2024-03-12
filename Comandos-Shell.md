## Comands
* $@ -> All args
* /dev/null 2>&1 -> Disable sending emails
* -lt -> less than
* -gt -> greater than
* -f -> File exist
* $expr -> Evaluates a given expression and displays 
* echo $value > file -> print in the file content
* Nohup -> Still running the process even if closed the shell windows 

## Crontab comands
crontab -e: se utiliza para editar crontabs del sistema. Este comando creará un nuevo crontab si aún no se ha hecho.
crontab -l: se utiliza para ver las entradas crontab (trabajos cron) y mostrar el contenido del archivo crontab del sistema.
crontab -r: eliminará el archivo crontab actual.
crontab -i: mostrará un aviso antes de eliminar el crontab de un usuario. Se recomienda utilizarlo junto con el indicador -r, convirtiéndolo en el indicador -ri.