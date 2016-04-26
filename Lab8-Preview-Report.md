# **Lab8 Preview Report**

## Topics
* **Linux device driver**
* **GPIO and I2C**

## **Linux device driver**
* **Introduction**  
  Device driver，裝置驅動程式，簡稱驅動程式（driver）。  
  是一個允許高階（High level）電腦軟體（computer software）與硬體（hardware）互動的程式，這種程式建立了一個硬體與硬體，或硬體與軟體溝通的介面，經由主機板上的匯流排（bus）或其它溝通子系統（subsystem）與硬體形成連接的機制，這樣的機制使得硬體裝置（device）上的資料交換成為可能。  
  
  因為常見的硬體和作業系統的差異性，驅動程式存在著不同的方式。用於：  
  印表機、顯卡、網卡、音效卡、不同種類的匯流排、不同種類的低頻寬的I/O匯流排（如定點裝置：滑鼠、鍵盤、USB等等。）、硬碟驅動器匯流排（ATA，SCSI）、實作對不同的檔案系統的支援、實作對掃描器、數位相機的支援。  

  Linux 驅動程式的整體架構如下：  
  1. application 透過 system call 介面與 kernel 溝通。
  2. 透過 kernel 的 VFS 層與 Linux 驅動程式物件溝通。
  3. Linux 驅動程式可分為 3 大類型：  
     character device driver(字元裝置)、  
     block device driver(塊裝置)、  
     network device driver(網路裝置)。   

* **Related parts of our lab**  
  此 Lab 將會用到的驅動程式類型：**字元裝置驅動程式(character device driver)**--簡稱 **char device driver**。  
  scull--(Simple Character Utility for Loading Localities)，作用是讓使用者可把一塊記憶區當成字元裝置來使用，換句話說，scull 所驅動的目標裝置是一塊記憶區。  
  
  在 lab 中，利用了 scull_read() 和 scull_write()，在 Ubuntu 上測試 driver 並顯示出來給使用者看。  
  接著再測試上述兩者在 Nitrogen6X 上測試 driver。
  
* **Questions about the topic or our lab**  
  沒有。

## **GPIO and I2C**
* **Introduction**  
  **GPIO**  
  General Purpose Input/Output。  
  它是一個有彈性的軟體可控制的數位信號。在許多 chip 例如 CPU 或是 PMU (Power Management Unit)等等的裝置上都提供了 GPIO 的設計。每一個 GPIO 用一個 bit(0/1) 來表示他的狀態。  
  GPIO可以做什麼？  
  * Output Value  
        輸出的值是可寫的 (high=1, low=0)。例如我們可以利用 GPIO 來控制 LED 的亮/暗。
  * Input Value  
        輸入的值是可讀的 (1/0)。當然我們也可以藉由讀取 GPIO 來知道現在例如 LED 的亮/暗
  * Used as IRQ signal  
        可以把 GPIO 拿來當 IRQ 的信號，例如利用 GPIO 來判斷 SDcard 的"插入/拔出"的動作或是按鍵的"按/放"
  * Alternative Use  
        或甚至，我們可以利用 GPIO 來實做成 SPI 等等應用  

  **I2C**  
  Inter－Integrated Circuit，是一種傳輸協定 (protocol)，在這個協定下的設備都可以透過相通的語法來控制。  
  字面上的意思是積體電路之間，它其實是 I²C Bus 簡稱，所以中文應該叫積體電路匯流排。它是一種串列通訊匯流排，使用內送流量備援容錯機制從架構，由飛利浦公司在1980年代為了讓主機板、嵌入式系統或手機用以連接低速週邊裝置而發展。  

* **Related parts of our lab**  
  此次 lab 將會學到如何使用 GPIO 不同的 pin 對應不同的功能並在 Nitrogen6X 上測試。
* **Questions about the topic or our lab**  
  沒有。