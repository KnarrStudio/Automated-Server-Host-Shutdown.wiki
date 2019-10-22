# Automated-Server-Host-Shutdown wiki!  

### Purpose: 
Completely automate the Power off procedures in the event that we need to shut down for a power outage.

**The script will perform the following:**  
1. The Administrator will be asked to agree to the above statement with the understand of the below tasks  
2. Verify that no systems are running on Snapshots    
3. Create Clones of some systems  
4. Create snapshots of some systems  
5. Shutdown systems based on an order in the ServerList.csv  
6. Put the Hosts in Maintenance Mode  
7. Shutdown the Hosts  

***

### Version Road Map:  
Major features and the tasks to define the version  
* v1.0 - First operational version.  First Release.    
* v0.1 - The tasks to complete to get to the major version  
* v1.1 - The first operational version with new feature (task)  
* v1.1.1 - The first operational version with a new feature and bug fix  

**v0.Beta**  
*   0.1. Stop Services that need to be stopped  
*   0.2. Turn off DRS  
*   0.3. Move VM's to specific Host and Snapshot  
*   0.4. Power off VM's  
*   0.5. Put Hosts in maintenance mode  
*   0.6. Shut down Hosts  

**v1.0. Automate the Shutdown procedures**  
*   1.1. Remove Hosts from Maintenance mode  
*   1.2. Start Powering on VM's in a specific order  
*   1.3. Start services that may have been set to "disabled" or "manual"  
*   1.4. Turn DRS back on  

**v2.0. Automate the Power On procedure after turning the Hosts back on.**  
*   2.1. Log the operations to provide a report of and timeline  
 
**v3.0. Logging and Reports**   
*   3.1. Full power outage with logging  
*   3.2. Emergency Power off all servers  
*   3.3. Put all hosts in Maintenance mode  
*   3.4. Do a "Dry Run" with logging  
*   3.5. Power on or off specific servers based on Tags or Host  
*   3.6. Shutdown with or without Snapshots  
*   3.7. Remove all Snapshots and create new for shutdown  
*   3.7. Clone some systems  

**v4.0. Allow Admin to select different options**  
*   4.1. Restart all workstations  

**5. Other Features**  

