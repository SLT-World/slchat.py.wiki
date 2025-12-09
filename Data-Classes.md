This page lists the data container classes.

## Embed
`slchat.Embed` is a data container for creating rich message embeds.
```py
class slchat.Embed(*, embed_type="default", title=None, description=None, color=None)
```

#### Attributes 
Attribute | Type | Description
-- | -- | --
embed_type | str | Type of embed (options: `default`, `error`, `warn`, `info`, `success`, `note`, `clean`).
icon | str | Icon displayed in the embed header.
color | str | Color of the embed. Accepts hex codes and color names.
title | str | Title of the embed.
description | str | Description of the embed.
footer | str | Footer of the embed.
avatar | str | URL for an avatar.
attachment | str | URL for an attachment.
attachment_spoiler | bool | Whether the attachment is marked as a spoiler.
fields | List[dict] | List of fields in the embed. Each field can have a name, value, and display options.

#### Methods 
Attribute  | Description
-- | --
set_type(embed_type) | Sets the embed type.
set_icon(icon) | Sets the embed header icon.
set_color(color) | Sets the embed color.
set_title(text) | Sets the embed title.
set_description(text) | Sets the embed description.
set_footer(text) | Sets the embed footer.
set_avatar(url) | Sets the embed avatar URL.
set_attachment(url, spoiler=False) | Sets the embed attachment URL.
add_field(name, value, inline=False, color=None, icon=None) | Adds a field to the embed. `inline` controls whether the field displays inline. `color` and `icon` are not yet supported.
build() | Returns the generated embed markdown.

#### Example
```py
@client.command()
async def embed(ctx):
    embed = slchat.Embed(title="Hello World", description="This is the description.", color="#0092ff")
    embed.set_footer("This is the footer.")
    embed.add_field("Field 1", "Foo", inline=True)
    embed.add_field("Field 2", "Bar", inline=True)
    embed.add_field("Field 3", "Value")
    await ctx.send(embed=embed)
```