# Routes: 
## /ai
1. /ai/message{\n
   "model": string, <- имя модели\n
   "message": string, <- текст сообщения\n
   "stream": bool, <-отправка в реальном времени\n
  }\n
## /status
{\n
  "busy": bool, <- Статус ноды\n
  "users": int\n
}\n