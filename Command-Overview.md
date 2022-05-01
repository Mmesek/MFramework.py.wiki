In MFramework, typehints as well as docstrings are important to set command details.

Permissions are currently hierarchy-based groups sourced from Database's role configuration

## Example command:
```python
@register(group=Groups.GLOBAL)
async def say(ctx: Context, text: str, repeat: int = 1) -> str:
    """
    Makes bot say things!
    Params
    ------
    text:
        Text to send as a bot
    repeat:
        Amount of times bot should repeat this message
    """
    for i in range(repeat):
        await ctx.reply(text)
    return f'Said "{text}" x {repeat}!'
```

## Decorator to Register Command
`@register` is a decorator that marks function as a command, it accepts multiple keyword arguments to customize it's behaviour, most notably:
- `group` - Which lowest permission group should have access to this command.
- `interaction` - By default, all commands are slash-enabled, though particular function can be set to only message-based by setting this to `False`
- `auto_defer` - By default, all interactions are ACKnowledged automatically, however responding with a modal requires sending different response, thus if your function is Modal based, it's recommended to switch this to `False` (Note that you still have less than 3s to respond to Discord's interaction)
- `guild` - If it's a guild-only command, set ID of this guild here
- `private_response` - Whether response should be private

### Context
`ctx: Context`

`Context` is command's context - command's message or interaction - it also provides unified way of interacting with both of them.

### Typehints
`: str`, `: int`

`Typehints` are required in order to correctly set option type (for slash commands) and later on typecast in certain cases.

### Docstrings
```py
"""
Docstring
Params
------
parameter:
    Option docstring
"""
```
`Docstrings` are used as a command and option documentation within Discord client, ommiting them will result in `MISSING DOCSTRING` visibile while using slash command in Discord
