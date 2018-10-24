**Snapchat performs all time- and performance requiring task asynchronously**  

## How it works:
* **Sending the snap**  
Snapchat saves a part of the world including attributes of the current environment and player states to either a local SQLite file or a MySQL server.  

* **Opening the snap**  
The saved data is retrieved and then pasted to a "grid cell" in the appropriate Snapchat world based on the environment the snap was created. This cell is then removed once the snap has been viewed or unloaded.  
<br>

## Loading statistics (rough)
*All of the below is performed asynchronously and with a range setting of 100 blocks.*  

Depending on your server specifications you can expect something in between these statistics.  
Most likely closer to that of the stats of my local pc.  
<br>

* **Locally on my PC**  

| Statistic                   | Time                           |
| --------------------------- | ------------------------------ |
| Retrieving snap from SQLite | Instant (Approx 0.005 seconds) |
| Retrieving snap from MySQL  | **Missing**                    |
| Pasting/building the Snap   | 0.5 - 2.0 seconds              |  
<br>

* **On my official terrible test server (2$ a month)**  

| Statistic                   | Time                           |
| --------------------------- | ------------------------------ |
| Retrieving snap from SQLite | 0.5 - 2.0 seconds              |
| Retrieving snap from MySQL  | **Missing**                    |
| Pasting/building the Snap   | 4.0 - 6.0 seconds              |  