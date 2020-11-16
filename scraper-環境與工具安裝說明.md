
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

### 使用docker安裝redis
`sudo docker run --name redis -p 6379:6379 -d redis:6.0.5`<br>
目前最新版號為6.0.5，想直接下載最新：<br>
`sudo docker run --name redis -p 6379:6379 -d redis:latest`<br>


### 使用docker安裝mongoDB
`sudo docker run --name mongo -v [放想要儲存data位置的路徑]:/data/db -p 27017:27017 -d mongo:3`

### redis權限設定
可以用`sudo docker ps`查看container ID<br>
`docker exec -it [container ID] redis-cli`<br>
`CONFIG SET requirepass "你的密碼"`<br>


### mongoDB權限設定
`docker exec -it [container ID] mongo`<br>
mongo>`use admin`; #需要先進入admin資料庫<br>
設定UserName以及password：<br>
mongo>`db.createUser( { user: "UserName", pwd: "password", roles: [ { role: "userAdminAnyDatabase", db: "admin" } ] } );`<br><br>

admin資料庫有幾個特殊的role：<br>
readAnyDatabase > 讀取所有資料庫<br>
readWriteAnyDatabase > 讀寫所有資料庫<br>
userAdminAnyDatabase > 管理所有資料庫使用者<br>
dbAdminAnyDatabase > 所有資料庫的管理者<br>
root > 最高權限<br>


### pyenv建置
如果想要在vm裡面建一個測試爬蟲的環境，可以用pyenv建一個python虛擬環境<br>
`sudo apt-get install python3-venv`<br>
`python3 -m venv env`<br>
`pip install -r requirements.txt`<br>
安裝好後，開啟方式：<br>
`source env/bin/activate`<br>
關閉方式：<br>
`deactivate`<br>