# Temperatuur en vochtigheid

Met behulp van DHT11 gaan we aan de slag met het meten van de temperatuur en de vochtigheid.

We importeren de nodige bibliotheek van deze sensor.

```javascript
import Adafruit_DHT
```
*Niet toevoegen.*

Vul de code aan met:

We maken als eerst een variabele 'dht_sensor' aan waarin we DHT11 aan koppelen uit de bibliotheek. Vervolgens maken we een tweede variabele aan waarin we een pinnummer aan koppelen. Deze pinnummer is de pin op de Raspberry Pi die verbonden is met de data pin van de sensor.

```javascript
# DHT declareren
dht_sensor = Adafruit_DHT.DHT11
# GPIO voor dht sensor
gpio_sensor = 18
```
**Oefening**

Maak nu zelf een commando aan die reageert indien er '/temperatuur' ingevoerd wordt. Voeg onderstaande regels toe in je functie om de meting waar te maken.

```javascript
# Meting
humidity, temperature = Adafruit_DHT.read_retry(dht_sensor, gpio_sensor)
# Meting sturen via telegram
bot.reply_to(message, 'Temp={0:0.1f}°C  Humidity={1:0.1f}%'.format(temperature, humidity))
```
<ins> Herinnering: </ins>

Je moet de code opnieuw slepen en overschrijven m.b.v. FileZilla en runnen met 'python3 Workshop.py'

Hier is de [oplossing](https://github.com/Slauf21/Workshop-IOT-RPI-2022-23/blob/e2ab2abe0c932588d678145c5b5319fd4923281a/Python_bot/Oplossingen/stap3.py) indien het niet lukt.