## Admin commands log

**Add compiled Device I/O lib v1.1 to a local maven repo:**  
mvn install:install-file -Dfile=dio.jar -DgroupId=jdk.dio -DartifactId=device-io -Dversion=1.1 -Dpackaging=jar -DgeneratePom=true