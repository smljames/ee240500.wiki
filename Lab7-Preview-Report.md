# **Lab7 Preview Report**

## Topics
* **Source code debugger**
* **System emulator(e.g.,QEMU)**

## **Source code debugger**
* **Introduction**  
  Debugger，指一種用於偵錯其它程式的電腦程式及工具。  
  能夠讓程式碼在指令組模擬器（ISS）中可以檢查運行狀況以及選擇性地運行，以便排錯、除錯。當開發的進度遇到瓶頸或找不出哪裡有問題時，這技術將是非常有用的。但是將程式運行在除錯器之下，這將比直接在運作的平台以及處理器上執行還要來得慢。  
  典型的除錯器通常能夠在程式執行時擁有以下這些功能，例如單步執行（single-stepping）、利用中斷點（breakpoint）使程式遇到各種種類的事件（event）時停止（breaking）（一般用於使程式停止在想要檢查的狀態）、以及追蹤某些變數的變化。有些除錯器也有能力在想要除錯的程式在執行狀態時，去改變它的狀態，而不僅僅只是用來觀察而己。

  **GNU Debugger**  
  GNU Debugger，gdb，是GNU軟體系統中的標準偵錯器。支援的程式語言有 C、C++。   
  `gcc -g myscript.c`：-g option 可以用 GNU 的debugger gdb。  
  `gdb a.out`：利用 gdb 來開啟檔案 debug。  

  **Python Debugger**  
  Python Debugger，pdb，支援的程式語言為python。
  `import pdb`：呼叫 python debugger pdb。  
  `pdb.set_trace()`：可以設一個 break point 在程式中以利 debug  

  debugging 如下圖：  
  ![](https://lh5.googleusercontent.com/-Mow4o5PhRuM/VLiW3IcVjVI/AAAAAAAATKw/wUZ11ydGE1E/w755-h308-no/3067_2.PNG)  

* **Related parts of our lab**  
  首先會安裝 gdb (GNU Project debugger)。  
  接著用 -g 指令讓程式寫出可 debug 的 file，並用`$ gdb helloworld-i386`開始進行 debug，一步一步的找出問題在哪裡。  

* **Questions about the topic or our lab**  
  沒有。  

## **System emulator(e.g.,QEMU)**  
* **Introduction**  
  Emulator，模擬器。透過硬體或軟體讓一台電腦去模擬其他的電腦系統，亦或是其他的多媒體平台。  

  **QEMU**  
  QEMU是一套模擬處理器的自由軟體，有高速度且跨平台的特性。可以模擬IA-32（x86）個人電腦，AMD64個人電腦，MIPS R4000，ARM v6, v7（Cortex-A8, A9, A15），昇陽的SPARC sun3與PowerPC（PReP及Power Macintosh）架構。  
  
  QEMU有兩種主要運作模式：  
  User mode模擬模式  
  亦即是使用者模式。QEMU能啟動那些為不同中央處理器編譯的Linux程式。而Wine及Dosemu是其主要目標。  

  System mode模擬模式  
  亦即是系統模式。QEMU能模擬整個電腦系統，包括中央處理器及其他週邊裝置。它使得為系統源代碼進行測試及除錯工作變得容易。其亦能用來在一部主機上虛擬數部不同虛擬電腦。

* **Related parts of our lab**  
  我們將會用到 QEMU 去模擬硬體平台，並在裡面啟動 gdbserver。  
  啟動之後在 Ubuntu 上執行 gdb 並連上 QEMU 上的 gdbserver。  

* **Questions about the topic or our lab**  
  沒有。