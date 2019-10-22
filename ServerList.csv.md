| Servers_Names | Shutdown_Order | Startup_Order | SnapShot_Mem | SnapShot_NoMem | Clone |  
| ------------- |:--------------:| :------------:| :-----------:| :-------------:| :----:|     
| SQL1          | 1              | 2             | 1            | 0              | 0     |   
| DC1           | 3              | 1             | 0            | 1              | 0     |   
| DHCP1         | 2              | 2             | 0            | 0              | 1     |   
| DC2           | 2              | 2             | 0            | 1              | 0     |   
| ESXi1         | 0              | 1             | 0            | 0              | 0     |   


0 - Should be used to indicate a No or a Nothing    
1-99 - Used to indicate the order with #1 being first.  When there are 2 or more numbers the same it just means that the order is not important.   
