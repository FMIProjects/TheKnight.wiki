# Factory

* Used by the [Map2Cell](https://github.com/FMIProjects/TheKnight/blob/main/Assets/Scripts/ProcedualGeneration/MapCell.cs) class that encapsulates the data of a 2x2 map cell.
* Needed to dynamically create new instances of this class.

![Screenshot-2024-05-20-195007.png](https://i.postimg.cc/2yrZvBGT/Screenshot-2024-05-20-195007.png)

# Singleton

* Used by the [DataPersistanceManager](https://github.com/FMIProjects/TheKnight/blob/main/Assets/Scripts/DataPersistance/DataPersistanceManager.cs) class that manages the save/load system.
* Needed to be only one instance => we need to maintain data for switching game scenes also.

![Screenshot-2024-05-28-134727.png](https://i.postimg.cc/bwkT9Rr7/Screenshot-2024-05-28-134727.png)
