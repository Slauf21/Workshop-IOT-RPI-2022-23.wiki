# Relais aansturen

Vervolgens gaan we aan de slag met een relais. Hiermee kunnen we bijvoorbeeld een lamp mee aansturen.

We importeren de nodige bibliotheek van het relais. Deze bibliotheek is een standaard voor het activeren van pinnen op de Raspberry Pi.

```javascript
import RPi.GPIO as GPIO
```
*Niet toevoegen.*

We koppelen pinnummer 21 aan 'gpio_relais'. Verder wordt deze pin als uitgang (GPIO.OUT) gezet.

```javascript
# Relais declareren
GPIO.setmode(GPIO.BCM)
gpio_relais = 21
GPIO.setup(gpio_relais, GPIO.OUT)
```
**Oefening**

Onderstaande een commando om een relais aan te zetten. Implementeer nu een tweede commando die het relais uit kan zetten.

```javascript
# Commando voor aanzetten relais
@bot.message_handler(commands=['relais_aan'])
def relais_aan(message):
    bot.reply_to(message, "Relais wordt aangezet")
    GPIO.output(gpio_relais, GPIO.HIGH)
```
<ins> Herinnering: </ins>

Je moet de code opnieuw slepen en overschrijven m.b.v. FileZilla en runnen met 'python3 Workshop.py'

Hier is de [oplossing](https://github.com/Slauf21/Workshop-IOT-RPI-2022-23/blob/e2ab2abe0c932588d678145c5b5319fd4923281a/Python_bot/Oplossingen/stap4.py) indien het niet lukt.