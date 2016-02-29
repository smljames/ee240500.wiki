# **Lab3 Preview Report**
## Topic
* **Cross-compiler tool chains**
* **CMake**

## **Cross-compiler tool chains**  
* **Introduction**  
  當我們完成原始碼檔案的編寫之後，要將檔案「編譯(compile)」成作業系統看得懂的 binary program 才可執行，  
  而這編譯的動作則要由「編譯器(compiler)」來完成。  

  在**嵌入式系統**中，通常我們需要做 cross-development，也就是「source code」跟「可執行的 program」是位於不同的平台，  
而這時候則需要 **cross-compiler** 將 source code 編譯成執行平台的作業系統看得懂的 program。  
  示意圖：  
  `source code -> cross-compiler -> target CPU binary program`
  
  
