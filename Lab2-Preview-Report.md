# **Lab2 Preview Report**
## Topics
* **Booting process of an embedded system board**
* **OS kernel and file system**

## **Booting process of an embeded system board**

* **Introduction** 
 
  這次實驗的目標是利用 kermit，U-boot 對 Nitrogen6X 啟動嵌入式系統。有兩種方法。  
  以下為此 lab 將會用到的 工具/軟體 簡介：

  **kermit**  
  檔案運輸協議，用於在PC之間交換檔案的一種簡單的檔案運輸協議。

  **c-kermit**  
  此實驗將安裝。可用於網路通訊、串口通信的工具。支援 kermit 文件傳輸協議，內建 FTP、HTTP 客戶端功能及 ssh 接口。

  **bootloader**  
  啟動程式。BIOS 開機完成後，bootloader 就接手初始化硬體裝置、建立記憶體空間的對映，以便為作業系統內核準備好正確的軟硬體環境。

  **U-boot**  
  嵌入式系統一般沒有 BIOS，而 U-boot是功能強大的 bootloader 開發軟件，它能夠處理嵌入式系統的這些初始化。bootloader 通過某些通信手段將內核映像或跟文件系統映像等，從 PC 機中下載到目標版的 FLASH 中。用戶可以利用 bootloader 提供的一些命令接口來完成自己想要的操作。  
  此實驗我們會安裝 U-boot 在板子的 Flash memory 上。

  **TFTP server**  
  TFTP，Trivial File Transfer Protocol。有時候臨時需要暫時性的分享檔案，就可以使用 TFTP Server，這款軟體可以幫助使用者輕鬆完成分享檔案的動作，並且具有較高的安全性。

  **rootfs**  
  Root Fils System。Linux 中的根文件系統，包括根文件目錄 ’/’、系統相關的配置文件目錄 /etc、存放系統啟動相關配置的 /etc/init、存放系統相關的工具 /sbin、存在用戶的工具 /usr/bin 等等，諸如此類的文件夾和文件。

  以下為兩種方法啟動嵌入式系統：

  **第一種方法 (Flash Devices)**
  
  1. 先從 host 用 tftp 下載  kernel 和 Ramdisk rootfs files，再來啟動板子後用 tftpboot 下載 kernel 和 Ramdisk rootfs files 到板子的 DRAM，就可以用這些來啟動板子了。但因為存放在 DRAM 的緣故，每次重開機都會回到初始狀態。

  2. 下載 uImage、uImage.dtb 和 uramdisk.img，檢查這三個檔案的 permission 和 大小。

  3. 連接到板子確認亮綠燈後，從 host 利用 kermit 啟動板子，載入 kernel/ramfs 並啟動，有登入畫面即成功。

  **第二種方法 (Block Devices)**  

  1. 安裝 kermit，再編輯 ~/.kermrc 並輸入 lab 裡提供的設定指令。  
   執行並確認 kermit 正常運行。

  2. 安裝 U-boot:  
   安裝前先下載 imx_usb_loader ，這個資料庫支援我們從 host 中傳送指令到目標版 (Nitrogen6X) 上。  
   再來使用gparted (硬碟分割軟體) 將 micro SD card 空出一個空間儲存 U-boot (u-boot.nitrogen6q)。  
   開啟 kermit 在新的 terminal 上，啟動 imx_usb 執行一個暫時的 U-boot，  
   記得取消 autoboot，我們要從 kermit terminal 安裝新的 U-boot。 

  3. 安裝並設定 TFTP server，再利用 kermit 連接到板子上後設定 U-boot 環境。

  4. micro SD card 插回 host 中，清除所有 micro SD card 的分區之後，  
重新建立 16MB fat16 partition 儲存 kernel、ext3 partition儲存 rootfs，再複製所需要的 kernel 跟 rootfs 到 micro SD card 裡。  
將 micro SD card 插入板子，如果有看到要求 login 就成功了。

  5. 輸入 root 登入後，查看板子的 IP 位址，確認網路連線。
*  **Related parts of our lab**

  這次 lab 將學如何安裝系統到板子然後啟動，並與 host 連線，這也是以後 lab 最基礎的一環。

* **Questions about the topic or our lab**

  既然第一種方法，即存在 flash device 裡，每次重新開機都會清除寫入的設定等等，那為什麼要用這種方法來啟動板子呢？

## **OS kernel and file system**  

* **Introduction**

  **OS kernel**  
  首先理解一下 **CPU** 和 **KERNEL** 的差異，兩者皆為"核心"，但主管範圍卻不相同。  
  CPU 為電腦硬體內部的核心，而 [kernel](https://zh.wikipedia.org/wiki/%E5%86%85%E6%A0%B8) 則為作業系統的核心。  
  在作業系統進行任何動作都會與 kernel 有關，整個系統中重要行為的進行是以它為主；  
  作業系統是使用者與電腦間的橋樑，他也可說是一種方便使用者對電腦進行操控的介面。

  **File System**  
  電腦的檔案系統是一種儲存和組織電腦資料的方法，它使得對其存取和尋找變得容易，檔案系統使用**檔案**和**樹形目錄**的抽象邏輯概念代替了硬碟和光碟等物理裝置使用資料塊的概念，使用者使用檔案系統來儲存資料不必關心資料實際儲存在硬碟（或者光碟）的位址為多少的資料塊上，只需要記住這個檔案的所屬目錄和檔案名。  
  
  Operating System 藉由 File System，將資料以檔案的形式儲存於各種媒介中。

* **Related parts of our lab**

  這次 lab 將學會 kernel 和 file system 如何運作，例如板子如何開機、如何將檔案輸入到板子。  
  第一種方法我們將 kernel 和 file system 存放在 micro SD card 裡並啟動。  
  第二種方法則是將 kernel 和 file system 存放在板子的 DRAM 啟動。

* **Questions about the topic or our lab**

  目前沒有。