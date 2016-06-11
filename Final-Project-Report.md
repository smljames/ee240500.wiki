# Final Project Report
## Showy Dancing Robot
* **Codes**  
  `smljames/ee240500/Final_Project` 
 
  Only `simpleIDE.side` should be run on simpleIDE, and the others be run on Qt.

* **Method**
  * Boe-Bot Robot  
    利用兩個光敏電阻偵測左方右方之光源強度，哪邊強就往哪走，直到兩個光敏電阻偵測的光源都到達一定強度，根據手勢辨識開始跳舞。並用超音波偵測前方是否有障礙物，若有障礙物及停止前進動作。  
    ![](http://i.imgur.com/xRauDHH.png)  
  * Gesture Recognition (Run on Nitrogen6X)  
    Cloned from [AmeyCaps/hand-gesture-recognition-opencv](https://www.youtube.com/watch?v=fYKb6QJqHAw)  
    
    在 Qt 上執行 OpenCV 手勢辨識程式，根據 "1" 或 "2" 透過 XBee 回傳 Boe-Bot robot 跳不同的舞蹈。

* **Demo**  
  [Demo](https://www.youtube.com/watch?v=fYKb6QJqHAw)