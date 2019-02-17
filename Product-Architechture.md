   # Identified sub system list:

   |sl no| sub system name|
   |-----|---------------------------------|
   |1|Storage unit|
   |2| Sowing unit|
   |3| Power supply unit|
   |4| Digging unit|
   |5| Movement unit|
   |6| Watering unit|

## Clustering of Sub systems:

![](https://user-images.githubusercontent.com/46896333/52908995-4d0a6e80-32a6-11e9-9b05-7504f518f5d2.PNG)


 ## Interaction details:
  
 ###   Sub system 1:Storage unit
 
  |||Sowing unit|Power supply unit|Digging unit|Movement unit|Watering unit|
  |--|--|-------|-----------------|------------|-------------|--------------|
  ||Energy|0|0|0|0|0|
  |Storage|Data|0|0|0|0|0|
  |unit|material|1|0|0|0|1|
  ||spacial|1|0|0|0|1|

  ###   Sub system 2:Sowing unit
 
  |||Storage unit|Power supply unit|Digging unit|Movement unit|Watering unit|
  |--|--|-------|-----------------|------------|-------------|--------------|
  ||Energy|0|0|0|0|0|
  |Sowing |Data|0|0|0|0|0|
  |unit|material|0|0|0|0|0|
  ||spacial|0|0|1|0|0|

  ###   Sub system 3:Power suppply unit
 
  |||Storage unit|Sowing unit|Digging unit|Movement unit|Watering unit|
  |--|--|-------|-----------------|------------|-------------|--------------|
  ||Energy|1|1|1|1|1|
  |Power supply|Data|0|0|0|0|0|
  |unit|material|0|0|0|0|0|
  ||spacial|1|1|1|0|0|

  ###   Sub system 4:Digging unit 
 
  |||Storage unit|Sowing unit|Power supply unit|Movement unit|Watering unit|
  |--|--|-------|-----------------|------------|-------------|--------------|
  ||Energy|0|0|0|0|0|
  |Digging|Data|0|0|0|0|0|
  |unit|material|0|0|0|0|0|
  ||spacial|0|1|0|0|0|

   ###   Sub system 5:Movement unit
 
  |||storage unit|sowing unit|Power supply unit|Digging unit|Watering unit|
  |--|--|-------|-----------------|------------|-------------|--------------|
  ||Energy|0|0|0|0|0|
  |Movement|Data|0|0|0|0|0|
  |unit|material|0|0|0|0|0|
  ||spacial|0|0|1|0|0|

  ###   Sub system 6:Watering unit
 
  |||Storage unit|Sowing unit|Power supply unit|Digging unit|Movement unit|
  |--|--|-------|-----------------|------------|-------------|--------------|
  ||Energy|0|0|0|0|0|
  |Watering|Data|0|0|0|0|0|
  |unit|material|0|0|0|0|0|
  ||spacial|1|0|1|0|0|

 

