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