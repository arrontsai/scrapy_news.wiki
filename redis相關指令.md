- 首先通過密碼進入redis  <br>
`docker exec -it [container id] redis-cli`

- 驗證 <br>
`auth lala2020`

- 查看目前 keys: <br>
`keys *`

- 清理 redis <br>
`flushall` 刪除所有數據庫中的key
