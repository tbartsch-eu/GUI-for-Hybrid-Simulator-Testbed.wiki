### Scenario: Start Testset
The following describes the functional process of the GUI interacting with external systems within in the code.

1. The lifecylce hook _NgOnInit()_ starts _readTestsetById()_ and receives the testsets incl. scenarios. 
1. A result based on the first scenario is produced. 
1. The GUI connects to the MQTT server and subscribes the data.
1. The recurring part begins as per the set runQunatity attribute. A run based on the first scenario is produced.
1. The test enviroment starts. As soon as the S/A VM is started, SpeedDreams begins and publishes data to the MQTT server.
1. A buffer starts that sends 200 runDetails attributes with _RunDetailBulk()_ in 1.5 seconds frequency.
1. The fault injection happens according to the predefined time and [https://github.com/ErgoTobi/IDP/wiki/Technical-Overview/_edit#qemu-config-json](QEMU Config JSON).
1. A timeout stops the run, checks the state and running windows get closed.
1. The lifecylce hook _NgOnDestroy()_ ends the test and stops all subscriptions. The user is led to the Result screen.


![](https://user-images.githubusercontent.com/26577392/58338688-7d831b00-7e48-11e9-8c95-329e897f1f3d.png)
