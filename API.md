# Routes: 
## /ai
### /ai/message 
```
{
   "model": string, > имя модели
   "message": string, > текст сообщения
   "stream": bool, > отправка в реальном времени
}
```
## /status
```
{
  "busy": bool, > Статус ноды
  "users": int
}
```