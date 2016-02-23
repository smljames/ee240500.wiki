# Lab2 Preview Report
### Topics
* **Booting process of an embedded system board**
* **OS kernel and file system**

### Introduction
這次實驗的目標是利用 kermit, U-boot 對 Nitrogen6X 啟動嵌入式系統

kermit: 檔案運輸協議，用於在PC之間交換檔案的一種簡單的檔案運輸協議。

c-kermit: 此實驗將安裝。可用於網路通訊、串口通信的工具。支援 kermit 文件傳輸協議，內建 FTP、HTTP 客戶端功能及 ssh 接口。

U-boot: 嵌入式系統一般沒有通用的 bootloader，而 U-boot是功能強大的 bootloader 開發軟件。bootloader 通過某些通信手段將內核映像或跟文件系統映像等，從 PC 機中下載到目標版的 FLASH 中。用戶可以利用 bootloader 提供的一些命令接口來完成自己想要的操作。


* **第一種方法**

安裝 kermit，再編輯 ~/.kermrc 並輸入 lab 裡提供的設定指令。
執行並確認 kermit 正常運行。

安裝 U-boot: 
安裝前先下載 imx_usb_loader ，這個資料庫支援我們從 PC 機中傳送指令到目標版 (Nitrogen6X) 上。
再來使用gparted (硬碟分割軟體) 將 micro SD card 空出一個空間儲存 U-boot (u-boot.nitrogen6q)。
開啟 kermit 在新的 terminal 上，啟動 imx_usb 執行一個暫時的 U-boot，記得取消 autoboot，我們要從 kermit terminal 安裝新的 U-boot。 


