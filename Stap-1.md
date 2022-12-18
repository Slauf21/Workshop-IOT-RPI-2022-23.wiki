# Bot commando

Om nu commando's te versturen en te ontvangen gaan we een stukje code toevoegen aan de code (Workshop.py) waarmee je gestart was in de workshop.

Vul de code aan met:

```javascript
# Commando voor simpele reply
@bot.message_handler(commands=['hallo'])
def hallo(message):
    bot.reply_to(message, "Hi from TELEBOT!!!!!!")
```



[Oplossing](https://github.com/Slauf21/Workshop-IOT-RPI-2022-23/blob/d5582d870fb66c71ffda90830a7b3d590b0ce82f/Python_bot/Oplossingen/stap1.py)