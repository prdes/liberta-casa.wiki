
# NickServ



This information can be generated using `/msg NickServ help` in the ircd

Except the HELP and SET commands all others are mentioned alphabetically

All commands are to be addressed to Nickserv

`/msg NickServ <command> <arguments>`

If you dont wish to type this every time and want to just use the commands,

 then open up a buffer(DM) with NickServ and pass the commands directly:

`/query NickServ`
now switch to the buffer with NickServ
and type
`help`

### HELP Command
Syntax: `HELP [command]`

HELP returns information on the given command.


### SET Command

Syntax: `SET <setting> <value>`

SET modifies your account settings. The following settings are available:

ENFORCE
'enforce' lets you specify a custom enforcement mechanism for your registered
nicknames. Your options are:

1. 'none'    [no enforcement, overriding the server default]
2. 'timeout' [anyone using the nick must authenticate before a deadline,
              or else they will be renamed]
3. 'strict'  [you must already be authenticated to use the nick]
4. 'default' [use the server default]

MULTICLIENT
If 'multiclient' is enabled and you are already logged in and using a nick, a
second client of yours that authenticates with SASL and requests the same nick
is allowed to attach to the nick as well (this is comparable to the behavior
of IRC "bouncers" like ZNC). Your options are 'on' (allow this behavior),
'off' (disallow it), and 'default' (use the server default value).

AUTOREPLAY-LINES
'autoreplay-lines' controls the number of lines of channel history that will
be replayed to you automatically when joining a channel. Your options are any
positive number, 0 to disable the feature, and 'default' to use the server
default.

REPLAY-JOINS
'replay-joins' controls whether replayed channel history will include
lines for join and part. This provides more information about the context of
messages, but may be spammy. Your options are 'always', 'never', and the default
of 'commands-only' (the messages will be replayed in /HISTORY output, but not
during autoreplay).

ALWAYS-ON
'always-on' controls whether your nickname/identity will remain active
even while you are disconnected from the server. Your options are 'true',
'false', and 'default' (use the server default value).

AUTOREPLAY-MISSED
'autoreplay-missed' is only effective for always-on clients. If enabled,
if you have at most one active session, the server will remember the time
you disconnect and then replay missed messages to you when you reconnect.
Your options are 'on' and 'off'.

DM-HISTORY
'dm-history' is only effective for always-on clients. It lets you control
how the history of your direct messages is stored. Your options are:
1. 'off'        [no history]
2. 'ephemeral'  [a limited amount of temporary history, not stored on disk]
3. 'on'         [history stored in a permanent database, if available]
4. 'default'    [use the server default]

AUTO-AWAY
'auto-away' is only effective for always-on clients. If enabled, you will
automatically be marked away when all your sessions are disconnected, and
automatically return from away when you connect again.





### CERT Command
Syntax: `CERT <LIST | ADD | DEL> [account] [certfp]`

CERT examines or modifies the TLS certificate fingerprints that can be used to
log into an account. Specifically, CERT LIST lists the authorized
fingerprints, CERT ADD <fingerprint> adds a new fingerprint, and
CERT DEL <fingerprint> removes a fingerprint. If you're an IRC operator
with the correct permissions, you can act on another user's account, for
example with CERT ADD <account> <fingerprint>.


### GHOST Command
Syntax: `GHOST <nickname>`

GHOST disconnects the given user from the network if they're logged in with the
same user account, letting you reclaim your nickname.


### GROUP Command
Syntax: `GROUP`

GROUP links your current nickname with your logged-in account, so other people
will not be able to use it.


### IDENTIFY Command
Syntax: `IDENTIFY <username> [password]`

IDENTIFY lets you login to the given username using either password auth, or
certfp (your client certificate) if a password is not given.

### INFO Command
Syntax: `INFO [username]`

INFO gives you information about the given (or your own) user account.

### PASSWRD Command
Syntax: `PASSWD <current> <new> <new_again>`
Or:     `PASSWD <username> <new>`

PASSWD lets you change your account password. You must supply your current
password and confirm the new one by typing it twice. If you're an IRC operator
with the correct permissions, you can use PASSWD to reset someone else's
password by supplying their username and then the desired password. To
indicate an empty password, use * instead.

### REGISTER Command
Syntax: `REGISTER <password> [email]`

REGISTER lets you register your current nickname as a user account. If the
server allows anonymous registration, you can omit the e-mail address.

If you are currently logged in with a TLS client certificate and wish to use
it instead of a password to log in, send * as the password.


### SESSIONS Command
Syntax: `SESSIONS [nickname]`

SESSIONS lists information about the sessions currently attached, via
the server's multiclient functionality, to your nickname. An administrator
can use this command to list another user's sessions.

### UNREGISTER Command
Syntax: `UNREGISTER <username> [code]`

UNREGISTER lets you delete your user account (or someone else's, if you're an
IRC operator with the correct permissions). To prevent accidental
unregistrations, a verification code is required; invoking the command without
a code will display the necessary code.


### VERIFY Command
Syntax: `VERIFY <username> <code>`

VERIFY lets you complete an account registration, if the server requires email
or other verification.



