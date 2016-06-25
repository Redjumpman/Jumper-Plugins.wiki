# Coding FAQ Guide

The purpose of this guide is not to teach you python, but to help you better understand how red interacts with the python discord API wrapper, and to answer common questions. If you have something you think I should add to this guide, let me know.

### How do you make the bot say something in chat?

`await self.bot.say(message)`

### How do you make the bot whisper / DM / PM ?

**Method 1**  
  
```Python
@commands.command()
async def commandname(self, ctx, user: Discord.member):  # You need to pass ctx as an argument
    await self.bot.whisper(message)
```  

**Method 2** (Whispering a different user)

```Python
@commands.command() #Here we are getting the member object
async def commandname(self, ctx, user: Discord.member):
    await self.bot.send_message(user, message)
```

### How do you make the bot send a file / show an image without a link  

```Python
image = "data/cogfolder/imagename.png # can use other extensions
@commands.command()
async def commandname(self, ctx):
    channel = ctx.message.channel
    await self.bot.send_file(channel, image)
```

### How do I make a command useable in a PM/DM/Whisper?

```Python
@commands.command(no_pm=True)  # Default is True, and you can just omit it from the arguments as well.
```

### How do I integrate my cog with another cog?

```Python
@commands.command()
async def commandname(self, ctx):
    user = ctx.message.author # Member object of command issuer, required argument in the economy function.
bank = self.bot.get_cog("Economy").bank # we use .bank at the end to specify we want to use the bank class
bank.withdraw_credits(user, credits) # This function requires two arguments: Member object, and an integer/float
```

When using another cog for "integration" you are essentially calling the functions that were defined in that cog and executing them. This ensures you do not alter or corrupt anything if the cog changes. I use economy as an example here, because it will be the most common that is integrated with cogs. For a full list of economy bank functions check the code [here](https://github.com/Twentysix26/Red-DiscordBot/blob/develop/cogs/economy.py)


### How do I make a command usable by Owner/Admin/Mod

```Python
from .utils import checks

@commands.command()
@checks.admin_or_permissions(manage_server=True) # This under a command will require a user to have those permissions
```

For mods use `@checks.mod_or_permissions(manage_messages=True)`  
for owners use `@checks.is_owner()  
In server settings on your discord server, look in Roles.  
You will see on the right: "GENERAL PERMISSIONS"  
These can be used to pass in place of manage_server or manage_messages  
**Example: **
 
```Python
@checks.mod_or_permissions(kick_members=True)
```

### How do I make a group command / make commands start with the same 'pre-command'

**Method 1**

```Python
@commands.group(name="example", pass_context=True)
    async def _example(self, ctx):
        """Tell users what your group command is all about here"""
        if ctx.invoked_subcommand is None:
            await send_cmd_help(ctx)

@_example.command()
async def poop(self, ctx):
    # Put what your command does here
    # This command executes as !example poop
```

**Method 2**

```Python
@commands.group(pass_context=True)
    async def example2(self, ctx):
        """Example2 group command is all about stuff"""

        if ctx.invoked_subcommand is None:
            await send_cmd_help(ctx)

@example2.command(name="poop", pass_context=False)
async def _poop_example2(self):
 # Put what your command does here
 # This command executes as !example2 poop
```

### How do I capture more than one word as an argument?

```Python
async def commandname(self, *, text) # text can be poop. I use text cause it makes sense. You don't have to make sense.
```

### How do I make a command have different names / How do I make a command have an alias(es)?

```Python
@command.commands(name="poop", aliases=["poo", "number2", "duty"]) # these aliases cant be used as other command names
```
### How do I make sure someone has my library requirement installed?

_Example using BeautifulSoup4_
```Python 
try:   # check if BeautifulSoup4 is installed
    from bs4 import BeautifulSoup
    soupAvailable = True # This is like using a flag or a switch that we use later
except:
    soupAvailable = False

# at the very bottom in your setup...

def setup(bot):
    if soupAvailable: # This is our "switch" when it is on (meaning they have bs4 installed) it will try to load.
        n = Pokedex(bot)
        bot.add_cog(n)
    else:
        raise RuntimeError("You need to run 'pip3 install beautifulsoup4'") # This should be the instructions they need.
```

### How do I make my output in a code block?

```Python
message = "```Hello World```"
await self.bot.say(message)

# OR when you are going to cram a bunch of other stuff in there

message = "```"
message += "Hello World"
message += "```"
await self.bot.say(message)
```

### How do I make my output have colors?

_This is kind of misleading, because the colors are from syntax highlighting._
_Syntax highlighting is used to help programmers read code easier, so it highlights functions, classes, sometimes numbers_
_Different languages highlight different things. You can experiment to find which works for you._
_The example below uses the programming language Ruby_

```Python
message = "```Ruby" + "\n"   # \n is a line break, and forces the following text to go to the next line
message += "Ruby will Highlight words that are Capitalized"
message += "```"
await self.bot.say(message)
```

### How do I save information / How do I use fileIO / How do I use JSON

_JSON is a file type which allows you to store key, value pairs and can be deeply nested._
_Using fileIO you can read and write to these files. This is extremely useful when you have dynamic data. You should always inform the user that your cog will create one of these files. Here is an example of a dictionary created from my cog Russian Roulette:_

```JSON
{
    "Config" : {
        "Min Bet" : 50
    },
    "Players" : {},
    "System" : {
        "Active" : false,
        "Player Count" : 0,
        "Pot" : 0,
        "Roulette Initial" : false,
        "Start Bet" : 0
    }
}
```

There are a lot of steps to this process, but here are the minimum you would need:
(note everything should go under you main class)

```Python
import os # This is required because you will be creating folders/files
from .utils.dataIO import fileIO  # This is pulled from Twentysix26's utils

def __init__(self, bot):
        self.bot = bot
        self.rrgame = fileIO("data/cogfolder/filename.json", "load")

# all your commands and code
# would be the meat in this sandwich
# Right here

def check_folders(): # This is how you make your folder that will hold your data for your cog
    if not os.path.exists("data/cogfolder"): # Checks if it exists first, if it does then nothing executes
        print("Creating data/cogfolder folder...")  # You can put what you want here. Prints in console for the user
        os.makedirs("data/roulette") # This makes the directory


def check_files(): # This is how you check if your file exists and let's you create it
    system = {"System": {"Pot": 0,            # system is only used when you want your JSON to have a default structure
                         "Active": False,
                         "Start Bet": 0,
                         "Roulette Initial": False,
                         "Player Count": 0},
              "Players": {},
              "Config": {"Min Bet": 50}}

    f = "data/cogfolder/filename.json" # f is the path to the file
    if not fileIO(f, "check"): # Checks if the path to th file exists
        print("Creating default filename.json...") # Prints in console to let the user know we are making this file
        fileIO(f, "save", system) # If you didn't use system you could type fileIO(f, "save", {})


def setup(bot):
    check_folders() # runs the folder check on setup that way it exists before running the cog
    check_files() # runs the check files function to make sure the files you have exists
    n = Russianroulette(bot)
    bot.add_cog(n)
```

### How do I get a user's id / name

_see more on this_ [here](https://twentysix26.github.io/Red-Docs/red_guide_command_args/)

```Python
@commands.command()
async def mycommand(self, ctx, user: Discord.member):
    author = ctx.message.author
    author.id # This is your user id number
    user.id # This is the discord member's id
    author.name # this is the user's id
    user.name # This is the discord member's name
```

### How do I use variables in my strings  / How do I use formatted string literals

```Python
color = "Red"
animal = "Tiger"
output = "I have a {} shirt, with a huge {} on the back".format(color, animal)
await self.bot.say(output)
```

### How do I make my code 'non-blocking' ?

_Something that is 'blocking' means that the bot will stop functioning until it completes that task._
_Two good examples are requests and time.sleep(). If you use time.sleep(5) to wait for 5 seconds, the bot_
_will be unable to perform other tasks while it is waiting. instead use this:_

```Python
import asyncio

await asyncio.sleep(5) # forces only the code for the command to yield until it is finished executing
``` 

_In place of requests use aiohttp_

### How do I return a member object from a user id?

```Python

@commands.command
async def mycommand(self, ctx):
    server = ctx.message.server
    user = ctx.message.author
    member_object = server.get_member(user.id)
```

### How do I PM/DM/Whisper everyone with a certain role?

```Python
@commands.command()
async def mycommand(self, ctx):
    names = self.role_check("Role Name", ctx) # call the function we made below to search for a role such as "Admin"
    destinations = [m for m in ctx.message.server.members if m.name in names] # list comprehension to get member object
    for destination in destinations: # Loop through our list of objects, to send a message one by one
        await self.bot.send_message(destination, message)

def role_check(self, role, ctx):
    return [m.name for m in ctx.message.server.members if role.lower() in [str(r).lower() for r in m.roles] and
            str(m.status) != 'offline']
```
