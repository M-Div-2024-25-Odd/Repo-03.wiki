## 2.1 Establishing Functions

The following functions are crucial for the wire bending process:
| SI.No | Functions                     |
|-------|-------------------------------|
| 1     | Sense The Wire                |
| 2     | Hold The Wire                 |
| 3     | Move the Wire to Bending Section |
| 4     | Bend the Wire                 |
| 5     | Release the Wire              |
| 6     | Indicate Process Completion    |


## 2.2 Function Tree
![Screenshot 2024-10-26 001821](https://github.com/user-attachments/assets/6f700eb0-5079-429e-99b7-9ffbc10ac383)

## 2.3 Functional Clustering




![Screenshot 2024-10-26 001837](https://github.com/user-attachments/assets/95175a86-1c67-4654-a50f-682d4626c456)



## 2.4 Subsystems Identified
1)Wire Handling Unit

2)Interface Unit

3)Wire Bending And Straightening
| SL. No. | Subsystem                           |
|---------|-------------------------------------|
| 1       | Wire Handling Unit                  |
| 2       | Interface Unit                      |
| 3       | Wire Bending and Straightening Unit |


## 2.5 Establishing Means- Morphological Chart
![Screenshot 2024-10-25 231331](https://github.com/user-attachments/assets/5bbde919-1427-407a-93a4-18d783079264)

## 2.6 Concept Generation

![Screenshot 2024-10-26 235039](https://github.com/user-attachments/assets/0d8e3784-75d6-472d-bcf8-0c364fa249ab)


## 2.6.1 Concept 1

![d2be3f3b-1a1b-4671-bdae-d6f33d159ce0](https://github.com/user-attachments/assets/71550d69-3f3f-408d-860f-ff4b410e9dc8)


## 2.6.2 Concept 2
![982faeea-2af1-4d8d-9f27-630d322a88ed](https://github.com/user-attachments/assets/203f32be-7ea6-4a7a-aac4-35961ca3a614)
  

## 2.6.3 Concept 3
![894d3f9e-d35f-42b6-89a2-eec01dadc4ff](https://github.com/user-attachments/assets/11ceeb74-76c2-40b1-82d6-fd16af78b7e9)


## 2.6.4 Concept 4
![2d433a8a-a6b2-4825-96dd-85ea314e35f1](https://github.com/user-attachments/assets/5d692168-a623-44a0-a6bc-84c390306907)






# 2.7 Assign Weights And Pugh Chart
| Design Objectives            | Weights | Design 1 | Design 2 | Design 3 | Design 4 |
|------------------------------|---------|----------|----------|----------|----------|
| Safety                       | 6       | Datum    | 0        | (-)      | 0        |
| Ease of Use                 | 8       | Datum    | (++)     | (-)      | (+)      |
| Portability                  | 9       | Datum    | (+)      | (--)     | (+)      |
| Use of Standard Parts        | 5       | Datum    | (++)     | (--)     | 0        |
| Cost                         | 8       | Datum    | (+)      | (-)      | (+)      |
| **Score (+)**               |         |        | 6        | 0       |      3    |
| **Score (-)**               |         |         | 0       | -7       |    0      |
| **Total**                   |         |     | **6**   | **-7**    |3|



##Justification-

| Design No. | Objective                | Score Allocated | Justification for the Score                            |
|------------|--------------------------|------------------|-------------------------------------------------------|
| 1          | Safety                   | 8                | Moving machinery can cause injury                                         |
|            | Ease of Use             | 5                | Due to remote interface                               |
|            | Portability              | 5                | Large Circle Machine                                   |
|            | Use of Standard Parts    | 4                | Shaping circle machine and ball bearings are not feasible. |
|            | Cost                     | 3                | All metal body increases cost                         |
| 2          | Safety                   | 7                | Alarm and touch sensors present                        |
|            | Ease of Use             | 8                | Due to remote interface                               |
|            | Portability              | 7                | Handy Machine                                         |
|            | Use of Standard Parts    | 8                | Gear Mechanism is more feasible.                      |
|            | Cost                     | 7                | Wooden Body reduces cost                              |
| 3          | Safety                   | 2                | No safety due to large machine and hydraulics         |
|            | Ease of Use             | 5                | Controlled by control panel                           |
|            | Portability              | 1                | Very Large Machine                                    |
|            | Use of Standard Parts    | 4                | Hydraulics are not standard parts                     |
|            | Cost                     | 1                | Complex mechanisms increase cost                       |
| 4          | Safety                   | 9                | Automatically stops when touched.                     |
|            | Ease of Use             | 8                | Small machine and easy to use                         |
|            | Portability              | 9                | Easily Portable due to small size                     |
|            | Use of Standard Parts    | 4                | Complex parts are used to design small machines.      |
|            | Cost                     | 2                | CNC Mechanism and screen is expensive                 |



##Subsystems Interactions
| Subsystem 1 | Subsystem 2 | Subsystem 3 |
|-------------|-------------|-------------|
| Spatial     | Yes         | Yes         |
| Data        | Yes         | No          |
| Material    | No          | Yes         |





| Subsystem 2 | Subsystem 1 | Subsystem 3 |
|-------------|-------------|-------------|
| Spatial     | Yes         | No          |
| Data        | Yes         | Yes         |
| Material    | No          | No          |







| Subsystem 3 | Subsystem 1 | Subsystem 2 |
|-------------|-------------|-------------|
| Spatial     | Yes         | No          |
| Data        | No          | Yes         |
| Material    | Yes         | No          |














