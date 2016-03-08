# **Lab4 Preview Report**
## Topics  
* **Network file systems**  

## **Network file systems**  
* **Introduction**  
  NFS：Network File System，不同機器透過網路分享檔案，也可以看做是一個 file server 檔案伺服器。本地端機器可以將遠端的NFS分享的目錄，掛載到本地端的機器當中，在本地端的機器看來，遠端主機的目錄就好像是自己的一個磁碟分割槽！使用起來相當方便！  

  RPC：Remote Procedure Call，RPC 最主要的功能就是在指定每個 NFS 功能所對應的 port number，並且回報給用戶端，讓用戶端可以連結到正確的埠口上去。當伺服器在啟動 NFS 時會隨機取用數個埠口，並主動的向 RPC 註冊，因此 RPC 可以知道每個埠口對應的 NFS 功能，然後 RPC 又是固定使用 port 111 來監聽用戶端的需求並回報用戶端正確的埠口， 所以當然可以讓 NFS 的啟動更為輕鬆。  
  
  /etc/exports：能夠放置要和其他電腦分享的directory。  

* **Related parts of our lab**  
  首先我們在 /mnt 下先建立連結，準備好需要被掛載的資料夾 /mnt/rfs。  
  在本機端架設好 NFS 伺服器，再從板子端掛載已準備好分享的 directory，此時若本機端在此資料夾下修改/新增檔案，板子端將會受到一樣的指令。我們用 NFS directory 當作 Nitrogen6X 的根目錄系統，並用此根目錄系統開機。  

* **Questions about the topic or our lab**  
  目前沒有。