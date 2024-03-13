## Comands
* $@ -> All args
* /dev/null 2>&1 -> Disable sending emails
* -lt -> less than
* -gt -> greater than
* -f -> File exist
* $expr -> Evaluates a given expression and displays 
* echo $value > file -> print in the file content
* nohup -> Still running the process even if closed the shell windows.
* -mtime -> The primary shall evaluate as true if the file modification time subtracted from the initialization time, divided by 86400 (with any 
            remainder discarded), is n. 
            +n More than n.
            n Exactly n.
            -n Less than n.
            You can write -mtime 6 or -mtime -6 or -mtime +6:

            Using 6 without sign means "equal to 6 days old — so modified between 'now - 6 * 86400' and 'now - 7 * 86400'" (because fractional days are 
            discarded).
            Using -6 means "less than 6 days old — so modified on or after 'now - 6 * 86400'".
            Using +6 means "more than 6 days old — so modified on or before 'now - 7 * 86400'" (where the 7 is a little unexpected, perhaps).

## Crontab comands
crontab -e: se utiliza para editar crontabs del sistema. Este comando creará un nuevo crontab si aún no se ha hecho.
crontab -l: se utiliza para ver las entradas crontab (trabajos cron) y mostrar el contenido del archivo crontab del sistema.
crontab -r: eliminará el archivo crontab actual.
crontab -i: mostrará un aviso antes de eliminar el crontab de un usuario. Se recomienda utilizarlo junto con el indicador -r, convirtiéndolo en el indicador -ri.