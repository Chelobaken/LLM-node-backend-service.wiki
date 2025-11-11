# Kafka path
## Получить чат
```
chat_имя_плользователя
{
  "messages":[
     { "message": string, > текст сообщения},
  ] 
}
```
## Получить чат
```
new_chat_имя_плользователя
{
   "model": string, > имя модели
   "message": string, > текст сообщения
   "stream": bool, > отправка в реальном времени
}
```