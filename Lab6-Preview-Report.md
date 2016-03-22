# **Lab6 Preview Report**

## Topics
* **Root file system build tools (do not limited to Linux or Yocto)**  

## **Root file system build tools (do not limited to Linux or Yocto)**  
* **Introduction**  
  **Busybox**  
  BusyBox 是一個遵循 GPL 協議、以自由軟體形式發行的應用程式。Busybox 在單一的執行檔中提供了精簡的 Unix 工具集，可執行於多款 POSIX 環境的作業系統，例如 Linux（包括Android）、Hurd、FreeBSD 等等。**由於 BusyBox 執行檔尺寸小、並通常使用 Linux 內核，這使得它非常適合使用於嵌入式系統**。此外，由於 BusyBox 功能強大，因此有些人將 BusyBox 稱為「嵌入式 Linux 的瑞士軍刀」。  
 
  典型的電腦程式對每個應用程式都有個別的二進制（執行檔）檔案。BusyBox 是一單一二進制程式，這是許多應用程式的集合，在適當參數的特定方法下，每個都可透過以不同的名稱（每個不同的名字藉由符號連結或硬連結支援）呼叫單一 BusyBox 二進制程式來存取。BusyBox 受惠於單一可執行檔策略，如此一來省去了每個執行檔必需有的檔頭 (特別是 ELF的可執行檔)， 這也讓 Busybox 不需要函式庫便可達成程式碼共用。共享通用的程式碼，並以程式大小最佳化為目標，使以 BusyBox 建構的系統所需要的空間遠小於使用對應的完整工具所需要的空間。  

  **Yocto Project**  
  Yocto Project ( Yocto 專案) 是一個用來協助建立 Linux 嵌入系統的專案，Yocto 專案包含建立客製 Linux 發行版本的各種工具，可以讓對 Linux 嵌入系統不熟的人也可透過這個工具來建立自已的 Linux 發行版本。Yocto 提供跨平台工具、元數據以及流程以利於快速和可複製的開發 Linux 嵌入式系統。

  官方網站說明：  
  The Yocto Project is an open source collaboration project that provides templates, tools and methods to help you create custom Linux-based systems for embedded products regardless of the hardware architecture.  

* **Related parts of our lab**  
  首先必須安裝一些必要的 package 讓 bitbake 可以用。  

  接著用 bitbake 去 build 已經準備好的 image，這將會耗一點時間。當我們 build 好 image 之後，會有 rootfs、kernel 和 dtb 的相關檔案，這些檔案就是下一步我們要用來開機的檔案。  

  利用 tftp 將 kernel 和 dtb 檔接收到板子上，並將剛剛建好的 rootfs 檔，mount 到 $PRJROOT/rootfs-yocto/，再用soft link 將 $PRJROOT/rootfs-yocto/ 連結到 /mnt/rfs 下，接著重新開機之後就可以使用新的 rootfs 了。  

  Yocto 好用的地方就在於，**這個專案可以幫助使用者自行增加需要的 package 或是創造一個 custom layer**。在此次 lab 我們會自行加上 ssh server，和創造一個範例用的 custom layer。  

* **Questions about the topic or our lab**  
  這次實驗跟期中期末的 Project 是否有很大相關？
  
