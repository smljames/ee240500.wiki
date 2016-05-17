# **Lab10 Preview Report**

## Topics
* **Short range and low power wireless protocols (e.g., zigbee)**
* **AT commands**

## **Short range and low power wireless protocols (e.g., zigbee)**
* **Introduction**  
  無線網路應用廣泛，而在需要低耗電、較少量資料傳輸的家電控制、物件辨識，大多會採用短距離無線技術，例如紅外線、藍牙、ZigBee、ANT 等等。隨著物聯網的興起，各技術都各有所長，也正互相較勁中。  
  
  以無線感測器網路 (Wireless Sensor Networks；WSN) 為例，其所構成的內部網路，很多還是採用一些工業標準的無線傳輸協定，例如ZigBee、6LowPAN、WirelessHART、WIA-PA、ISA100 等等。  
  
  於2005年開始嶄露頭角的ZigBee協定，同樣也基於PAN應用，以IEEE 802.15.4標準規範之無線網狀網路節點為架構，具備低成本、低功耗特性，傳輸速度在250Kbps，距離10~20公尺，廣泛應用在遠端監控/遙控(如家用燈控)，自動化(家庭、建築、工廠等)以及無線感測網路(WSN)產品中。其網路拓撲可支援Star(星狀)、Cluster Tree(簇樹狀)、Mesh(網狀)型態，被業界視為智慧建築(Smart Building)、物聯網(IoT)最廣泛的協定之一。

* **Related parts of our lab**  
  要先安裝 X-CTU，再連接好 XBee 並且修改設定。  

  設定好之後，會在 Linux 上及 Nitrogen6X 板子上做測試。此實驗會和接下來的 final project 有很大的關聯性，需要用這次 lab 教的來讓 Boe-Bot Robot 能和 Nitrogen6X 溝通並做出回應。

* **Questions about the topic or our lab**  
  沒有。  

## **AT commands**
* **Introduction**  
  操控藍芽模組的指令統稱AT命令（AT-command）。AT命令並非透過藍芽無線傳輸，而是模組的TxD和RxD接腳。因此，我們還需要一個USB轉TTL的介面才能連接電腦來設定它。

  「命令回應」模式的資料傳輸速率也有規定，有些是38400bps，有些是9600bps或其他鮑率。

  AT命令的名稱和語法沒有統一的規範，即使模組採用相同的晶片，內部韌體版本不同，AT命令可能就不一樣。

  AT 兩個字代表英文字 ATtention，當我們在通訊軟體的終端機模擬模式 (terminal mode) 由鍵盤打入大寫小寫的 AT 兩個字再加命令碼，Modem 接收到後便立即執行指定的動作。換言之，AT 即為命令前置碼。命俴碼構成的命令字串不含 AT 前置碼一次至多可長達 40 個字元，超過的話使命令看起來較清楚易瞭。例如：  
　　　　AT D 9,555-1212  
　　　　ATD9,5551212  
  兩種命令都執行同樣動，但第一種顯然較具可讀性。  
  某些命令碼有附加參數，若不指定則視同參數值為 0 。例如不加參數  
  某些命令碼有附加參數,若不指定則視同參數值為 0 。例如不加參數  
  完畢後按 Enter 鍵 Modem 便立即執行命令。執行的結果會回應在螢幕上，如 OK，NO CARRIER，ERROR 等訊息。如果希望 MODEM 回傳狀態碼亦可透過 AT 命令加以設定。  

* **Related parts of our lab**  
  在此 lab 中，會用 AT command 來對 XBee 下指令。

* **Questions about the topic or our lab**  
  沒有。  


