# Conceptual Design Continued

## Assigned weights for prioritized objectives
Objective|Weightage
-|-
Stress Relief|10
Entertainment|9
Safety|8
Mobility|7
Ruggedness|5
##  PUGH Chart
Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|Design Idea 5
-|-|-|-|-|-|-
Stress Relief|10|Datum|0|-|0|0
Entertainment|9|Datum|-|0|0|0
Safety|8|Datum|-|0|0|-
Mobility|7|Datum|+|-|-|-
Ruggedness|5|Datum|0|0|0|0
+Score|-|0|7|0|0|0
-Score|-|0|17|17|7|15
Total|-|0|-10|-17|-7|-15
## Justification of PUGH Chart
### Design Idea NO. ONE
Objective|Score Given|Justification
-|-|-
Stress Relief|0|Datum 
Entertainment|0|Datum
Safety|0|Datum
Mobility|0|Datum
Ruggedness|0|Datum
### Design Idea NO. TWO
Objective|Score Given|Justification
-|-|-
Stress Relief|0|Because it relieves same amount of stress as datum 
Entertainment|-9|It is less entertaining when compared to datum
Safety|-8|It ain't safe because of the klann linkage
Mobility|7|It can be easily moved
Ruggedness|0|Same as datum
### Design Idea NO. THREE
Objective|Score Given|Justification
-|-|-
Stress Relief|-10|Because it scares user due to snake 
Entertainment|0|It is as entertaining as datum
Safety|0|It is safe as datum
Mobility|-7|It can not be easily moved
Ruggedness|0|Same as datum
### Design Idea NO. FOUR
Objective|Score Given|Justification
-|-|-
Stress Relief|0|Because it relieves same amount of stress as datum 
Entertainment|0|It is as entertaining as datum
Safety|0|It is safe as datum
Mobility|-7|It can not be easily moved
Ruggedness|0|Same as datum
### Design Idea NO. FIVE
Objective|Score Given|Justification
-|-|-
Stress Relief|0|Because it relieves same amount of stress as datum 
Entertainment|0|It is as entertaining as datum
Safety|-8|It is not safe as datum
Mobility|-7|It can not be easily moved
Ruggedness|0|Same as datum









## Selected design
The selected design is "Design Idea 1".

![20190213_003659](https://user-images.githubusercontent.com/46929704/52910316-b3e65280-32bb-11e9-8957-6f4fddfcb5b3.jpg)


## Clustering of functions and sub-functions into subsystem
![a1](https://user-images.githubusercontent.com/46929704/52916490-1c5a2180-3306-11e9-809c-8e22c6440081.jpg)





##  Identified list of sub systems

SI. NO|Sub system name
-|-
1|User Interface sub system
2|Distract sub system
3|Erase sub system

## Functional Tree v/s Component hierarchy



## System Interaction details table


### Sub system 1
Sub system 1|Sub system 2|Sub system 3
-|-|-
Energy Interaction|1|1
Data interaction|1|1
Spatial Interaction|0|0

### Sub system 2
Sub system 2|Sub system 1|Sub system 3
-|-|-
Energy Interaction|1|0
Data Interaction|1|0
Spatial Interaction|0|1

### Sub system 3
 Sub system 3|Sub system 1|Sub system 2
-|-|-
Energy Interaction|1|0
Data Interaction|1|0
Spatial Interaction|0|1


