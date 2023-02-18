Docker容器技術本身是基於linux的。

* docker 在windows上可使用Hyper-V或WSL作為docker引擎

#### Windows上安裝Docker ####

1. BIOS開啟虛擬化技術
2. 開啟虛擬機器管理程式(Hyper-v)
3. 安裝docker desktop
4. 命令列執行 docker version 檢查是否成功安裝

#### 命令 ####

* docker : 顯示docker命令有哪些用法
* docer [A命令] --help : 顯示A命令的用法
* docker info : 顯示當前docker環境基本狀態
* docker container stop $(docker container ps -aq): 批次停止
* docker container run -p 80:80 nginx: 創建docker並映射80port
* docker container run --detached -p 80:80 nginx: 創建docker並採用detached模式
* docker attach [docker id]: 重新attach某個container
* docker container run -it: 創建容器，並進入交互模式
* docker container exec -it: 以交互模式進入一個已建立好的容器

#### Attatched vs Detached ####

