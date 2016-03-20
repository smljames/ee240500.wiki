# Auto Parking System

### Objective
讓Boe-Bot Robot可以自動停進停車格內 
 
### Software
* HTML網頁  
* OpenCV

### Hardware
* Nitrogen6x
* 2D accelerometers  
* webcam 
* IR sensor 
* Ultrasound distance  

### Schematic of the system
Midterm：  
3軸加速器手動控制車子行進，模擬車子停進事先畫好的停車格內，展示在網頁上。  
Final：  
架設webcam顯示當前影像，利用OpenCV辨識車子、停車格、障礙物，根據車子與停車格位置關係，規劃停車路線並倒車停入。倒車時發出蜂鳴聲，並利用Ultrasound distance sensor判斷車子與障礙物距離，若在倒車路線中車子與障礙物在一定距離內，蜂鳴聲頻率加快，與障礙物太近則停止倒車動作。
