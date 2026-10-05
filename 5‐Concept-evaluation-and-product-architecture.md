## PUGH CHART
## Assign Weights to the Objectives

| Objectives | Weights |
| :--- | :---: |
| Safety | 7 |
| Ease of use | 8 |
| Accuracy | 5 |
| Use of standard | 3 |
| Cost | 8 |

---

## Pugh Chart for Alternative Designs

| Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Use of standard | 3 | 0 | Datum | + | - |
| Accuracy | 5 | + | Datum | ++ | 0 |
| Safety | 7 | + | Datum | 0 | ++ |
| Cost | 8 | 0 | Datum | - | + |
| Ease of use | 8 | - | Datum | ++ | - |
| **Score (+)** | | 12 | 0 | 29 | 22 |
| **Score (-)** | | 8 | 0 | 8 | 11 |
| **Total** | | **+16** | **0** | **+21** | **+11** |

---

## 5.1 JUSTIFICATIONS FOR SCORE GIVEN 
| Design No. | Objective | Score Allocated | Justification for the Score |
| :---: | :--- | :---: | :--- |
| **1** | Safety | +7 | The hopper and servo flap reduce direct contact with components hence |
| | Ease of use | -8 | The conveyor and camera needs more programming making it complex |
| | Accuracy | +5 | IR sensor and ESP32Cam gives reasonable accuracy |
| | Use of standard | 0 | Uses commonly available components, comparable to datum |
| | Cost | 0 | Same cost as that of datum |
| **2** | Safety | Datum | Considered as a reference |
| | Ease of use | Datum | Considered as a reference |
| | Accuracy | Datum | Considered as a reference |
| | Use of standard | Datum | Considered as a reference |
| | Cost | Datum | Considered as a reference |
| **3** | Safety | 0 | Sensors and machines have almost similar mechanism as of reference |
| | Ease of use | ++8 | Automatic detection makes the machine simple to operate |
| | Accuracy | ++5 | FSR + Web cam provide better identification and measurement |
| | Use of standard | +3 | Uses simple and widely available standard mechanisms |
| | Cost | -8 | The step belt, webcam, slider increases overall cost |
| **4** | Safety | ++7 | Here the sensors are of no contact hence the safest option |
| | Ease of use | -8 | The star wheel mechanism needs more setup compared to reference |
| | Accuracy | 0 | Proximity sensors provide accuracy similar to that of reference |
| | Use of standard | -3 | The star wheel and linear tray are less commonly used standard |
| | Cost | +8 | The simple tray and basic camera keep the overall cost relatively low |

---


## 5.2 SELECTED DESIGN
<img width="500" height="500" alt="design 3" src="https://github.com/user-attachments/assets/398ddc57-9092-4e89-b239-6939f0a0a767" />


## 5.3 PRODUCT ARCHITECTURE


## Subsystem List

| SL. No. | Subsystem |
| :---: | :--- |
| 1 | Handling unit |
| 2 | Sensing and computing unit |
| 3 | Sorting unit |
| 4 | Storage unit |

---

## 5.5 INTERACTION BETWEEN SUBSYSTEMS

### Subsystem 1: Handling Unit
| Interaction Type | Subsystem 2 (Sensing & Computing) | Subsystem 3 (Sorting) | Interaction Details |
| :--- | :---: | :---: | :--- |
| **Spatial** | yes | - | Components moves to sensing unit |
| **Data** | - | - | |
| **Material** | yes | - | Metals/semiconductor interacts with sensors |

### Subsystem 2: Sensing and Computing Unit
| Interaction Type | Subsystem 1 (Handling) | Subsystem 3 (Sorting) | Interaction Details |
| :--- | :---: | :---: | :--- |
| **Spatial** | - | - | |
| **Data** | yes | yes | Sensing unit sends signal to control handling |
| **Material** | - | yes | Sensing unit sends component category to sorting |

### Subsystem 3: Sorting Unit
| Interaction Type | Subsystem 1 (Handling) | Subsystem 2 (Sensing & Computing) | Interaction Details |
| :--- | :---: | :---: | :--- |
| **Spatial** | - | - | No direct contact between sorting and handling units |
| **Data** | - | - | No direct reverse interaction is required |
| **Material** | - | - | |

### Subsystem 4: Storage Unit
| Interaction Type | Subsystem 1 (Handling) | Subsystem 2 (Sensing & Computing) | Subsystem 3 (Sorting) | Interaction Details |
| :--- | :---: | :---: | :---: | :--- |
| **Spatial** | - | - | yes | Positioned directly beneath or adjacent to sorting flaps/chutes |
| **Data** | - | - | - | No direct reverse data signal required |
| **Material** | - | - | yes | Receives and holds segregated components from the sorting unit |


## 5.4 FUNCTION CLUSTERING
<img width="500" height="500" alt="Screenshot 2026-10-05 002733" src="https://github.com/user-attachments/assets/a7f825e1-9647-4189-bcd0-bdad3e3bf62e" />


## Subsystem List

| SL. No. | Subsystem |
| :---: | :--- |
| 1 | Handling unit |
| 2 | Sensing and computing unit |
| 3 | Sorting unit |
| 4 | Storage unit |

---

## 5.5 INTERACTION BETWEEN SUBSYSTEMS

### Subsystem 1: Handling Unit
| Interaction Type | Subsystem 2 (Sensing & Computing) | Subsystem 3 (Sorting) | Interaction Details |
| :--- | :---: | :---: | :--- |
| **Spatial** | yes | - | Components moves to sensing unit |
| **Data** | - | - | |
| **Material** | yes | - | Metals/semiconductor interacts with sensors |

### Subsystem 2: Sensing and Computing Unit
| Interaction Type | Subsystem 1 (Handling) | Subsystem 3 (Sorting) | Interaction Details |
| :--- | :---: | :---: | :--- |
| **Spatial** | - | - | |
| **Data** | yes | yes | Sensing unit sends signal to control handling |
| **Material** | - | yes | Sensing unit sends component category to sorting |

### Subsystem 3: Sorting Unit
| Interaction Type | Subsystem 1 (Handling) | Subsystem 2 (Sensing & Computing) | Interaction Details |
| :--- | :---: | :---: | :--- |
| **Spatial** | - | - | No direct contact between sorting and handling units |
| **Data** | - | - | No direct reverse interaction is required |
| **Material** | - | - | |

### Subsystem 4: Storage Unit
| Interaction Type | Subsystem 1 (Handling) | Subsystem 2 (Sensing & Computing) | Subsystem 3 (Sorting) | Interaction Details |
| :--- | :---: | :---: | :---: | :--- |
| **Spatial** | - | - | yes | Positioned directly beneath or adjacent to sorting flaps/chutes |
| **Data** | - | - | - | No direct reverse data signal required |
| **Material** | - | - | yes | Receives and holds segregated components from the sorting unit |

