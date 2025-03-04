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

## SEE ALSO

ydotool(1), ydotoold(8)
