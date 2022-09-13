# Comandos

* Añadir jar a carpeta local .m2

mvn install:install-file -Dfile=C:\Users\Usuario\Documents\Dependencias\lib-2.0.jar -DgroupId=nameGroup -DartifactId=nameArtifact -Dversion=1.0 -Dpackaging=jar

# Run all the unit test classes.
$ mvn test

# Run a single test class.
$ mvn -Dtest=TestApp1 test

# Run multiple test classes.
$ mvn -Dtest=TestApp1,TestApp2 test

# Run a single test method from a test class.
$ mvn -Dtest=TestApp1#methodname test

# Run all test methods that match pattern 'testHello*' from a test class.
$ mvn -Dtest=TestApp1#testHello* test

# Run all test methods match pattern 'testHello*' and 'testMagic*' from a test class.
$ mvn -Dtest=TestApp1#testHello*+testMagic* test

# Skip test of dependencies

<plugin>
...
 <configuration>
   <skipTests>true</skipTests>
 </configuration>
</plugin>