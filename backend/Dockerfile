# Paso 1: Usar una imagen de Java para correr el programa
FROM eclipse-temurin:21-jdk-alpine

# Paso 2: Copiar el archivo ejecutable que crearemos
COPY target/*.jar app.jar

# Paso 3: Abrir el puerto 8080
EXPOSE 8080

# Paso 4: Arrancar la aplicación
ENTRYPOINT ["java","-jar","/app.jar"]