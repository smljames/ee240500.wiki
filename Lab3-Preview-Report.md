# **Lab3 Preview Report**
## Topics
* **Cross-compiler tool chains**
* **CMake**

## **Cross-compiler tool chains**  
* **Introduction**  
  當我們完成原始碼檔案的編寫之後，要將檔案「編譯(compile)」成作業系統看得懂的 binary program 才可執行，而這編譯的動作則要由「編譯器(compiler)」來完成。  

  在**嵌入式系統**中，通常我們需要做 cross-development，也就是「source code」跟「可執行的 program」是位於不同的平台，而這時候則需要 **cross-compiler** 將 source code 編譯成執行平台的作業系統看得懂的 program。  
  示意圖：  
  `source code -> cross-compiler -> target CPU binary program`  

  以下為此 lab 將會用到的 工具/軟體 簡介：  
  
  **ARM GCC**  
  一個在 Ubuntu Linux 上可使用的 cross-compiler。

  **make 指令**  
  make 會在當前目錄下搜尋 Makefile(makefile) 這個文字檔，而 Makefile 裡記錄了原始碼要如何編譯的詳細資訊，make 便會依據 Makefile 呼叫原始碼、函式庫、編譯器來編譯。  

  **configure 指令**  
  configure 偵測程式，找出所需的函式庫、編譯器，主動建立 Makefile。  

  **kernel module**  
  現在硬體更新太快，當核心無法支援這個硬體時，並不會使用新的核心(kernel)，因為核心的編譯非常麻煩。這時候會傾向使用所謂的模組化設定，亦即將一些不常用的類似驅動程式的東西獨立出核心，編譯成模組(kernel module)，這樣就可以在不更新核心的狀況下載入模組，讓系統正常運行。  


* **Related parts of our lab**  
  首先需要先安裝一個能編譯成 program 給 ARM 執行的 cross-compiler(ARM GCC)。  
  為了測試，我們將 helloworld.c 交給 ARM GCC 編譯成 helloworld_arm ，讓板子能夠執行。  
  `$ arm-linux-gnueabihf-gcc -o helloworld_arm helloworld.c`  
  板子執行後，若成功顯示結果即成功。  

* **Questions about the topic or our lab**  
  「Modify Root Filesystem」 這部分不是很了解。

## **CMake**  
* **Introduction**  
  「CMake」這個名字是 **cross platform make** 的縮寫。雖然名字中含有 make，但是 CMake 和 Unix 上常見的「make」系統是分開的，而且更為高階。   
  CMake 並不直接建構出最終的軟體，而是**依照平台、編譯器產生標準的建構檔**，例如 Makefile 或 Visual Studio .Net 的專案檔 (sln 專案檔)，然後再依一般的建置方式使用。  
  CMake 的重要特色，就是因為它的簡單與彈性，而且是支援跨平台的建構系統。  

  以下為此 lab 將會用到的 工具/軟體 簡介：  

  **make -j 指令**  
  -j，指定**並行工作**的 jobs 數量。利用 **make -j** 提高編譯 kernel 速度。  

* **Related parts of our lab**  
  在此次 lab 中我們將用 cmake 設定 OpenCV 的 auto cross-compile。  
  當我們載好 OpenCV source 之後，到 `$PRJROOT/opencv/opencv-2.4.11/build` 目錄下，  
  用 cmake 指令產生 Makefile，接著再用 make 指令編譯。  
  完成後就可以進行 test 的步驟了。  

* **Questions about the topic or our lab**  
  目前沒有。