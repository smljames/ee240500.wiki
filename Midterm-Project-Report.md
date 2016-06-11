# Midterm Project Report
## Auto-Parking System
* **Codes**  
  `smljames/ee240500/Midterm_Project`  
  
  Some scripts are missing.  
* **Method**  
  * 3D accelerometers  
    利用課程提供的程式碼，除了 x、y、z 三個方向的資訊，多取得了觸控板的資訊並回傳 server 作為指令依據。  
  * Javascript  
    呈現車子根據三軸加速器之指令移動的狀況。並設有兩種模式：
    1. 手動控制模式  
       紀錄手動控制的過程，包括前進後退及左右轉彎。當觸摸一次觸控板，回傳值給 server，此時前後左右的指令將不會執行，模擬車子煞車的情形；再次觸摸觸控板即回復。  
    2. 自動控制模式 (replay)  
       重播手動控制之紀錄，可用觸控板執行暫停及開始。
* **Demo**  
  [Demo](https://www.youtube.com/watch?v=mlgTgOswxfo)