There are 3 different ways to run the application. But first open up Eclipse, you previously have [[set up|Setup-Eclipse]]. 

## 1) Debugging inside of Eclipse

1. Create a _Run Configuration_ with "jetty:run" as goal for the _webapp_ project.
   ![eclipse run](http://i.imgur.com/dwACYmd.png)

2. Save configuration and run it. If the program runs properly the console should look something like this:
   ![eclipse run2](http://i.imgur.com/UZXVJIp.png)

3. Use your browser to open http://localhost:8080/election

***

## 2) Running a build executable jar

1. Run the Maven command "Install" on the root project, to build all files.
   ![eclipse build1](http://i.imgur.com/fvcN51B.png)
2. The build might take some seconds. In the end there should be an "BUILD SUCCESS".
   ![eclipse build2](http://i.imgur.com/v13HHJO.png)
3. Go to the "server" subproject directory, navigate to target. There you should find an executable jar. You can start it with _java -jar [...].jar_.
   ![eclipse build3](http://i.imgur.com/wFn3GVG.png)
3. Use your browser to open http://localhost:9191/

***

## 3) Running a build war file with Tomcat
1. Follow the same steps from the previous part: Run the "Install" command, wait for the "BUILD SUCCESS" message in the console.
2. Go to the "server" subproject directory, navigate to target. There you should find a war file. Import this file to your tomcat server. Usually its administration GUI is available from "[...]/manager/html/".
3. After importing the war file, you should be able to click the link "Spatial Election" in the list of Tomcat applications. It will guide you to the project website.