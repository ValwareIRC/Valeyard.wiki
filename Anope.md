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


