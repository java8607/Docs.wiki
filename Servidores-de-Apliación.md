===*JBOSS*===

* Wildfly8 Iniciar servidor

en la carpeta .../bin ejecutar standalone.bat o standalone.sh dependiendo del sistema operativo.

*Wildfly8 error al iniciar jboss-client

Error: Could not find or load the main class Files\Wildfly\wildfly-8.1.0.Final\bin\jboss-cli-logging.properties

Error: no se ha encontrado o cargado la clase principal Files\wildfly-8.1.0.Final\bin\jboss-cli-logging.properties

La solución fue la siguiente:

En el archivo jboss-client.bat

Localizar esto:

Line 62: set "JAVA_OPTS=%JAVA_OPTS% -Djboss.modules.system.pkgs=com.sun.java.swing"
Line 66: set "JAVA_OPTS=%JAVA_OPTS% -Dlogging.configuration=file:%JBOSS_HOME%\bin\jboss-cli-logging.properties"

cambiar a esto:

Line 62: set JAVA_OPTS=%JAVA_OPTS% "-Djboss.modules.system.pkgs=com.sun.java.swing"
Line 66: set JAVA_OPTS=%JAVA_OPTS% "-Dlogging.configuration=file:%JBOSS_HOME%\bin\jboss-cli-logging.properties"





