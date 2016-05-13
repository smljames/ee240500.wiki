# Showy Dancing Robot

### **Objective**
由 Boe-Bot Robot 放出音樂，再利用光敏電阻感測 spot light 光源，Boe-Bot Robot 將會到 spot light 下跟著音樂跳舞。Webcam 辨認手勢，讓 Boe-Bot Robot 可以切換歌曲及跳舞風格。

### **List of software or hardware components**
* **Software**  
  * OpenCV (Python)  
  * C/C++  

* **Hardware**  
  * Nitrogen6X  
  * Boe-Bot Robot    
  * Webcam  
  * XBEE  
  * Ultrasound distance sensor  

### **Schematic or flow diagram of your system**  
Music: Webcam (gesture) -> Server (analysis using OpenCV) -> XBEE -> Robot can play the music  
Dancing: Brightness (spotlight) -> Robot go ahead to it -> Ultrasound (check the space) -> Robot can dance with the music  