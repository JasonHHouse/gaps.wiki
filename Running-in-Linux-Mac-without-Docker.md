## Installing

_Note: To run on Linux/Mac, Gaps requires Java 11. OpenJDK 11 can be downloaded [here](https://jdk.java.net/archive/) or Oracle Java [here](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)_

Download the latest release of Gaps as a Jar, found on the [releases page](https://github.com/JasonHHouse/gaps/releases).

Extract the zip file where you want to run Gaps.

Download the latest application-custom.yml file from [master](https://github.com/JasonHHouse/gaps/blob/master/application-custom.yml)

Open the yml file in your text editor of choice. Update the _spring.datasource.url_ and _info.app.storageFolder_ to use a folder location of your choice. Save the file and move it into the same folder as the gaps.jar.

Open a command prompt and navigate to the folder. 

$ java -Dspring.config.location=classpath:file:application-custom.yml -Dspring.profiles.active=custom -jar gaps.jar

Open your preferred browser and navigate to [http://localhost:8484](http://localhost:8484)

