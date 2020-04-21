# Project 1
## Game Introduction  
本遊戲透過操縱車子完成一連串賦予的任務，包含平行停車(Parallel Parking)以及倒車入庫(Reverse Parking)。  
![image](https://github.com/tragedymaker/ICG2020-Project-A/blob/master/img/messageImage_1587469984471.jpg)  

### How to control  
![image](https://github.com/tragedymaker/ICG2020-Project-A/blob/master/img/messageImage_1587470005765.jpg)  
上鍵：前進，放開會自動緩慢減速  
下鍵：後退，放開會自動緩慢減速  
左鍵：左轉，放開輪子會緩慢回正  
右鍵：右轉，放開輪子會緩慢回正  
Z鍵：減速鍵，可以直接迅速減速  

### Mission  
![image](https://github.com/tragedymaker/ICG2020-Project-A/blob/master/img/messageImage_1587470020718.jpg)  
1.挑選難易度(需要得到金幣的數量不同)   
2.完成平行停車  
3.得到足夠的金幣量與平行停車後解鎖障礙物  
4.完成倒車入庫  
NOTE：注意地上的大洞!  

## Code
### Control
由於我們認為上課所教的原始操作模式有點不易控制，因此我們對控制系統稍微做了改造。  
行進方向速度的極限值為12，轉動角度最大為35度。    
在前進或後退時，若放開控制鍵會自動緩慢減速，不會動者恆動，以模擬真實摩擦力的狀況。  
![image](https://github.com/tragedymaker/ICG2020-Project-A/blob/master/img/project1--Code_200421_0009.jpg)
![image](https://github.com/tragedymaker/ICG2020-Project-A/blob/master/img/project1--Code_200421_0008.jpg)
而轉動方面，若放開左右鍵輪子亦會自動回正。  
![image](https://github.com/tragedymaker/ICG2020-Project-A/blob/master/img/project1--Code_200421_0007.jpg)
另外增設了一個剎車鍵"Z"，若按下則可快速減速，相當於瞬間停止。  
![image](https://github.com/tragedymaker/ICG2020-Project-A/blob/master/img/project1--Code_200421_0006.jpg)  

### Detection
與物體接觸時的狀況主要分為兩種：觸發(Trigger)以及碰撞(Collision)
碰撞的部分，主要在邊界(Edge Collider)以及障礙物(Polygon Collider)，撞到之後車子會變紅並令其停止。  
![image](https://github.com/tragedymaker/ICG2020-Project-A/blob/master/img/project1--Code_200421_0005.jpg)  
觸發的部分，主要在偵測車子是否停好以及吃到金幣時的判斷。
![image](https://github.com/tragedymaker/ICG2020-Project-A/blob/master/img/project1--Code_200421_0004.jpg)  

我們在停車格正中間拉上一塊地板物件，使得整個停車格分為三個部分：進入的黃線A，其餘三個邊的白線B，以及地板C。  
白線B另建一個物件Obstacle，其功能與邊界相同，若車子撞到會停止，其中包含一個bool值以記錄車子是否與其接觸。  
![image](https://github.com/tragedymaker/ICG2020-Project-A/blob/master/img/Project1--_200421_0002.jpg)  
黃線A與地板C的部分，另外再建一個物件Enter，功能與Obstacle差不多，撞到不會停止。  
![image](https://github.com/tragedymaker/ICG2020-Project-A/blob/master/img/Project1--_200421_000!.jpg)  
判斷車子是否停好的依據為(!A && !B && C)，即車子並未接觸四個邊(A,B)，但卻在地板C上。  
待車子停妥後變成灰色，並出現已成功停妥的提示。
![image](https://github.com/tragedymaker/ICG2020-Project-A/blob/master/img/messageImage_1587473490255.jpg)