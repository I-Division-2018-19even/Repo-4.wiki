# Concept selection and Product architecture

## Assigned weights for prioritized objectives
Objective|Weightage
-|-
Stress Relief|10
Entertainment|9
Safety|8
Ruggedness|5
##  PUGH Chart
Objectives|Weightage|Design Idea 1|Design Idea 2|Design Idea 3|Design Idea 4|Design Idea 5
-|-|-|-|-|-|-
Stress Relief|10|Datum|0|-|0|0
Entertainment|9|Datum|-|0|0|0
Safety|8|Datum|-|0|0|-
Ruggedness|5|Datum|0|0|-|0
+Score|-|0|0|0|0|0
-Score|-|0|17|10|5|8
Total|-|0|-17|-10|-5|-8
## Justification of PUGH Chart
### Design Idea NO. ONE
Objective|Score Given|Justification
-|-|-
Stress Relief|0|Datum 
Entertainment|0|Datum
Safety|0|Datum
Ruggedness|0|Datum
### Design Idea NO. TWO
Objective|Score Given|Justification
-|-|-
Stress Relief|0|Because it relieves same amount of stress as datum(both play music)
Entertainment|-|It is less entertaining when compared to datum as datum has LED lights while this design has clapping mechanism which might be annoying. 
Safety|-|It is less safe because of the klann linkage.
Ruggedness|0|Same as datum
### Design Idea NO. THREE
Objective|Score Given|Justification
-|-|-
Stress Relief|-|Because it scares user due to snake it is not as stress relieving.
Entertainment|0|It is as entertaining as datum(both have LED lights)
Safety|0|It is safe as datum.
Ruggedness|0|Same as datum
### Design Idea NO. FOUR
Objective|Score Given|Justification
-|-|-
Stress Relief|0|It relieves same amount of stress as datum(both play music)
Entertainment|0|It is as entertaining as datum(both have LED lights)
Safety|0|It is as safe as datum
Ruggedness|0|Same as datum
### Design Idea NO. FIVE
Objective|Score Given|Justification
-|-|-
Stress Relief|0|Because it relieves same amount of stress as datum(both play music)
Entertainment|0|It is as entertaining as datum(both have 
Safety|-|It is not safe as datum(the pop out might harm user)
Ruggedness|0|Same as datum









## Selected design
The selected design is "Design Idea 1".

![ayush utsav design](https://user-images.githubusercontent.com/46929704/52931234-b30ff800-3371-11e9-925d-0e0faacaa16c.png)


## Clustering of functions and sub-functions into subsystem
![872](https://user-images.githubusercontent.com/46947505/52932251-25cea280-3375-11e9-9670-a9539dda0ae5.png)



##  Identified list of sub systems

SI. NO|Sub system name
-|-
1|User Interface sub system
2|Distract sub system
3|Erase sub system

## Functional Tree v/s Component hierarchy


![COMPONENT HIHERCHY](https://user-images.githubusercontent.com/46929704/56466808-4f1eb400-6434-11e9-9ff8-89bcb4ce314c.png)


## System Interaction details table


### Sub system 1
Sub system 1|Sub system 2|Sub system 3
-|-|-
Energy Interaction|1|1
Material Interaction|0|0
Data interaction|1|1
Spatial Interaction|1|1

### Sub system 2
Sub system 2|Sub system 1|Sub system 3
-|-|-
Energy Interaction|1|0
Material Interaction|0|0
Data Interaction|1|0
Spatial Interaction|1|0

### Sub system 3
 Sub system 3|Sub system 1|Sub system 2
-|-|-
Energy Interaction|1|0
Material Interaction|0|0
Data Interaction|1|0
Spatial Interaction|1|0

## Explanation of interactions
### 1. Between sub system 1 and sub system 2

* Electrical energy is sent to sub system 2 from sub system 1
* Information is sent from sensor in sub system 1 to sub system 2
* Components of sub system 1 and sub system 2 will be in contact with each other.

### 2. Between sub system 1 and sub system 3

* Electrical energy is sent to sub system 3 from sub system 1
* Information is sent from sensor in sub system 1 to sub system 3
* Components of sub system 1 and sub system 3 will be in contact with each other.





