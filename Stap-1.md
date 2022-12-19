# Bot commando

Om nu commando's te versturen en te ontvangen gaan we een stukje code toevoegen aan de code (Workshop.py) waarmee je gestart was.

We importeren als eerst 'telebot' om functies van deze bibliotheek te gebruiken om bijvoorbeeld een bericht te sturen via Telegram.

```javascript
import telebot
```
*Niet toevoegen.*

Vul de code aan met:

We maken een 'bot.message_handler' aan om  om telegramberichten af te handelen. Dit kunnen we met andere woorden ook ons eerste commando noemen. Hierin zit een functie die een vast antwoord stuurt indien je '/hallo' stuurt via Telegram.

```javascript
# Commando voor simpele reply
@bot.message_handler(commands=['hallo'])
def hallo(message):
    bot.reply_to(message, "Hi from TELEBOT!!!!!!")
```
Voeg 'bot.polling' toe aan het einde van de code om de programma continu te laten lopen. Op deze manier kan je constant handelingen uitvoeren.

```javascript
bot.polling()
```

Nu kan je in Telegram bot het nieuwe commando '/hallo' sturen.

<ins> Herinnering: </ins>

Je moet de code opnieuw slepen en overschrijven m.b.v. FileZilla en runnen met 'python3 Workshop.py'
Om een lopend programma te stoppen moet je in de putty terminal de sneltoets ctrl+C gebruiken.

Hier is de [oplossing](https://github.com/Slauf21/Workshop-IOT-RPI-2022-23/blob/ad57598d8c386ad822c08607d8b547e3f1a9d2cc/Python_bot/Oplossingen/stap1.py) indien het niet lukt.