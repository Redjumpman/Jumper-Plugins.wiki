
@ WIP
# Overview

This guide is not here to **teach you Python**. If you are serious about wanting to learn python I recommend looking at one of the following resources:

This guide should serve to help give quick **simple** answers to common questions and problems when writing cogs for Red Bot V3. These examples do not always provide the most efficient or fastest method for executing a particular task. Only use these examples as a baseline to build on and improve.

If there is something in this guide that you feel I could improve on or add please let me know.

# Table of Contents

# Vocabulary

 - **Guild** - Reference to a server
 - **Member** - A user who belongs to a specific guild
 - **User** - A user who belongs to a any guild the bot is connected to.
 - **Bot** - The client
 - **DM** - Direct Message
 - **PM** - Private Message, just an alias for DM
 - **CTX** - Short for context, it is obtained when a command is used.
   Contains a ton of information like where the command was issued, how
   it was issued, who issued it, etc.
 - **Author** - Typically the person who used a command.
 - 

# How do you make the bot say something in a text channel?
**API Reference:** [Sending Messages](https://discordpy.readthedocs.io/en/rewrite/migrating.html#sending-messages)

This replaces the v2 methods of `bot.say` and `bot.send_message`    


## Method 1
```py
@commands.command()
async def test(self, ctx, *, message):
    await ctx.send(message)
```
## Method 2

Using the channel object will send the message to a specific channel. In this example, we just use the channel obtained from the context. This will result in the channel object, being the same channel we issued the command. However, any valid channel object may be used to send a message.

```py
@commands.command()
async def test(self, ctx, *, message):
    channel = ctx.channel
    await channel.send(message)
```

# How do you make the bot whisper / DM / PM?
**API Reference:** [Sending Messages](https://discordpy.readthedocs.io/en/rewrite/migrating.html#sending-messages)

This replaces the V2 method of `bot.whisper`  

## Method 1
```py
@commands.command()
async def test(self, ctx, *, message):
    author = ctx.author
    await author.send(message)
```
## Method 2
The example below demonstrates that, you only need to have a verified author object in order to
send a DM / PM. 
```py
import discord
@commands.command()
async def test(self, ctx, user: discord.Member, *, message):
    await user.send(message)
```

# How do you make the bot send a file / show an image without a link?
**API Reference:** [Sending Messages](https://discordpy.readthedocs.io/en/rewrite/migrating.html#sending-messages)

In the below example, you may also substitute `ctx` with a `channel` or `author` object.
```py
import discord
@commands.command()
async def cmd(self, ctx):
    await ctx.send(file=discord.File('file_path.png', 'filename.png'))
```    
You may also send multiple images by creating a list of of `discord.File`

```py
import discord
@commands.command()
async def cmd(self, ctx):
    my_files = [
    discord.File('file_path.png', 'filename.png'),
    discord.File('other_file_path.png, 'other_filename.png')
]
    await ctx.send('Images: 'files=my_files)
```

# How do I capture more than one word as an argument?

The `*` is a consume-all argument for a command. Without a leading `*`, the argument will fail to capture anything after a space.   

**NOTE:** When using `*` in junction with an argument such as `*, text` it needs to be your **last** set of arguments.     
```py
async def commandname(self, *, text) # text can be poop. I use text cause it makes sense. You don't have to make sense.
```

# How do I put my output in a code block?
**API Reference:** [Box Formatter](http://red-discordbot.readthedocs.io/en/v3-develop/framework_utils.html#redbot.core.utils.chat_formatting.box)  

Code blocks are created by enclosing your message with tripe back ticks,` ``` `. You can manually do it by placing back ticks in your messages, or you can import the `box` function from Red's chat formatting module.

## Method 1
```py
@commands.command()
async def test(self, ctx, *, message):
    msg = f'```{message}```'
    await ctx.send(msg)
```
## Method 2
```py
from redbot.core.utils.chat_formatting import box

@commands.command()
async def test(self, ctx, *, message):
    await ctx.send(box(message))
```

# How do I make my output have colors?
**API Reference:** [Box Formatter](http://red-discordbot.readthedocs.io/en/v3-develop/framework_utils.html#redbot.core.utils.chat_formatting.box)  

Coloring text from a code block is somewhat misleading, because it's actually [syntax highlighting](https://support.discordapp.com/hc/en-us/articles/210298617-Markdown-Text-101-Chat-Formatting-Bold-Italic-Underline-). Syntax highlighting is used to help programmers read code easier, so it highlights functions, classes, sometimes numbers. Different languages highlight different things. You can experiment to find which language works for you. The example below uses the programming language Ruby

## Method 1
```py
message = "```ruby\nRuby will Highlight words that are Capitalized.```"
await ctx.send(message)
```
## Method 2
```py
from redbot.core.utils.chat_formatting import box

message = "Ruby will Highlight words that are Capitalized."
await ctx.send(box(message, lang='ruby'))
```
# How do I get a user's id or name?
**API References:** [Member](https://discordpy.readthedocs.io/en/rewrite/api.html#member), [Context](https://discordpy.readthedocs.io/en/rewrite/ext/commands/api.html#discord.ext.commands.Context)

The `ctx` argument (or context) will allow you to access a bunch of meta data based on the activation (invocation) of the command. You can use `ctx` to very easily obtain an `id` or `name` of the person who used the command. If you wish to get the `id` or `name` from a different user, then consider using `discord.Member`. If the user name or mention provided is on your server/guild it will resolve as a member object.
```py
import discord
@commands.command()
async def test(self, ctx, member: discord.Member):
    author_name = ctx.author.name
    author_id = ctx.author.id
    member_name = member.name
    member_id = member.id
    await ctx.send(f'Author Name: {author_name}\nAuthor ID: {author_id}\nMember Name: '
                   f'{member_name}\nMember ID: {member_id}')
```
# How do I return a user/member object from an ID?

**API References:** [Discord Get Utility](https://discordpy.readthedocs.io/en/rewrite/api.html#discord.utils.get), [Discord Find Utility](https://discordpy.readthedocs.io/en/rewrite/api.html#discord.utils.find), [Bot](https://discordpy.readthedocs.io/en/rewrite/api.html#discord.Client.get_user)

Returning a `user` or `member` object from and `id` can be accomplished quite easily with the built-in discord utility functions. I recommend using those functions first, but I included an additional method using `bot`.

## Method 1

If `discord.utils.get` does not find anything, it will return `None`. So you should always handle cases where this might occur. Note that, you may be providing a valid id, but that user is no longer a member of that server (guild). 

```py
import discord
@commands.command()
async def test(self, ctx, member_id: int):
    member = discord.utils.get(ctx.guild.members, id=member_id)
    if member:
        await ctx.send(f'{member.name} was found.')
    else:
        await ctx.send(f'No member on the server match the id: {member_id}.')
```
## Method 2

Using `discord.utils.find` allows you to provide a custom predicate to filter the results. It will return the first item matched, or `None` if nothing is found. This is really useful if you have a lot of custom conditions. However, in the example below I only demonstrate looking for an `id`

```py
import discord
@commands.command()
async def test(self, ctx, member_id: int):
    member = discord.utils.find(lambda m: m.id == member_id, ctx.guild.members)
    if member:
        await ctx.send(f'{member.name} was found.')
    else:
        await ctx.send(f'No member on the server match the id: {member_id}.')
```
## Method 3

If for some reason you find yourself unable to use one of the above discord utility functions, you can also use an instance of the `bot`, either via `ctx` or through passing `bot` directly to your cog.  In the example below I simply use the context version.

```py
@commands.command()
async def cmd(self, ctx, member_id: int):
    member = ctx.bot.get_user(member_id)  # Use self.bot.get_user if you have access
    if member:
        await ctx.send(f'{member.name} was found.')
    else:
        await ctx.send(f'No member on the server match the id: {member_id}.')
```
# How do I edit a message or embed?
**API Reference:** [Edit](https://discordpy.readthedocs.io/en/rewrite/api.html#discord.Message.edit)

This will **attempt** to edit a message or an embed. If the message was deleted before it could be edited it will raise an `HTTPException`. Use a `try-except` block in instances where the message could be deleted before an edit can be made. The following example uses an `asynchronous sleep` only to demonstrate that the message was edited five seconds later. This part of the code is not required. 

```py
import asyncio
@commands.command() 
async  def  cmd(self, ctx):
    message = await ctx.send("Hello World")
    await asyncio.sleep(5)
    await message.edit("Goodbye World")
```
# How can I create an alias for my command?
**API Reference:** [Command Aliases](https://discordpy.readthedocs.io/en/rewrite/ext/commands/api.html?highlight=aliases#discord.ext.commands.Command.aliases)

Names and aliases are a great way to add clarity to a command, create a shortcut, or circumvent a built-in programming construct. For example `list` is a reserved keyword in Python. However, it may be convenient to have a command named list. The following example demonstrates this and adds some aliases as well.

**NOTE:** Aliases share the same namespace as other commands. Do not create an aliases name that may conflict with the name of another command.

```py
@commands.command(name="list", aliases=['ls', 'data', 'total'])
async def _list(self, ctx):
    await ctx.send("I can be called with `list`, `ls`, `data` and `total`.")
```
# How can I send a message over 2000 characters?
**API REFERENCE:** [Pagify](https://red-discordbot.readthedocs.io/en/v3-develop/framework_utils.html?highlight=checks#redbot.core.utils.chat_formatting.pagify)

Trying to send a message that is over 2000 characters in length will result in a `HTTPException` error to be raised. In order to circumvent this restriction, you must split the message into chunks that do not exceed the limit. Red provides a utility called `pagify` to make this easy for you.

```py
from redbot.core.utils.chat_formatting import pagify
@commands.command()
async def cmd(self, ctx):
    # The length of msg will be 2500 characters
    msg = 'I am over 2000 characters' * 100
    for page in pagify(msg):
        await ctx.send(page)
```
# How can I send multiple messages interactively?
**API Reference:** [Interactive Messages](https://red-discordbot.readthedocs.io/en/v3-develop/framework_commands.html?highlight=interactive#redbot.core.commands.Context.send_interactive)

Red provides a great utility in `ctx` that allows the user to control the flow of messages that are over 2000 characters. While the `pagify` utility can be great on it's own, the `send_interactive`will allow the user to control the flow.

```py
from redbot.core.utils.chat_formatting import pagify
@commands.command()
async def cmd(self, ctx):
    # The length of msg will be 2500 characters
    msg = 'I am over 2000 characters' * 100
    await ctx.send_interactive(pagify(msg))
```