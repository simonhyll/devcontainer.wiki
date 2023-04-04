# GPG
When working inside the dev container I had massive issues getting GPG to function. If it works for you directly, then woop woop! For me however I had to do a lot of debugging and fixing in order to figure out how to get it to work.

For me the issue was that I was using `pinentry` and `pinentry-tty`. Due to the way the TTY session seems to be bound between the container and the host the password prompt for signing would appear in a terminal on the host rather than inside the dev container, and even if I could see the password prompt the inputs for it would act up in all kinds of ways.

The solution was to `apt install pinentry-gtk2` and `echo 'pinentry-program /usr/bin/pinentry-gtk-2' >> ~/.gnupg/gpg-agent.conf` on the WSL host. After restarting the GPG agent (`gpgconf --kill gpg-agent`) to apply the change you should now be prompted for your password in a somewhat ugly looking GUI window instead of in the terminal. A bit annoying, but it fixes signing in the dev container since the GTK dialog actually Just Works:tm:. Keep in mind also that with a credentials helper saving your password for X amount of time you shouldn't be too bothered by the fact that you can't enter the password directly in the terminal, entering the password in a GUI once every like 15 minutes or so is in my opinon quite acceptable as a workaround.

# SSH
I don't use SSH signing, but in the event your SSH keys aren't forwarded as they should, I'd recommend just copying them into the dev container and that should Just Work:tm:.