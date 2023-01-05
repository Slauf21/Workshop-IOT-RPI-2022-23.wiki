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

We maken een commando aan om de bewegingssensor aan te zetten met 'motion_aan'. Wanneer deze commando wordt opgeroepen zal er een functie 'motion_det' beginnen waarin de sensor zal uitgelezen worden. Voeg nu onderaan deze functie toe.

*Functies kan je oproepen door de naam gevolgd met '()' te implementeren in je code.*

```javascript
# Commando voor aanzetten bewegingssensor
@bot.message_handler(commands=['motion_aan'])
def motion_aan(message):
    bot.reply_to(message, "Bewegingssensor wordt aangezet")
    # ROEP HIER FUNCTIE OP
```

Binnen de functie 'motion_det' zorgt de while lus dat onderstaande continu uitgevoerd wordt. Met 'if pir.motion_detected' wordt er afgevraagd of er bewegings is en indien er beweging is zal er een bericht met het uur gestuurd worden. Er wordt een vertraging gezet in de functie van 3 seconden met 'time.sleep'. Dit is nodig zodat we geen oneindig veel berichten ontvangen.
```javascript
# Aansturen bewegingssensor
def motion_det():
    while True:
        if pir.motion_detected:
            bot.send_message(chat_id, text = "Beweging gedetecteerd! -> " + " " + (time.strftime("%H:%M:%S")))
            time.sleep(3)
        else:
            time.sleep(3)
```

<ins> Herinnering: </ins>

Je moet de code opnieuw slepen en overschrijven m.b.v. FileZilla en runnen met 'python3 Workshop.py'

Hier is de [oplossing](https://github.com/Slauf21/Workshop-IOT-RPI-2022-23/blob/907884e49cd3015d4a9acb1288c0e78f32a3b8c6/Python_bot/Oplossingen/stap5.py) indien het niet lukt.