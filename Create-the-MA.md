## Create the MA
### Copy extension files
Copy the following files to the Extensions folder on the FIM Synchronization Service server. (Typically ```C:\Program Files\Microsoft Forefront Identity Manager\2010\Synchronization Service\Extensions```)

* Lithnet.SshMA.dll
* Lithnet.Logging.dll
* [Renci.SshNet.dll](https://sshnet.codeplex.com/releases/)

### Create the MA data folder
* Follow the instructions at [[configure the MA data folder]] to prepare the data folder
* Copy the [[MA configuration file|create the MA configuration file]] to the data folder

### Create the MA
* In the Synchronization Service client, click ```Actions``` -> ```Create...```
* Select ```Extensible Connectivity 2.0``` as the management agent type, and provide a name for the MA
* Select ```Process``` as the architecture type, and ensure ```Run this management agent in a separate process``` is unticked

![](images/createma1.png)
* Click ```Next```
* Browse to the extensions folder and select ```Lithnet.SshMA.dll```
* Click ```Refesh Interfaces```, followed by ```Next```

![](images/createma2.png)
* Provide the host name and port
* Specify the full path to the MA configuration file
* Select either ```Username/Password``` or ```Username/Key``` for the ```Authentication mode``` parameter
* If using key based authentication, then specify the path to the private key file
* Specify the username and password for the account or the private key file
* Specify the log file location (ensure the sync service account has write permissions to this folder)

![](images/createma3.png)
* Click ```Next``` on the ```Configure Partitions and Hierarchies``` page
* Select the object types you want to manage

![](images/createma4.png)
* Select the attributes you want to manage. Ensure that 'entry-dn' is selected

![](images/createma5.png)
* Click ```Next``` on the ```Configure Anchors``` page

![](images/createma6.png)
* Configure any connector filters and join and project rules on the following pages
* Define your attribute flows

![](images/createma7.png)
* Configure the deprovisioning action as appropriate for your environment

![](images/createma8.png)
* Configure password management if appropriate. Remember to enable this MA as a password synchronization target in the MA that provides the incoming password changes

![](images/createma9.png)

The management agent is now configured. After you have created the appropriate run profiles, perform a full import to create any required placeholder objects before running a full sync on the MA.