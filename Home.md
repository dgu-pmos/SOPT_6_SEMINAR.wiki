## 채팅 텍스트 전송

| 메소드 | 경로                  | 짧은 설명      |
| ------ | --------------------- | -------------- |
| POST | /chat | 채팅 텍스트 전송 |


### 응답 바디

#### SUCCESS :  성공

```json

```
#### FAIL : DB 오류
```json
{
    "status": 600,
    "success": false,
    "message": "DB 오류"
 }
```
#### FAIL : 서버 오류
```json
{
    "status": 500,
    "success": false,
    "message" : "Internal Server Error"
 }
```
------