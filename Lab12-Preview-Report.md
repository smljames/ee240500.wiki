# **Lab12 Preview Report**

## Topics
* **OpenCV or image processing libraries**
* **QT or GUI framework**

## **OpenCV or image processing libraries**
* **Introduction**  
  **OpenCV**  
  **OpenCV 的全稱是 Open Source Computer Vision Library**，是一個跨平台的電腦視覺庫。OpenCV 是由英特爾公司發起並參與開發，以 BSD 授權條款授權發行，可以在商業和研究領域中免費使用。OpenCV 可用於開發實時的**圖像處理**、**電腦視覺**以及**模式識別程式**。該程式庫也可以使用英特爾公司的IPP進行加速處理。
  
  OpenCV 用 C++ 語言編寫，它的主要介面也是 C++ 語言，但是依然保留了大量的 C 語言介面。該庫也有大量的 Python, Java and MATLAB/OCTAVE (版本2.5) 的介面。這些語言的 API 介面函式可以通過線上文件獲得。現在也提供對於 C#, Ch, Ruby 的支援。所有新的開發和演算法都是用C++介面。一個使用CUDA的GPU介面也於2010年9月開始實作。

  需要處理到跟影像相關的技術就可透過OpenCV完協助：  
  * 場景重建
  * 事件偵測
  * 識別目標
  * 追蹤
  * 影像恢復

  **Python Imaging Library (PIL)**  
  **PIL 是 Python 下最有名的影像處理套件**，由許多不同的模組所組成，並且提供了許多的處理功能，允許我們在簡單的 Python 程式裡進行影像的處理。由於影像處理牽涉到了大量的數學運算，因此 PIL 中有許多的模組是用 C 語言所寫成的，以提昇處理的效率。不過，在使用的時候，我們當然不必在意這樣的問題，只管放心地用就是了。
 
  PIL 具備 (但不限於) 以下的能力：
  * 數十種圖檔格式的讀寫能力。常見的 JPEG, PNG, BMP, GIF, TIFF 等格式，都在 PIL 的支援之列。另外，PIL 也支援黑白、灰階、自訂調色盤、RGB true color、帶有透明屬性的 RBG true color、CMYK 及其它數種的影像模式。相當齊全。
  * 基本的影像資料操作：裁切、平移、旋轉、改變尺寸、調置 (transpose)、剪下與貼上等等。
  * 強化圖形：亮度、色調、對比、銳利度。
  * 色彩處理。
  * PIL 提供十數種濾鏡 (filter)。當然，這個數目遠遠不能與 Photoshop® 或 GIMP® 這樣的專業特效處理軟體相比；但 PIL 提供的這些濾鏡可以用在 Python 程式裡面，提供批次化處理的能力。
  * PIL 可以在影像中繪圖製點、線、面、幾何形狀、填滿、文字等等。

* **Related parts of our lab**  
  此次 lab 將用 OpenCV 來處理物件辨識的功能，這將會可以用到 final project 中讓 robot 能夠辨識物體並做出相對應動作。
  
* **Questions about the topic or our lab**  
  沒有。

## **QT or GUI framework**
* **Introduction**  
  Qt 是一個跨平台的 C++ 應用程式開發框架。廣泛用於開發 GUI 程式，這種情況下又被稱為部件工具箱。也可用於開發非 GUI 程式，比如控制台工具和伺服器。
  
  **Qt 的 Graphics View 是一個用來做大量 2D 物件的繪製、互動、管理的框架 (framework)**。透過這個架構裡的 Scene、View 和 item 的組合，Graphics View 這個框架可以提供非常有效率、而且方便使用大量物件的 2D 繪製效果；同時，也還支援旋轉、縮放、選取、動畫等等的顯示與互動效果。所以如果是使用 Qt 當作圖形介面，而且需要畫出一些可能會有互動、需要選取的物件的時候，Graphics View 應該算是個不錯的選擇。

  Qt Graphics View 的架構，基本上主要有三種元件：  
  * Scene (場景) 
  * View (顯示區域)
  * Item (場景內的物件)  

  他們的型別分別是 QGraphicsScene、QGraphicsView 和 QGraphicsItem

* **Related parts of our lab**  
  我們將用 Qt 當作 OpenCV 的圖形介面，要熟悉 Qt 與 OpenCV 之間的關係。

* **Questions about the topic or our lab**  
  沒有。