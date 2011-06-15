### How much does it cost?

Prices are listed here: https://irccloud.com/#?/upgrade It's free to connect to other networks during the beta, but on a free account you'll be disconnected if you don't load the website every 2 days. 

### Which browsers does it work in?

We've tested in modern versions of Firefox, Chrome and Safari. It currently
doesn't work in IE and has problems with Opera. We plan to improve browser support in future.

### Is there a mobile version?

Not yet but it's high on the wish list. The web app might load in your mobile browser, but we're not done any specific small screen/minimal resources optimisations yet. (iPad tip: two-finger scrolling works)

### Does IRCCloud act as a BNC/bouncer and stay connected when I go offline?

Yes it does - you will stay connected to IRC even if you shutdown your
computer or log out of IRCCloud.com. This means when you come back, you'll be
able to see what happened on IRC whilst you were away.



### Can I run a local version of IRCCloud for my company/organisation?

This is something we'd like to support in future. Get in touch if you'd like
to discuss this further.


### Can I connect to an SSL IRC Server?

Yes.


### Can I connect to an IRC server that requires a password? 

Yes.


### How can I get notifications/alerts when someone says my name or triggers a highlight?

* If you are using the Chrome browser, we support chrome desktop notifications
* In future we'll also support firefox desktop notifications, once released
* If you're running in Fluid, you can use the growl script from here: http://userscripts.org/tags/irccloud
* In future we plan to offer a small notifier app, like the gmail checker/notifier app.


### How can I read more history/backlog?

If you scroll to the top of the conversation, more history will automatically
be loaded.


### How can I search my backlog?

For now you are limited to using the built-in search feature of your browser.
In future we plan to offer a proper search that will search through your
history on the server.


### Can I download by logs as text files?

Not yet, we're working on it.


### Can I import old backlog from logfiles?

We plan to build/document the API, so in future import scripts should be
possible.

### Can I connect to irccloud with my normal IRC client, like a typical bouncer?

Nope, this isn't supported right now. Maybe in future; we are focussing on building a great web interface first.

### Any API docs?

Not really yet.. in the meantime, look at https://irccloud.com/chat/stream and also see this old bit still useful file: https://irccloud.com/static/api.txt


### What technologies does IRCCloud use?

The backend is written in Erlang and PostgreSQL, the frontend is all HTML5 with websockets.


### Why was I disconnected/reconnected from my IRC server?

One of the following reasons:

1. A bug in IRCCloud that caused your connection to bounce (more likely during
   the beta).
2. Transient network problems outside our control, or problems with the IRC
   network you were using.
3. "Zombie Detection" - during the beta, you are disconnected from all
   networks if you don't login to the IRCCloud website for a few days.
   If you subscribe, we keep you connected forever, regardless.


### How are my passwords stored, are they secure?

1. Your IRCCloud account password is stored as a salted hash, and so is very safe (we can't read or discover it)
2. Your nickserv passwords, if stored, are currently stored as plaintext, since we need to transmit them in the clear to irc servers (since that's how the irc protocol works in this case)


   