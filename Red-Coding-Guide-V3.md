@ WIP
# Overview

This guide is not here to **teach you Python**. If you are serious about wanting to learn python I recommend looking at one of the following resources:

This guide should serve to help give quick **simple** answers to common questions and problems when writing cogs for Red Bot V3. These examples do not always provide the most efficient or fastest method for executing a particular task. Only use these examples as a baseline to build on and improve.

If there is something in this guide that you feel I could improve on or add please let me know.

# Table of Contents

- [Overview](#overview)
- [Table of Contents](#table-of-contents)
- [Vocabulary](#vocabulary)
- [How do you make the bot say something in a text channel?](#how-do-you-make-the-bot-say-something-in-a-text-channel-)
  * [Method 1](#method-1)
  * [Method 2](#method-2)
- [How do you make the bot whisper / DM / PM?](#how-do-you-make-the-bot-whisper---dm---pm-)
  * [Method 1](#method-1-1)
  * [Method 2](#method-2-1)
- [How do you make the bot send a file / show an image without a link?](#how-do-you-make-the-bot-send-a-file---show-an-image-without-a-link-)
- [How do I capture more than one word as an argument?](#how-do-i-capture-more-than-one-word-as-an-argument-)
- [How do I put my output in a code block?](#how-do-i-put-my-output-in-a-code-block-)
  * [Method 1](#method-1-2)
  * [Method 2](#method-2-2)
- [How do I make my output have colors?](#how-do-i-make-my-output-have-colors-)
  * [Method 1](#method-1-3)
  * [Method 2](#method-2-3)
- [How do I get a user's id or name?](#how-do-i-get-a-user-s-id-or-name-)
- [How do I return a user/member object from an ID?](#how-do-i-return-a-user-member-object-from-an-id-)
  * [Method 1](#method-1-4)
  * [Method 2](#method-2-4)
  * [Method 3](#method-3)
- [How do I edit a message or embed?](#how-do-i-edit-a-message-or-embed-)
- [How can I create an alias for my command?](#how-can-i-create-an-alias-for-my-command-)

# How do you make the bot say something in a text channel?
**API REFERENCE:** [Sending Messages](https://discordpy.readthedocs.io/en/rewrite/migrating.html#sending-messages)

This replaces the v2 methods of `bot.say` and `bot.send_message`    


## Method 1
```py
@commands.command()
async def test(self, ctx, *, message):
    await ctx.send(message)
```
## Method 2
```py
@commands.command()
async def test(self, ctx, *, message):
    """Sends a text message
    Using the channel object will send the message to a specific channel.
    In this example, we just use the channel obtained from the context.
    This will result in the channel object, being the same channel we issued the command.
    However, any valid channel object may be used to send a message.
    """
    channel = ctx.channel
    await channel.send(message)
```

# How do you make the bot whisper / DM / PM?
**API REFERENCE:** [Sending Messages](https://discordpy.readthedocs.io/en/rewrite/migrating.html#sending-messages)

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
**API REFERENCE:** [Sending Messages](https://discordpy.readthedocs.io/en/rewrite/migrating.html#sending-messages)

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
**API REFERENCE:** [Box Formatter](http://red-discordbot.readthedocs.io/en/v3-develop/framework_utils.html#redbot.core.utils.chat_formatting.box)  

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
**API REFERENCE:** [Box Formatter](http://red-discordbot.readthedocs.io/en/v3-develop/framework_utils.html#redbot.core.utils.chat_formatting.box)  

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