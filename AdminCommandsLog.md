## Admin commands log
**Compile Device I/O on Orange Pi Zero** [Armbian Bionic](https://www.armbian.com/orange-pi-zero/)  
export JAVA_HOME=/usr/local/lib/zulu11  
export CROSS_TOOL=/usr/bin/  
make

**Add compiled Device I/O lib v1.1 to a local maven repo**  
mvn install:install-file -Dfile=dio.jar -DgroupId=jdk.dio -DartifactId=device-io -Dversion=1.1 -Dpackaging=jar -DgeneratePom=true