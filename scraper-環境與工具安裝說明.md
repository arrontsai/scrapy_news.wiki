
### 安裝docker-compose
首先要先安裝 python-pip，可透過 apt-get 來安裝：<br>
`sudo apt-get update`<br>
`sudo apt-get upgrade`<br>
`sudo apt-get install python-pip`<br><br>
接著我們就使用pip指令來讓自己更新:<br>
`pip install --upgrade pip`<br>
如果想查看目前pip版本，可使用：<br>
`pip -V`<br>
如果要安裝python3.x環境，就再下指令下載：<br>
`sudo apt-get install python3-pip`<br><br>
最後，透過pip安裝dokcer-compose就可以完成：<br>
`pip install docker-compose`<br>
（好像還有個東西要裝，但我忘了）

### pyenv建置
如果想要在vm裡面建一個測試爬蟲的環境，可以用pyenv建一個python虛擬環境<br>
`sudo apt-get install python3-venv`<br>
`python3 -m venv env`<br>
安裝好後，開啟方式：<br>
`source env/bin/activate`<br>
關閉方式：<br>
`deactivate`<br>

### 測試環境會用到的container啟動並完成設定
`sudo docker-compose -f docker-compose-dev.yaml`

### 創建log file
因為有使用scrapy log功能，所以需要在 info-scraper-master/scraper 創建資料夾：log