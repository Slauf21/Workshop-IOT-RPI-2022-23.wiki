# PiCamera

Nu gaan we verder met het maken van een foto met de PiCamera en deze door te sturen via Telegram.

Om een lopend programma te stoppen moet je in de putty terminal de sneltoets ctrl+C gebruiken.

Om de PiCamera te kunnen gebruiken importeren we onderstaande bibliotheek.

```javascript
from picamera import PiCamera
```
*Niet toevoegen.*

Vul de code aan met:

We stellen als eerste de resolutie van de camera in. Dit is een declaratie. Dus voeg dit stuk code onder de **Declaratie** gedeelte.

```javascript
# Resolutie camera instellen
camera = PiCamera()
camera.resolution = (640,480)
```
Als tweede gaan we een nieuwe commando aanmaken die bij '/foto' weer een vast antwoord zal sturen. Hierna zal er een foto gemaakt worden met 'camera.capture' en opgeslagen worden op het bureaublad van de Raspberry Pi. Vervolgens wordt deze foto gestuurd via Telegram. Het is belangrijk om hier twee keer de juiste bestandslocatie mee te geven.

```javascript
# Commando voor foto
@bot.message_handler(commands=['foto'])
def foto(message):
    bot.reply_to(message, "Foto is onderweg...")
    # Capture
    camera.capture('/home/pi/Desktop/image.jpg')
    # Foto sturen via telegram
    bot.send_photo(chat_id, photo=open('/home/pi/Desktop/image.jpg', 'rb'))
```
*Bij elk nieuwe foto wordt hetzelfde foto overgeschreven.*

<ins> Herinnering: </ins>

De bot.polling() regel moet altijd helemaal vanonder staan.

Je moet de code opnieuw slepen en overschrijven m.b.v. FileZilla en runnen met 'python3 Workshop.py'

Hier is de [oplossing](https://github.com/Slauf21/Workshop-IOT-RPI-2022-23/blob/e2ab2abe0c932588d678145c5b5319fd4923281a/Python_bot/Oplossingen/stap2.py) indien het niet lukt.