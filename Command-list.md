By default, all commands begin with '!'

For example, to use the shutdown command, you say: "!shutdown"

***

* _**General**_
    1. **shutdown**: Shuts down the bot.
    1. **restart**: Restarts the bot.
    1. **echo**: Echos the stated message back to the channel.
        * Usage: `echo [message]`
    1. **roll**: Rolls an n sided die (6 by default)
        * Usage: `roll [n]`
    1. **help**: Shows command list

* _**Quotes**_
    1. **quote**: Adds the last message in the channel to quote database
    1. **addquote**: Creates a new quote with specified arguments and adds to database
        * Usage: `addquote [author] [remainder message]`
    1. **getquote**: Gets a random quote from quote database

* _**Image Processing**_
    1. **scramble**: Scrambles an image by a given URL or uploaded attachment
        * Usage: `scramble [image URL]`

* _**Permissions**_
    1. **perms**: Command for handling individual user permissions
        * Arguments:
            1. set: Sets a permission for a user to true or false
                * Usage: `perms set [username] [permission] [true/false]`
            1. get: Gets a permission for a user
                * Usage: `perms get [username] [permission]`
            1. list: Lists all available permissions
                * Usage: `perms list`
    1. **group**: Command for handling group permissions
        * Arguments:
            1. create: Creates a new group
                * Usage: `group create [groupname]`
            1. delete: Deletes an existing group
                * Usage: `group delete [groupname]`
            1. add: Adds a person to a group
                * Usage: `group add [groupname] [user mention (@username)]`
            1. remove: Removes a person from a group
                * Usage: `group remove [groupname] [user mention]`
            1. set: Set a permission for a group
                * Usage: `group set [groupname] [permission] [true/false]`
            1. get: Get a permission for a group
                * Usage: `group get [groupname] [permission]`
            1. members: Returns a list of members for a group
                * Usage: `group members [groupname]`
            1. getperms: Returns a list of permissions for a group
                * Usage: `group getperms [groupname]`