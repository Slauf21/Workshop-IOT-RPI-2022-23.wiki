# PiCamera

Nu gaan we verder met het maken van een foto met de PiCamera en deze door te sturen via Telegram.

Om de PiCamera te kunnen gebruiken importeren we onderstaande bibliotheek:

```javascript
from picamera import PiCamera
```
*Niet toevoegen.*

Vul de code aan met:

```javascript
# Resolutie camera instellen
camera = PiCamera()
camera.resolution = (640,480)
```
```javascript
# Commando voor foto
@bot.message_handler(commands=['foto'])
def hallo(message):
    bot.reply_to(message, "Foto is onderweg...")
    # Capture
    camera.capture('/home/pem/Desktop/pem_python/image.jpg')
    # Foto sturen via telegram
    bot.send_photo(chat_id, photo=open('/home/pem/Desktop/pem_python/image.jpg', 'rb'))
```

Hier is de [oplossing](https://github.com/Slauf21/Workshop-IOT-RPI-2022-23/blob/d5582d870fb66c71ffda90830a7b3d590b0ce82f/Python_bot/Oplossingen/stap2.py) indien het niet lukt.