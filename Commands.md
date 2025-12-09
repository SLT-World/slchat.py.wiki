## Parameters
Commands can accept parameters, which let users provide input. There are several types of parameters that can be used.
### Positional Parameters
Commands can accept positional arguments, where each argument corresponds to a parameter in the function, for example:
```py
@client.command()
async def test(ctx, arg):
    await ctx.send(arg)
```
**Usage:**
```
!test hello
```
To pass multi-word arguments, wrap them in quotes:
```
!test "hello world"
```

Commands can also accept multiple positional arguments, for example:
```py
@client.command()
async def test(ctx, arg1, arg2):
    await ctx.send(f'You passed {arg1} and {arg2}')
```

### Variable-Length Parameters
Commands can accept an undetermined number of arguments by using the *args syntax, for example:
```py
@client.command()
async def test(ctx, *args):
    arguments = ', '.join(args)
    await ctx.send(f'{len(args)} arguments: {arguments}')
```
**Usage:**
```
!test one two three
```

### Keyword-Only Parameters
Commands can accept multi-word input without requiring quotes by using a keyword-only parameter with *, for example:
```py
@client.command()
async def test(ctx, *, arg):
    await ctx.send(arg)
```
**Usage:**
```
!test hello world
```

## Converters
Converters automatically transform arguments into specific types.
### Basic Converters
A converter is a callable that takes the raw input and returns a transformed value.

For example, converting two arguments to integers for addition:
```py
@client.command()
async def add(ctx, a: int, b: int):
    await ctx.send(a + b)
```
**Usage:**
```
!add 3 5
```

### Boolean Converter
Unlike the other basic converters, it evaluates the argument as True or False based on its given content, instead of a direct cast.

```py
lowered = str(value).strip().lower()
if lowered in ('yes', 'y', 'true', 't', '1', 'enable', 'on'):
    return True
elif lowered in ('no', 'n', 'false', 'f', '0', 'disable', 'off'):
    return False
```
**Usage:**
```py
@client.command()
async def toggle(ctx, option: bool):
    if option:
        await ctx.send("Enabled")
    else:
        await ctx.send("Disabled")
```
```
!toggle yes
!toggle off
```

## Decorators
A clean way to turn functions into commands or command groups.
### Command
```py
@client.command(name="example", description="An example command", aliases=["ex", "exmp"])
async def example_command(ctx):
    await ctx.send("Example")
```
Turns a function into a command.
#### Parameters
Parameter | Type | Description
-- | -- | --
name | str | Name of the command, defaults to the function name.
description | str | Description of the command.
aliases | List[str] | Alternative names for the command.

### Group
```py
@client.group(name="shop", description="Shop commands", aliases=["store"], invoke_without_command=True)
async def shop(ctx):
    await ctx.send("Shop group command")

@shop.command(name="purchase", description="Shop purchase", aliases=["buy"])
async def purchase_command(ctx):
    await ctx.send("Shop purchase command")
```
Turns a function into a command group, for organizing subcommands under a single parent command.
#### Parameters
Parameter | Type | Description
-- | -- | --
name | str | Name of the group, defaults to the function name.
description | str | Description of the group.
aliases | List[str] | Alternative names for the group.
invoke_without_command | bool | If true, the group callback runs when no subcommand is called. If false, only subcommands are called.
