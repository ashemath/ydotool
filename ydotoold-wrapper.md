ydotoold-wrapper(1) -- A wrapper around ydotoold
=============================================

## SYNOPSIS

This is a wrapper around ydotoold that allows multiple users to share the same
ydotoold socket without having to run it as root or specify the socket path.

## INTSTALLATION

Add the group ydotool to your system

    $ sudo groupadd ydotool

All users that are in that group can access the same ydotool socket.

Enable the systemd service

    $ sudo systemctl daemon-reload
    $ sudo systemctl enable ydotoold-wrapper.service
    $ sudo systemctl restart ydotoold-wrapper.service
    $ sudo systemctl status ydotoold-wrapper.service

Add these users to the group.

    $ sudo usermod -aG ydotool $USER

Now you can just run ydotool without specifying the socket.

This example will print a dollar sign.

    $ ydotool key 100:1 5:1 100:0 5:0

Be mindful that this is a security risk, as any user in the group can send
input to any other user.

## ytoold-wrapper service install

The ytoold-wrapper service is installed system level if you install the
package created with `make-deb-package`. While there are cmake options for
a "user" systemd service the `make-deb-package` script only packages a
"system" level service that runs as root.

## Why is ydotoold-wrapper just exiting?

View reasons for the installed service exiting with journalctl:

    $ sudo journalctl -u ydotoold-wrapper

The service will fail to start commonly because no `ydotool` user
has an active user-session when the system-level daemon start.

Since there is no `/run/user/$UID/` directory, the service fails. Ultimately,
the issue is that we cannot issue input without a logged in user.
For example, if `charlie` is a member of `ydotool` with UID=1000, but we have 
`systemctl set-default multi-user.target`, the `ydotool-wrapper.serice` will fail 
starting `ydotool-wrapper` because `/run/user/1000` does not exist.

If you have a multi-user system, you could *in-theory* autologon a user, and the
service will start up after the user is logged on.

Functionally, this creates an odd delay, and the service will fail until
all users in the `ydotool` group can be setup. In the case of a remote user,
this means that the service will only come up successfully after 30 seconds
from logon, and we will need to restart the service if we need to update
which users can talk to ydotoold.

## SEE ALSO

ydotool(1), ydotoold(8)
