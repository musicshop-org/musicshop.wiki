Source: https://www.jetbrains.com/help/idea/tutorial-remote-debug.html

1. Create a new Run Configuration by clicking on edit configurations

![image](https://user-images.githubusercontent.com/50778781/162641432-bc7bdbe1-8989-4bd4-829b-91eb56b3a124.png)

2. Click on the + button and select Remote JVM Debug

3. Configure/use the following properties:

**Name:** configure how this run configuration will be called. The name can be anything, including the default value.

**Host:** the address of the machine where the host app will run. In our case 10.0.40.163 for the Customer Database Server

**Command line arguments for remote JVM:** the VM options that the host application needs to be started with. We will use them in the other run/debug configuration. You can copy them now or get back to this field later.

Example:

![image](https://user-images.githubusercontent.com/50778781/162641621-8cdb3f68-8394-41c2-825d-def81f58a246.png)


4. Click Apply

Now we can run the app on the server using [tmux](https://github.com/musicshop-org/musicshop/wiki/Handle-Sessions-Using-Tmux-(in-FHV-VMs)) and the parameters we copied earlier.
Example:
```
java -jar -agentlib:jdwp=transport=dt_socket,server=y,suspend=n,address=*:5005 remote-debug.jar
```

Once the program runs on the server we can start our Debug session in IntelliJ
