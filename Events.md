## Events
Events are registered using the `@client.event` decorator, for example:
```py
@client.event
async def on_ready():
    print('Ready')
    
@client.event
async def on_message(ctx):
    print(f"New Message: {ctx.text}")
```

### Connection
```py
on_connect()
```
Called when the bot connects to SLChat. This is not the same as the bot being fully initialized.

```py
on_ready()
```
Called when the bot is fully initialized.
### Messages
```py
on_message(context)
```
Called when a new message is received.
```py
on_message_edit(context)
```
Called when a message is updated.
```py
on_message_delete(context)
```
Called when a message is deleted.

### Servers
```py
on_server_join(server)
```
Called when the bot joins a server.
```py
on_server_remove(server)
```
Called when the bot is removed from a server.
```py
on_server_update(server)
```
Called when a server is updated.

### DMs
```py
on_dm_join(dm)
```
Called when a DM is created.
```py
on_dm_remove(dm)
```
Called when a DM is removed.

### Users
```py
on_user_join(user, server)
```
Called when a user joins a server.
```py
on_user_remove(user, server)
```
Called when a user leaves a server.

### Miscellaneous
```py
on_typing(chat, user)
```
Called when a user starts typing in a chat.
```py
on_error(exception, context)
```
Called when an error occurs.