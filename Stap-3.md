# Temperatuur en vochtigheid

Met behulp van DHT11 gaan we aan de slag met het meten van de temperatuur en de vochtigheid.

We importeren de nodige bibliotheek van deze sensor.

```javascript
import Adafruit_DHT
```
*Niet toevoegen.*

Vul de code aan met:

```javascript
# DHT declareren
dht_sensor = Adafruit_DHT.DHT11
# GPIO voor dht sensor
gpio_sensor = 18
```
```javascript
# Commando voor DHT
@bot.message_handler(commands=['temperatuur'])
def hallo(message):
    bot.reply_to(message, "Temperatuur wordt gemeten...")
    # Meting
    humidity, temperature = Adafruit_DHT.read_retry(dht_sensor, gpio_sensor)
    # Meting sturen via telegram
    bot.reply_to(message, 'Temp={0:0.1f}°C  Humidity={1:0.1f}%'.format(temperature, humidity))
```