# Bewegingsmelder

Als laatste gaan we een bewegingssensor implementeren. Met deze sensor kunnen we instellen dat we een melding krijgen wanneer er beweging treedt.

We importeren de nodige bibliotheken van de sensor. Deze bibliotheek is een standaard voor het activeren van pinnen op de Raspberry Pi.

```javascript
from gpiozero import MotionSensor
import board
```
*Niet toevoegen.*

We koppelen pinnummer 24 aan 'pir'.
```javascript
# Bewegingssensor declareren
pir = MotionSensor(24)
```

**Oefening**

We maken een commando aan om de beweginssensor aan te zetten met 'motion_aan'. Wanneer deze commando wordt opgeroepen zal er een functie 'motion_det' beginnen waarin de sensor zal uitgelezen worden. Voeg nu onderaan deze functie toe.

*Functies kan je oproepen door de naam gevolgd met '()' te implementeren in je code.*

```javascript
# Commando voor aanzetten beweginssensor
@bot.message_handler(commands=['motion_aan'])
def motion_aan(message):
    bot.reply_to(message, "Bewegingssensor wordt aangezet")
    # ROEP HIER FUNCTIE OP
```

```javascript
# Aansturen beweginssensor
def motion_det():
    try:
        while True:
            if pir.motion_detected:
                bot.send_message(chat_id, text = "Beweging gedetecteerd! -> " + " " + (time.strftime("%H:%M:%S")))
                time.sleep(3)
            else:
                time.sleep(3)

    except KeyboardInterrupt:
        print('interrupted!')
```