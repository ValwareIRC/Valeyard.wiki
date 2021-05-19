If you just want a barebone PHP bot connected to an IRC server installed on the same machine, this bot will run out of the box.
This isn't actually useful though as, by itself, it will initiate a connection and do nothing more.

You _may_ (should) want to configure the bot to do things, for example [identify with NickServ](https://github.com/ValwareIRC/Valeyard/blob/main/src/ns_identify.php), [oper](https://github.com/ValwareIRC/Valeyard/blob/main/src/oper.php), maybe [get information from your ShoutCast radio](https://github.com/ValwareIRC/Valeyard/blob/main/src/third/radio.php), or just [make someone a coffee](https://github.com/ValwareIRC/Valeyard/blob/main/src/third/coffeelol.php). Either way _by itself it does nothing_ and is ultimately a template designed to help you make integrating your IRCd with other things easier.

And so, you'll firstly want to check out the configuration.

If you haven't already, duplicate the example configuration (`example.config.php`) and call it `gateway.config.php`

Assuming you followed the [configuration portion of the installation instructions](https://github.com/ValwareIRC/Valeyard/wiki/Installation#configuration) would be something like this:

`$ cp /home/ircd/Valeyard/example.config.php /home/ircd/Valeyard/gateway.config.php`