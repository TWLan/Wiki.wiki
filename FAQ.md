###### Q: What is TWLan?

TWLan stands for "Tribal Wars Local Area Network".  
It is a rebuild of the [Tribal Wars browser game](https://www.tribalwars.net/), which lets you set up and play on your own (**local**) server.

###### Q: Is it free?

Yes.

###### Q: Where can I download it?

[Here](https://twlan.github.io/).

###### Q: How can I play?

See the [install instructions](https://github.com/TWLan/twlan.github.io/wiki/Install-instructions).

###### Q: Where can I post bug reports or feature requests?

If you make sure to accompany bug reports with **detailed steps to reproduce** the bug, and feature requests with an explanation of **why that should be a core feature**, then you can post them [here](https://github.com/TWLan/Issues/issues).

###### Q: Can I play it over the internet or via Hamachi?

No. We put restrictions in place to make this impossible.  
As per the [TWLan License](https://github.com/TWLan/twlan.github.io/wiki/License), it is forbidden to work around these restrictions.

###### Q: How many people can play?

Fifteen people per game world.    
Again, as per the [TWLan License](https://github.com/TWLan/twlan.github.io/wiki/License), it is forbidden to work around this restriction.

###### Q: How can I change the settings?

Currently, you'll have to edit the files in `htdocs/config`.  
Non-alpha version will include an interface for this in the admin panel.<br>
If you want to change the **language**, edit the `htdocs/config/app.json` file
and search for ``"lang": "de"`` entry and replace ``de`` with your language (e.g. ``en``)
and save the file.

###### Q: How can I create a new world?

There is currently no easy version to do that (which is one of the reasons the current builds are "alpha").  
"Advanced" users can copy the folder `htdocs/config/worlds/world` to `htdocs/config/worlds/world2` (for example), and use Adminer (from the admin panel) to copy all `world_*` tables to `world2_*`.

###### Q: When will version XYZ be released?

When it's ready. It's as simple as that.  
You can monitor the [Milestones in the issue tracker](https://github.com/TWLan/Issues/milestones) to get an idea how ready it is.

###### Q: How can I translate the TWLan to my language?
Go [here](https://twlan-lang.siguza.net/) and login.<br>
If you do not have an account yet, contact us via facebook or the forum.<br>
After logging in you will see the missing translations for your language, and will
be able to suggest new translations and vote for specific translations.<br>
If your language is missing and on general questions, feel free to contact us