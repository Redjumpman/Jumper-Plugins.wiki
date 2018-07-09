@ WIP

# Shop Plugin Wiki for Red V3
This cog was created exclusively for the Red-DiscordBot project. For installation instructions go to my main github repository for more information.

# Table of Contents

# Major Changes

* A menu can now be used to buy items, check your inventory, and review the pending list.
* Direct purchasing is available if you know your shop and order.
* Multiple shops can be added with their own item lists.
* A role can be assigned to a shop to restrict access.
* Items now have one of 4 types: basic, random, role, and auto.
* Random items can be added to a shop to give a random item weighted on cost.
* Removed manual and automatic modes. This is handled through item types now.
* Removed the buyrole cog dependency from Refactored Cogs.
* Multiple items of the same name can be pending from the same user.
* Added a restock command to restock all items in a particular shop by a set amount.
* Added a bulkadd command to add multiple items to multiple shops via text or csv.
* Users are now sent an alert when their item is cleared from the pending list.
* The alert role is now mentioned instead of whispering everyone with that role.
* Auto items cannot be infinite.

# Patch Notes

# Command List

**Special**  
The inventory command does not require a `shop` or `setshop` prefix.

| Name      | Command        | Description                    |
|-----------|----------------|--------------------------------|
| Inventory | `[p]inventory` | Displays your purchased items. |

**Shop Commands**

| Name            | Command                                        | Description                                         |
|-----------------|------------------------------------------------|-----------------------------------------------------|
| Bulk Add        | `[p]shop bulkadd <style> <entry>`              | Adds multiple items and shops.                      |
| Buy             | `[p]shop buy [purchase...]`                    | Shop menu appears with no purchase order.           |
| Clear Inventory | `[p]shop clearinv <user>`                      | Completely clears a user's inventory.               |
| Give            | `[p]shop give <user> <quantity> [shopitem...]` | Gives a user an item.                               |
| Item            | `[p]shop item <action>`                        | Creates, Deletes, and Edits items.                  |
| Manager         | `[p]shop manager <action>`                     | Creates edits, or deletes a shop.                   |
| Pending         | `[p]shop pending`                              | Displays the pending menu.                          |
| Redeem          | `[p]shop redeem <item>`                        | Redeems an item in your inventory.                  |
| Restock         | `[p]shop restock <amount> <shop_name>`         | Restocks all items in a shop by a specified amount. |
| Trade           | `[p]shop trade <user> <quantity> <item>`       | Attempts to trade an item with another user.        |
| Trade Toggle    | `[p]shop tradetoggle`                          | Disables or enables trading with you.               |
| Version         | `[p]shop version`                              | Shows the current Shop version.                     |
| Wipe            | `[p]shop wipe`                                 | Wipes all shop cog data.                            |

**Set Shop Commands**

| Name       | Command                       | Description                                  |
|------------|-------------------------------|----------------------------------------------|
| Alert Role | `[p]setshop alertrole <role>` |  Sets the role that will receive alerts.     |
| Alerts     | `[p]setshop alerts`           | Toggles alerts when users redeem items.      |
| Mode       | `[p]setshop mode`             | Toggles Shop between global and local modes. |
| Toggle     | `[p]setshop toggle`           | Closes/opens all shops.                      |

# User Commands

## Buy
**Command**  
`[p]shop buy [purchase]`

**Description**  
Allows the user to purchase an item from the shop. If the purchase argument is empty then the shop menu will be displayed. If you do not wish to use the menu, and want to purchase an item directly, please refer to the examples below. You can only purchase 1 random item at a time.

**Menu Example:**  
[![Menu System](https://i.imgur.com/r8HfKz1.png)](https://streamable.com/ks3t0)

**Direct Purchase Examples:**  
`[p]shop buy "Secret Shop" oil`  
`[p]shop buy Junkyard tire`  
`[p]shop buy "Holy Temple" "Healing Potion"`  

## Inventory
**Command**  
`[p]inventory`

**Description**  
Displays a menu of all of your items. Upon selecting an item, you will be prompted to weather or not you wish to redeem that item. For redeem items more quickly when you know the name, please refer to the [redeem](#redeem) command.

## Redeem
**Command**  
`[p]shop redeem <item>`

**Description**  
Redeems an item in your inventory. This command is a shortcut from selecting an item using the inventory menu. You can redeem multiple items. When your item has been removed from the pending list, you will be sent an alert from the bot.
Only basic type items can be redeemed. A role item will automatically grant the user a role, assuming it is available on the server.

## Trade
**Command**  

**Description**  

## Trade Toggle
**Command**  
`[p]shop tradetoggle`

**Description**  
Blocks other users from trying to trade with you. If a user tries to trade with someone who is blocked, they will still have the trading cooldown triggered.

## Version
**Command**  
`[p]shop version`

**Description**  
Displays the currently installed version of shop.

# Admin Commands

## Alert Role
**Command**  
`[p]setshop alertrole <role>`

**Description**  
The role that is mentioned whenever a user redeems an item. If the shop is set to global, then only the owner
will be notified via DM. To turn off alerts, refer to the [alerts](#alerts) command.

## Alerts
**Command**  
`[p]setshop alerts`

**Description**  
Toggles alerts on/off. When alerts are on, and a role is set, that role will be pinged each time a user redeems an item. If the shop is set to global, then only the bot owner will be sent an alert.

## Mode 
**Command**  
`[p]setshop mode`

**Description** 
Changes the shop between local and global modes. Changing modes will result in a complete wipe of all of shop's data. While in global mode all admin level commands can only be used by the bot owner or co owners. In local mode, admin level commands are delegated on a per server basis.  

## Toggle 
**Command**  
`[p]setshop toggle`

**Description** 
This will close all shops and prevent users from being able to purchase any items, or it will open all shops to allow purchasing again.


# Additional Information

# FAQ
> What are the items for?

**What ever you want. Collecting rare items on your server, for use in a game you own (name changes, sex changes, etc), granting roles, sending codes, whatever you want.**

> Am I limited to only four item types?

**Yes...for now. It is very easily extensible to add more types with more functionality. I'm flirting with the idea of having audio items, recipe items, command items.**

> Why am I restricted to only 24 characters for info?

**I can only fit so much space into the embed. I'm also trying to be a little more mobile friendly, and the restrictions I have on info, item names, etc, help with allowing more users see all the information correctly. It is possible in the future that I'll truncate longer item descriptions to 24 characters, and allow users to see the full info by selecting the item from their inventory / when they are about to purchase it.**

> Why can't my users redeem the role item they bought?

** You can only redeem a role item if the role exists on that server. Otherwise, it will not allow you to use it. I have no intention of allowing this system to create roles on the fly, so if you make a role item, make sure that role is available on that server.**

> Why can't I just have an unlimited auto item and feed messages as needed?
 
**Having the quantity tied to the messages is the best way to handle an empty message queue. Otherwise, I'm forced to do some additional handling when you are too lazy to add the messages required. I may, in the future add a type that sends the same message and can have infinite quantity.**

>Will shop support other currencies, like cookies from your cookie cog?

**Yes! I am working on allowing other currencies, but it will come at a later date.**