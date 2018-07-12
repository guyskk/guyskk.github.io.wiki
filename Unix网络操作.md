### 查看监听端口

```
netstat -npalt | grep LISTEN

lsof -iTCP -sTCP:LISTEN -P -n
```