# What is Oracle Net Manager?

Oracle Net Manager is a graphical user interface tool that combines configuration abilities with Oracle Names component control to provide an integrated environment for configuring and managing Oracle Net. It can be used on either the client or server. Oracle Net Manager is also integrated with Oracle Enterprise Manager. [Or](https://docs.oracle.com/cd/B10501_01/network.920/a96580/admintoo.htm)

## What Can You Configure with It?

## You can use Oracle Net Manager to configure the following network components:

Listeners — Create and configure listeners to receive client connections.
Naming — Define connect identifiers and map them to connect descriptors to identify the network location and identification of a service.
Naming Methods — Configure the ways connect identifiers are resolved to connect descriptors.
Profiles — Configure preferences for enabling and configuring Oracle Net features on the client or server. [Oracle](https://docs.oracle.com/en/database/oracle/oracle-database/26/netag/using-oracle-net-manager-configure-oracle-net-services.html)

The Interface
The Oracle Net Manager interface includes a toolbar and menu options, as well as property sheets for configuring network components. The navigator pane provides a tree view of network objects and the objects they contain, organized in a folder hierarchy. You can expand and collapse the folders to monitor or manage objects such as connect identifiers, listeners, and profiles. Click an object to make changes to it. [Oracle](https://docs.oracle.com/en/database/oracle/oracle-database/26/netag/using-oracle-net-manager-configure-oracle-net-services.html)

Oracle Net Manager is the central tool for setting up how Oracle clients and servers find and talk to each other across a network.


**Execute the netmgr tool**
<img width="1397" height="780" alt="image" src="https://github.com/user-attachments/assets/193e9711-4d66-49e8-991c-0489ba3f56cb" />

Select Listener, then Add Address:-
After start the database, we have to go linux command put : netmgr
Then right hand side that dialogue box will open

After that have to click on local, inside that listners are there, we have put the listners name

**Choose the Name of the Lsitener**
Here I have put listner name “LISTEN” there I have to put the host as ip address and default port 1521


After start the database, we have to go linux command put : netmgr
<img width="1152" height="707" alt="image" src="https://github.com/user-attachments/assets/e1d4aca0-957e-4a20-a025-df87b0e03623" />
<img width="1120" height="671" alt="image" src="https://github.com/user-attachments/assets/7d2bdc31-e044-47de-a47b-05e928f8ecea" />
Here I have create two listner “LISTEN” and “LISTNER2” for that ip address can be same but port must be different.
<img width="1116" height="690" alt="image" src="https://github.com/user-attachments/assets/93d77924-15b2-4da2-a225-086bbefc6ef4" />
Select Service Naming and Add service Naming -

<img width="1117" height="651" alt="image" src="https://github.com/user-attachments/assets/26d38f5b-86f5-467f-9a51-36ac6168ec02" />
Select next and select TCP / IP protocol -
<img width="1137" height="652" alt="image" src="https://github.com/user-attachments/assets/f175ed06-0e2a-43ed-8c9f-5bfbf0f93562" />
Select Host Name and Given IP Address -
<img width="1146" height="672" alt="image" src="https://github.com/user-attachments/assets/114008ae-74f4-4f63-be03-e15ddad8da18" />
Select serive name and Connection Type -
<img width="1182" height="732" alt="image" src="https://github.com/user-attachments/assets/3794180e-8fa1-49be-bb00-e8325bbecda4" />
Select Next Button and finish -
<img width="1157" height="655" alt="image" src="https://github.com/user-attachments/assets/49eca3d9-22b1-42ec-ace9-d147d9c4fbe8" />
Select Save network Configuration and Exit Netmgr -
<img width="1132" height="707" alt="image" src="https://github.com/user-attachments/assets/497fca3d-e8e9-41c6-9600-60dc874b4c14" />
After Saving the configuration, start the listener:-
<img width="977" height="656" alt="image" src="https://github.com/user-attachments/assets/3a2d53e0-1a51-42d0-8878-3af29c077515" />
Check listener status -
<img width="897" height="497" alt="image" src="https://github.com/user-attachments/assets/13e87741-9bbf-450a-aa5e-a6d0dbbfa54b" />
Check tns service ping for check it working -



















