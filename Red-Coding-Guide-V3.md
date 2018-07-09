
@ WIP
# Overview

This guide is not here to **teach you Python**. If you are serious about wanting to learn Python for writing your own cogs, I highly recommend the following resources:

- [Learning Python](#learning-python)
- [Migration Guides](#migration-guides)
- [API References](#api-references)

This guide should serve to help give quick, **simple** answers to common questions and problems when writing cogs for Red Bot V3. These examples do not always provide the most efficient or fastest method for executing a particular task. Only use these examples as a baseline to build on and improve.

If there is something in this guide that you feel I could improve on or add please let me know.

# Table of Contents

- [Overview](#overview)
- [Table of Contents](#table-of-contents)
- [Vocabulary](#vocabulary)
- [How do you make the bot say something in a text channel?](#how-do-you-make-the-bot-say-something-in-a-text-channel)
  * [Method 1](#method-1)
  * [Method 2](#method-2)
- [How do you make the bot whisper / DM / PM?](#how-do-you-make-the-bot-whisper---dm---pm)
  * [Method 1](#method-1-1)
  * [Method 2](#method-2-1)
- [How do you make the bot send a file / show an image without a link?](#how-do-you-make-the-bot-send-a-file---show-an-image-without-a-link)
- [How do I capture more than one word as an argument?](#how-do-i-capture-more-than-one-word-as-an-argument)
- [How do I put my output in a code block?](#how-do-i-put-my-output-in-a-code-block)
  * [Method 1](#method-1-2)
  * [Method 2](#method-2-2)
- [How do I make my output have colors?](#how-do-i-make-my-output-have-colors)
  * [Method 1](#method-1-3)
  * [Method 2](#method-2-3)
- [How do I get a user's id or name?](#how-do-i-get-a-user-s-id-or-name)
- [How do I return a user/member object from an ID?](#how-do-i-return-a-user-member-object-from-an-id)
  * [Method 1](#method-1-4)
  * [Method 2](#method-2-4)
  * [Method 3](#method-3)
- [How do I edit a message or embed?](#how-do-i-edit-a-message-or-embed)
- [How can I create an alias for my command?](#how-can-i-create-an-alias-for-my-command)
- [How can I send a message over 2000 characters?](#how-can-i-send-a-message-over-2000-characters)
- [How can I send multiple messages interactively?](#how-can-i-send-multiple-messages-interactively)
- [How can I send a message as an embed?](#how-can-i-send-a-message-as-an-embed)
  * [Method 1](#method-1-5)
  * [Method 2](#method-2-5)
- [How can I make a reaction menu?](#how-can-i-make-a-reaction-menu)
  * [Example One](#example-one)
  * [Example Two](#example-two)
- [How do I get the date a user joined my server / created their account?](#how-do-i-get-the-date-a-user-joined-my-server---created-their-account)
  * [Example](#example)
- [How do I limit a command to only Owner/Admins/Mods?](#how-do-i-limit-a-command-to-only-owner-admins-mods)
- [How do you limit a command to be usable only in the server?](#how-do-you-limit-a-command-to-be-usable-only-in-the-server)
- [How can I make my cog integrate with Economy?](#how-can-i-make-my-cog-integrate-with-economy)
    + [Example](#example-1)
- [How do I add cooldowns to my commands?](#how-do-i-add-cooldowns-to-my-commands)
    + [Example:](#example-2)
- [How can I see who has reacted to a message?](#how-can-i-see-who-has-reacted-to-a-message)
    + [Example](#example-3)
- [How do I add logging to my cog?](#how-do-i-add-logging-to-my-cog)
- [How can I trigger an action when a certain message happens?](#how-can-i-trigger-an-action-when-a-certain-message-happens)
- [How can I trigger an action when a user joins a server?](#how-can-i-trigger-an-action-when-a-user-joins-a-server)
- [How can I load/save data from my cog?](#how-can-i-load-save-data-from-my-cog)
- [How can I run a continuous process when my cog is loaded?](#how-can-i-run-a-continuous-process-when-my-cog-is-loaded)
- [How can I bundle data with my cog?](#how-can-i-bundle-data-with-my-cog)
- [How do I make it so my cog can support multiple languages?](#how-do-i-make-it-so-my-cog-can-support-multiple-languages)
- [Resources](#resources)
    + [Learning Python](#learning-python)
    + [API References](#api-references)
    + [Migration Guides](#migration-guides)
	
# Vocabulary

 - **Guild** - Reference to a server
 - **Member** - A user who belongs to a specific guild
 - **User** - A user who belongs to a any guild the bot is connected to.
 - **Bot** - The client
 - **DM** - Direct Message
 - **PM** - Private Message, just an alias for DM
 - **Ctx** - Short for context, it is obtained when a command is used.
   Contains a ton of information like where the command was issued, how
   it was issued, who issued it, etc.
 - **Author** - Typically the person who used a command.
 - **Id** - A unique identifier for a user, guild, channel, etc
 - **Cog** - Synonym for a plugin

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
    await ctx.send('Images:', files=my_files)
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
# How can I send a message as an embed?

**API References:** [Embed](https://discordpy.readthedocs.io/en/rewrite/api.html?#embed), [Red Embed Utility](https://red-discordbot.readthedocs.io/en/v3-develop/framework_commands.html?highlight=interactive#redbot.core.commands.Context.maybe_send_embed)

Sending an `embedded` message requires you to either directly build it from scratching using `discord.Embed` class, or using the red utility bundled with `ctx`. Choosing which one you want to use, will depend on how complex you want the output to be. Use the red utility, `ctx.maybe_send_embed` for text without any fields, otherwise use `discord.Embed` for adding additional fields.

**NOTE:** The bot will raise a `Forbidden` error if it does not have the proper permissions to send and embedded message. You only need to worry about this if you build the embed with `discord.Embed`. Also remember that sending an embed is still subject similar conditions as normal messages and will raise an `HTTPException` if it is too long.

## Method 1
This command will attempt to output the text as an embed, but will fallback to a simple text output if the bot does not have the required permissions.
```py
@commands.command()
async def cmd(self, ctx):
    text = "Hello World"
    await ctx.maybe_send_embed(simple_text)
```

## Method 2
This builds an embed with custom fields. Remember to check that the bot has sufficient permissions to send this type of output or it will raise a `Forbidden`error message. Check out the API reference for a full list of attributes.
```py
import discord
@commands.command()
async def cmd(self, ctx):
    embed = discord.Embed(color=0xEE2222, title='New Embed')
    embed.add_field(name='title 1', value='value 1')
    embed.add_field(name='title 2', value='value 2')
    embed.set_footer(text='I am the footer!')   
    await ctx.send(embed=embed)
```

# How can I make a reaction menu?
**API References:** [Red Menu Utility](https://red-discordbot.readthedocs.io/en/v3-develop/framework_utils.html#module-redbot.core.utils.menus), [Pagify](https://red-discordbot.readthedocs.io/en/v3-develop/framework_utils.html#redbot.core.utils.chat_formatting.pagify)

This utility allows you to make a "menu" system using reactions. You can use the pre-built default controls for simple bidirectional paging and exiting, or you can map your own behavior to each reaction. You can either use a list of strings or embeds, but they most all be the same type. Consider using the `Pagify` utility for splitting up strings.

**NOTE:** The menu system is subject to the same restrictions as normal and embedded messages. Exceeding the maximum character limit will result in an `HTTPException` being raised, and having insufficient permissions could result in either a `Permission` or `Forbidden` error. 

## Example One
This example shows how you can use the menu system with a list of strings.
```py
from redbot.core.utils.menus import menu, DEFAULT_CONTROLS
@commands.command()
async def cmd(self, ctx):
    pages = ["page 1", "page 2", "page 3"]  # or use pagify to split a long string.
    await menu(ctx, pages, DEFAULT_CONTROLS)
```

## Example Two
In this example a list of embeds is supplied to the menu. For brevity, the below example just creates 3 embeds using a simple for loop. Remember, that the bot will require sufficient permissions to output an embed.
```py
import discord
from redbot.core.utils.menus import menu, DEFAULT_CONTROLS
@commands.command()
async def cmd(self, ctx):
    embeds = []
    for x in map(str, range(1, 4)):
        embed = discord.Embed(color=0xEE2222, title=f"Page {x}")
        embeds.append(embed)
    await menu(ctx, embeds, DEFAULT_CONTROLS)
```

# How do I get the date a user joined my server / created their account?
**API References:** [Joined Date](https://discordpy.readthedocs.io/en/rewrite/api.html#discord.Member.joined_at), [Creation Date](https://discordpy.readthedocs.io/en/rewrite/api.html#discord.Member.created_at), [Datetime](https://docs.python.org/3.6/library/datetime.html), [String Format Time](https://docs.python.org/3.6/library/datetime.html#strftime-and-strptime-behavior)

To obtain the date a `member` joined a server, use the `joined_at` method. This will return a Python `Datetime` object. You can also obtain the date a `user` or `member` created this discord account with the `created_at` method. In order to format the datetime object into something human readable, you will need to use the `strftime` method. Use the API reference above to view additional inputs for expressing the datetime object.

**NOTE:** A `user` object will not have a `joined_at` method. This is reserved for `member` objects because they are associated with a guild (server). However, bot `member` and `user` objects have the `created_at` method.

## Example
The following example shows both the date a member's account was created and when they joined a server.

```py
import discord
@commands.command()
async def cmd(self, ctx, member: discord.Member):
    joined = member.joined_at.strftime("%d %b %Y %H:%M")
    created = member.created_at.strftime("%d %b %Y %H:%M")
    msg = (f'Join date for {member.name}: {joined}\n'
           f'Account created on: {created}')
    await ctx.send(msg)
```

# How do I limit a command to only Owner/Admins/Mods?
**API Reference:** [Permissions Cog](https://red-discordbot.readthedocs.io/en/v3-develop/cog_permissions.html), [Red Checks Utility](https://github.com/Cog-Creators/Red-DiscordBot/blob/V3/develop/redbot/core/checks.py)


# How do you limit a command to be usable only in the server?
**API Reference:** [Guild Only](https://discordpy.readthedocs.io/en/rewrite/ext/commands/api.html#discord.ext.commands.guild_only)

Discord py has a really easy check for this that comes built-in with `commands`. 

```py
@commands.command()
@commands.guild_only()
async def cmd(self, ctx):
    await ctx.send("I can only be used in a guild!")
```

# How can I make my cog integrate with Economy?
**API Reference:** [Bank](https://red-discordbot.readthedocs.io/en/v3-develop/framework_bank.html)

The Economy functionality has been conveniently moved to a `bank` module that will allows for easy importing. Previous version of Red Bot required you to use `bot.get_cog('Economy')` and that has been deprecated.

## Example
In this example, we simple check the balance of the `author` and send a message based on the amount.
```py
from redbot.core import bank
@commands.command()
async def cmd(self, ctx):
    balance = await bank.get_balance(ctx.author)
    if balance > 1000:
        await ctx.send("You are rich!")
    else:
        await ctx.send("Looks like you are running low on funds.")
```

# How do I add cooldowns to my commands?
**API Reference:** [Command Cooldowns](https://discordpy.readthedocs.io/en/rewrite/ext/commands/api.html?#discord.ext.commands.cooldown)

Discord py comes with a built-in decorator to allow for easy to use cooldowns for a command. You can set it to a global, user, channel, or per guild basis. It takes three arguments:

- Rate - The amount of times the command can be used before the cooldown is triggered.
- Per - How long the cooldown will last once it is triggered
- Type - Who the cool down will affect.

You may setup your own custom cool downs by recording when a command was used and checking the difference each time it is used again, but this guide does not cover such cases.

**NOTE:** Reloading your cog, shutting/restarting the bot, or a unexpected exit of the bot, will **reset** all cooldowns. 

## Example:
The following example shows two commands each with a different type of cooldown.  The first command can only be used once by a user, before triggering a thirty second cooldown. Only the user who used the command will have this cooldown.

The second command can only be used five times before triggering a two minute cooldown. During the cooldown period **no one** on the server can use the command.
```py
@commands.command()
@commands.cooldown(rate=1, per=30, type=BucketType.user)
async def cmd1(self, ctx):
    await ctx.send("I can only be used once every 30 seconds, per user")

@commands.command()
@commands.cooldown(rate=5, per=120, type=BucketType.guild)
async def cmd2(self, ctx):
    await ctx.send("I can only  be used five times, per guild, every 2 minutes.")
```

# How can I see who has reacted to a message?
**API References:** [Reactions](https://discordpy.readthedocs.io/en/rewrite/api.html#reaction), [Message](https://discordpy.readthedocs.io/en/rewrite/api.html#message), [Filter](https://docs.python.org/3.6/library/functions.html#filter), [Next](https://docs.python.org/3.6/library/functions.html#next), [Lambda](https://docs.python.org/3.6/tutorial/controlflow.html?#lambda-expressions), [AsyncIterator](https://discordpy.readthedocs.io/en/rewrite/api.html#discord.AsyncIterator), [Channel](https://discordpy.readthedocs.io/en/rewrite/api.html#discord.TextChannel.get_message), [Discord Developer Mode](https://support.discordapp.com/hc/en-us/articles/206346498-Where-can-I-find-my-User-Server-Message-ID-)

In order to get the reactions for a particular message, you will need the `message object`. You will most likely need to convert a `message id` into the message object. **The following example assumes you do not have the id stored somewhere**, and thus allows you to input the message id . To convert a message id into a message object you **must** have the `channel object` that the message belongs to.

 To see the id of a message, you will need to turn on `developer mode` inside of discord. Now find the message with reactions you wanted. Next, click on the three vertical dots. Then, select `copy id`. Now you have the message id needed for the command!

The `message.reactions` method will return an `AsyncIterator`. You will need to iterate over this using `async for` or `flatten` it to a list. In the example below, I simply flatten it into a list of users.

## Example
In this example, we are going to filter out all reactions to the message, except for the 👍 emoji.  This code assumes your message has been reacted to by at least one 👍.  You will also need to specify the channel the message was sent in.
```py
import discord
@commands.command()
async def cmd(self, ctx, channel: discord.TextChannel, msgid: int):
    message = channel.get_message(msgid)
    try:
	    reaction = next(filter(lambda x: x.emoji == '\U0001F44D', msg.reactions), None)
	except AttributeError:
	    return await ctx.send("The message id provided is either invalid, "
	                          "or is not from that  channel.")
	users = await reaction.users().flatten()
    fmt = ', '.join(users)
    # This will break if it's over 2k characters!
    await ctx.send(f'The following users reacted with 👍\n{fmt}.')
```

# How do I add logging to my cog?
**API Reference:**

# How can I trigger an action when a certain message happens?
**API Reference:**

# How can I trigger an action when a user joins a server?
**API Reference:**

# How can I load/save data from my cog?
**API Reference:** [Config](), [JSON](), [MongoDB]()


# How can I run a continuous process when my cog is loaded?
**API Reference:**

# How can I bundle data with my cog?
**API Reference:**

# How do I make it so my cog can support multiple languages?
**API Reference:** [Red Internationalization Framework](https://red-discordbot.readthedocs.io/en/v3-develop/framework_i18n.html), [Pygettext](https://docs.python.org/3.6/library/gettext.html?highlight=pygettext#internationalizing-your-programs-and-modules)

# Resources

### Learning Python
[Automate the Boring Stuff](https://automatetheboringstuff.com/)  
[Learn Python the Hard Way](https://learnpythonthehardway.org/book/)  
[Python Tutorial](https://docs.python.org/3.6/tutorial/index.html)  
[Python Documentation](https://docs.python.org/3.6/)  
### API References
[Discord API](https://discordapp.com/developers/docs/intro)  
[Discordpy](http://discordpy.readthedocs.io/en/rewrite/api.html)  
[Red V3](http://red-discordbot.readthedocs.io/en/v3-develop/index.html)  
[Aiohttp](https://aiohttp.readthedocs.io/en/stable/)  

### Migration Guides
[Discordpy Rewrite Migration Guide](http://discordpy.readthedocs.io/en/rewrite/api.html)  
[Red V3 Cog Migration Guide](https://red-discordbot.readthedocs.io/en/v3-develop/guide_migration.html)  