![ERD](https://user-images.githubusercontent.com/60315683/143969449-a7b8c6c6-4037-4621-8fff-e50038798e76.png)

Redis Stream
```shell
127.0.0.1:6379> xrevrange 99fe47d5-0425-4c21-99bd-71185f30ae14 + - COUNT 3
1) 1) "1637816157867-0"
   2) 1) "type"
      2) "UPDATE_TASK_INFORMATION"
      3) "projectId"
      4) "99fe47d5-0425-4c21-99bd-71185f30ae14"
      5) "user"
      6) "Admin"
      7) "data"
      8) "{\"nodeFrom\":193,\"dataFrom\":{\"changed\":{\"labelIds\":\"[17,24,22,20,18,23,19,21,25]\"}},\"dataTo\":{\"changed\":{\"labelIds\":\"[17,24,22,20,18,23,19,21,25]\"}}}"
2) 1) "1637816145232-0"
   2) 1) "type"
      2) "UPDATE_TASK_INFORMATION"
      3) "projectId"
      4) "99fe47d5-0425-4c21-99bd-71185f30ae14"
      5) "user"
      6) "Admin"
      7) "data"
      8) "{\"nodeFrom\":193,\"dataFrom\":{\"changed\":{\"labelIds\":\"[17,24,22,20,18,23,19,21]\"}},\"dataTo\":{\"changed\":{\"labelIds\":\"[17,24,22,20,18,23,19,21]\"}}}"
3) 1) "1637816000985-0"
   2) 1) "type"
      2) "UPDATE_TASK_INFORMATION"
      3) "projectId"
      4) "99fe47d5-0425-4c21-99bd-71185f30ae14"
      5) "user"
      6) "Admin"
      7) "data"
      8) "{\"nodeFrom\":193,\"dataFrom\":{\"changed\":{\"labelIds\":\"[17,24,22,20,18,23,19]\"}},\"dataTo\":{\"changed\":{\"labelIds\":\"[17,24,22,20,18,23,19]\"}}}"
```
```
Stream Id: Project Id
Entry Id: Redis Stream * 연산자로 자동 생성, <millisecondsTime>-<sequenceNumber>
Data: {
    type: Event Type, 
    projectId: Project Id, 
    user: User Id, 
    data: 소켓 명세를 따름
}
```
[소켓 명세](https://docs.google.com/spreadsheets/d/1pYbjgkuRdAL2juaMyMAYzO56XNddkIScgH8Sp-mtD7o/edit#gid=0)
## version
v1.0.1 : (21.11.30)