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

When using another cog for "integration" you are essentially calling the functions that were defined in that cog and executing them. This ensures you do not alter or corrupt anything if the cog changes. I use economy as an example here, because it will be the most common that is integrated with cogs. For a full list of economy bank functions check the code here


### How do I make a command usable by Owner/Admin/Mod

`Python`
`from .utils import checks`

`@commands.command()`
`@checks.admin_or_permissions(manage_server=True) # You can pass different arguments for the check`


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
