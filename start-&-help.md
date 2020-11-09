Every Telegram bot have a start and help commands. For its simplicity, you can look at its implementations to make your own commands.

In this app, the `/start` and `/help` commands match. So we'll refer to these two as one: `start`.

The `/start` command is designed to behave one way in a private chat and another in a group chat. This is because the list of commands available for the two types of chat are different.

`INTRO_PV` in [line 13](https://github.com/2kodevs/matcom_scheduler/blob/main/src/bot/handlers/start.py#L13) is the main message that is displayed after you send the command to the bot.

[Line 23 to 29](https://github.com/2kodevs/matcom_scheduler/blob/main/src/bot/handlers/start.py#L23-L29) describes the list of commands available in a private chat with the bot.

```python
commands_pv = [
        ('start'    , 'Inicia el bot.'),
        ('config'   , 'Configura las opciones de la discución.'),
        ('vote'     , 'Toma parte en la discusión actual.'),
        ('cancel'   , 'Cancela una acción en la configuración o la votación actual si se usa en el grupo.'),
        ('help'     , 'Muestra la ayuda.')
    ]
``` 

If you create a new command, you must update the command `/start` in the chat type for which it is available. The settings for the `/start` of a chat group are self explanatory in the code: the prefixes `G` and `_group`, stands for group.
