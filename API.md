# Routes: 
## /ai
1. /ai/message{
1.  "model":string, <- имя модели
1.  "message":string, <- текст сообщения
1.  "stream":bool, <-отправка в реальном времени 
1. }
## /status
{
  "busy":bool, <- Статус ноды
  "users":int
}