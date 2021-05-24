## Integration with Anope

### Requirements:
  - To have [Anope installed](https://wiki.anope.org/index.php/2.0/Installation) and [connected to your IRCd](https://www.unrealircd.org/docs/Configuration#Link_block)
  - To have Anope configured to use [`db_sql` or `db_sql_live` (remember to take note of the `prefix` option you used in your Anope modules configuration. If you're unsure what to put, just put `anope_`](https://wiki.anope.org/index.php/2.0/Modules/m_sql)
  - To have an SQL database that Anope and Valeyard can read/write to.
  - (Optional) phpMyAdmin - This will allow you to view your database and confirm everything worked fine.

If you don't have an SQL database setup, please [check out the dependencies list for installing Valeyard](https://github.com/ValwareIRC/Valeyard/wiki/Installation#setup-for-unix-machines)

### Setup:

Taking from earlier note our prefix, open up gateway.config.php using your favourite editor. I'll use `nano` here.

`$ nano gateway.config.php`

Now you'll want to add in a line for Valeyard to know your Anope table prefix from earlier, so it knows where to read information from.
For example, if you went with `anope_`, your line here would be:

`"anopetable" => "anope_",`

Doesn't really matter where you add it, **however if you do add it at the bottom, be careful to take note to add a comma at the end of the previous line so as not to mess up the array**


### ???


### Profit
(Re)start your bot!


## Functions and identifiers


### `IsAnopeUser($nick)`
This will check Anope's tables if the user is registered. This does NOT check if the user is online.

It will return `true` or `false`
<br><br>
### `IsOnline($nick)`
This will check Anope's tables if the user is online.

It will return `true` or `false.
<br><br>
### `NsInfo($nick,$search)`
This will let you search by column where $search = column for information related to a users current session.

Example:

`echo NsInfo("Valware","ident");`

The above would, at least on my network, return `~val`

If none is found, `false` is returned.

Please see Anope's SQL tables for available columns.
<br><br>
### `IsAjoinEntry($nick,$chan)`
This will return `true` or `false` depending on if the $chan is in $nick's NickServ AJOIN list.
<br><br>
### `AddAjoinEntry($nick,$chan)`

This will return `1` if the operation completed successfully, or an error.

Example:

`if (($result = AddAjoinEntry($nick,$chan)) !== 1){ echo $error; }
<br><br>
### `DelAjoinEntry($nick,$chan)`

This will return `1` if the operation completed successfully, or an error.
<br><br>
### `IsAnopeChan($chan)`

This will return `true` or `false` depending on if the $chan is registered with ChanServ.
<br><br>
### `IsChan($chan)`

This will return `true` or `false` depending on if the $chan exists.
<br><br>
### `Nick2ID($nick)`

This will convert a users nick to their unique ID in the SQL table.

Else it will return `false`

<br><br>
### `ID2Nick($id)`

This will convert a users unique ID in the SQL table to their nick.

Else it will return `false`

<br><br>
### `Chan2ID($chan)`

This will convert a channel to it's unique ID in the SQL table.

Else it will return `false`

<br><br>
### `ID2Chan($id)`

This will convert a channel's unique ID in the SQL table to its channel name.

Else it will return `false`
<br><br>
### `IsOn($nick,$chan)`

Returns `true` if $nick is currently on $chan.

Else it will return `false`
<br><br>
### `hostname($nick)`

Returns the hostname of $nick.

Else it will return `false`
<br><br>
### `ident($nick)`

Returns the ident of $nick.

Else it will return `false`
<br><br>
### `gecos($nick)`

Returns the GECOS/realname of a $nick.

Else it will return `false`
<br><br>
### `account($nick)`

Returns the logged in account of a $nick.

Else it will return `false`
<br><br>
### `isaway($nick)`

Returns `true` if $nick is marked as away.

Else it will return `false`
<br><br>
### `awaymsg($nick)`

Returns $nick's AWAY message if $nick is set AWAY.

Else it will return `false`
<br><br>
### `userip($nick)`

Returns a users IP address if they are online.

Else it will return `false`
<br><br>
### `usermode($nick)`

Returns a users usermodes if they are online.

Else it will return `false`
<br><br>
### `UUID($nick)`

Returns the UUID of $nick if they are online.

Else it will return `false`
<br><br>
### `ctcpversion($nick)`

Returns the CTCP VERSION response asked for by StatServ if $nick is online.

Else it will return `false`
<br><br>
### `hostmask($nick)`

Returns a userhost in `nick!ident@hostname` format if $nick is online.

Else it will return `false`
<br><br>
### `fullhost($nick)`

Suggested by Koragg. Returns userhost in `nick!ident@hostname#realname` format if $nick is online.

Else it will return `false`