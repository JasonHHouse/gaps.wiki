## Installing

_Note: To run on Linux/Mac, Gaps requires Java 11. OpenJDK 11 can be downloaded [here](https://jdk.java.net/archive/) or Oracle Java [here](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html)_

Download the latest release of Gaps as a Jar, found on the [releases page](https://github.com/JasonHHouse/gaps/releases).

Extract the zip file where you want to run Gaps.

Download the latest application-custom.yml file from [master](https://github.com/JasonHHouse/gaps/blob/master/application-custom.yml)

In <pre>/Applications/GapsAsJar/application-custom.yml</pre> change the following:
<pre>url: jdbc:sqlite:/Applications/GapsAsJar/data/gaps.db #Change to folder that gaps has permission to read, write, and delete in.</pre>
and
<pre>storageFolder: /Applications/GapsAsJar/data #Change to folder that gaps has permission to read, write, and delete in.</pre>

in <pre>~/Library/LaunchAgents</pre> create the file: <pre>org.user.gaps.plist</pre> with the following content:

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
    <dict>
	<key>EnvironmentVariables</key>
    	<dict>
        	<key>PATH</key>
        	<string>/Library/Java/Home/bin:$PATH</string>
    	</dict>
		<key>WorkingDirectory</key>
    	<string>/Applications/GapsAsJar</string>
        <key>Label</key>
        <string>org.user.gaps.plist</string>
        <key>ProgramArguments</key>
          <array>
            <string>/usr/bin/java</string>
            <string>-Dspring.config.location=classpath:file:application-custom.yml</string>
            <string>-Dspring.profiles.active=custom</string>
            <string>-jar</string>
            <string>gaps.jar</string>
         </array>
        <key>RunAtLoad</key>
            <true/>
        <key>KeepAlive</key>
            <true/>
        <key>StandardErrorPath</key>
            <string>logs/gaps-launchd.log</string>
        <key>StandardOutPath</key>
            <string>logs/gaps-launchd.log</string>
    </dict>
</plist>
```

Save it then start Gaps with <pre># launchctl load org.user.gaps.plist</pre>

Launch the browser to http://localhost:8484/ and configure.

Open your preferred browser and navigate to [http://localhost:8484](http://localhost:8484)

