# **Lab5 Preview Report**
## Topics  
* **Accelerometers**  
* **Web framework like ruby on rails, django, etc.**

## **Accelerometers**
* **Introduction**  
  **Accelerometer** (加速規)會根據裝置的移動感應器偵測到的活動傳送事件。這個資料代表裝置的位置或是沿著三維軸的移動。當裝置移動時，感應器會偵測此移動並傳回加速資料。 
 
  應用：   
  * 在手機的應用可作為：  
    * 相機的防手震功能  
    * 照片隨手轉自動旋轉功能  
    * 計步器功能  
    * 取代搖桿或上下左右按鍵的遊戲應用  
    * 取代menu按鍵,可上下左右翻頁  
    * 手搖速撥  
    * 揮動時led打出, 將光線連貫在一起所形成的文字或圖片，來傳遞訊息  
    * 與GPS結合作室內與隧道內定位, ....等多種應用  

  * MEMS加速規最常見於現代汽車的安全氣囊系統上，以偵測碰撞發生時車輛突然的減速度。  
  
  * 將加速規運用在定位的估算上的研究也正在進行。全球定位系統必須接收到衛星訊號才能使用，如果裝置進到坑道內，就可以利用加速規來推斷位置。  

* **Related parts of our lab**  
  我們會用到 FRDM-KL25Z 來做這次實驗。這個板子上包刮 3D accelerometer、touch sensor、RGB LED light，我們可以知道這上面的sensor在空間中的三維資訊。

* **Questions about the topic or our lab**  
  `root@nitrogen6x# /test_recv_arm /dev/ttymxc0` 不知道這是什麼？

## **Web framework like ruby on rails, django, etc.**  
* **Introduction**  
  什麼是框架(framework)？它跟程式庫(Library)有何不同？  

  從以前開始可能你就一直在使用程式庫，你的程式流程一直在你的控制之內，你決定了程式何時要使用程式庫來詢問使用者問題、何時要讀取使用者回應、何時要處理結果...。  

  當你開始使用框架，你會發現不是你決定程式流程，而是由你來定義函式，由框架決定何時來呼叫你定義的函式。流程的控制權被反轉了，現在是框架在定義流程，在既定的流程中框架會呼叫你的函式，而不是你來呼叫框架。  

  在談到框架時，經常會聽到 IoC 這個縮寫名稱，也就是 Inversion of Control，既控制權反轉，什麼控制權被反轉了？**誰能決定程式的流程**！  

  應用程式開發時是否需要使用框架，有很多考量點。然而簡單來說，使用程式庫時，開發者會擁有較高的自由度；使用框架時，開發者會受到較大的限制，但是卻有助於減輕網頁開發時共通性活動的工作負荷。

  以下是幾個 web framework 的簡單介紹：  
  
  **Django**  
  是一個開放原始碼的Web應用框架，由Python寫成。採用了MVC的軟體設計模式，即模型M，視圖V和控制器C。  
  
  Django 框架的核心包括：  
  * 一個**物件導向**的對映器，用作資料模型（以Python類的形式定義）和關聯性資料庫間的媒介；  
  * 一個基於正規表式的URL分發器；  
  * 一個視圖系統，用於處理請求；  
  * 一個模板系統。  

  **Ruby on Rails**  
  Ruby on Rails（簡稱ROR，或Rails），是一個使用Ruby語言寫的開源Web應用框架，它是嚴格按照MVC結構開發的。它努力使自身保持簡單，來使實際的應用開發時的代碼更少，使用最少的配置。  

  Rails的設計原則包括「不做重複的事」（Don't Repeat Yourself）和「慣例優於設定」（Convention Over Configuration）  

  Ruby on Rails是一種結合Ruby語言與Rails平台的一種網頁程式語言，Ruby語言以自然、簡潔、快速著稱，全面支援物件導向程式設計，而Rails則是Ruby廣泛應用方式之一，在Rails平台上設計出一套獨特的MVC開發架構，採取模型（Model）、外觀（View）、控制器（Controller）分離的開發方式，不但減少了開發中的問題，更簡化了許多繁複的動作。
* **Related parts of our lab**  

* **Questions about the topic or our lab**  
  web framework的概念還是不懂。

