# PiCamera

Nu gaan we verder met het maken van een foto met de PiCamera en deze door te sturen via Telegram.

Om de PiCamera te kunnen gebruiken importeren we onderstaande bibliotheek.

```javascript
from picamera import PiCamera
```
*Niet toevoegen.*

Vul de code aan met:

We stellen als eerste de resolutie van de camera in.

```javascript
# Resolutie camera instellen
camera = PiCamera()
camera.resolution = (640,480)
```
Als tweede gaan we een nieuwe commando aanmaken die bij '/foto' weer een vast antwoord zal sturen. Hierna zal er een foto gemaakt worden met 'camera.capture' en opgeslagen worden op het bureaublad van de Raspberry Pi. Vervolgens wordt deze foto gestuurd via Telegram. Het is belangrijk om hier twee keer de juiste bestandslocatie mee te geven.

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
*Bij elk nieuwe foto wordt hetzelfde foto overgeschreven.*

Hier is de [oplossing](https://github.com/Slauf21/Workshop-IOT-RPI-2022-23/blob/a9d6faf3b3a60223d2f820b9a599da694d3ea902/Python_bot/Oplossingen/stap2.py) indien het niet lukt.