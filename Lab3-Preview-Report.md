# **Lab3 Preview Report**
## Topic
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

* **Related parts of our lab**  
  首先需要先安裝一個能編譯成 program 給 ARM 執行的 cross-compiler(ARM GCC)。  
  為了測試，我們將一個 C code 交給 ARM GCC 編譯成板子能夠執行的程式並執行。