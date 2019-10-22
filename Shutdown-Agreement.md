# ﻿Shutdown Agreement   

This agreement is an understanding that you will be taking services offline and that you have the permission of a government official to perform this act.   

This script will shut down all of the servers and hosts in the environment.  The most common reason to perform this is due to a power outages.  

Although unlikely, the potential for things to go wrong is always there.  

The script will perform the following:  
1. The Administrator will be asked to agree to the above statement with the understand of the below tasks.  
2. Verify that no systems are running on Snapshots.  
3. Create Clones of some systems  
4. Create snapshots of some systems  
5. Shutdown systems based on an order in the ServerList.csv  
6. Put the Hosts in Maintenance Mode  
7. Shutdown the Hosts  
8. Log the agreement and the administrator performing the operation  

All Services will be unavailable until the servers have been restarted.  