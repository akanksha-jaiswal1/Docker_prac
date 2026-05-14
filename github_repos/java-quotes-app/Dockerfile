#bASE iMAGE

FROM eclipse-temurin:17-jdk

#working directory for the app
WORKDIR /app

# copy the code from your host to your container
COPY src/Main.java /app/Main.java

COPY quotes.txt quotes.txt

#run the commands to install libs or to compile code
RUN javac Main.java

#Expose th eport
EXPOSE 8000

#keep it running
CMD ["java","Main"]
