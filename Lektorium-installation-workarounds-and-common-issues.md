We're using Open edX on Ubuntu14.04, so we played a lot with different issues, here are solutions for some of them.

### Mongo installation issiue:
**Error**

    Failed global initialization: BadValue Invalid or no user locale set. Please ensure LANG and/or LC_* environment variables are set correctly.

**Solution**

Reconfigure locales:

edit _/etc/default/locale_ and set:

    LANG="en_US.UTF-8"
    LANGUAGE="en_US:en"
    LC_ALL="en_US.UTF-8"

then run:

    $ sudo locale-gen "en_US.UTF-8"
    $ sudo dpkg-reconfigure locales

Reboot and rejoice!

### RabbitMQ wrong hostname
**Error**

    Error: unable to connect to node rabbit@localhost: nodedown

**Solution**

It seems like a hostname is configured incorrectly:

check that your local hostname precedes 'localhost' in _/etc/hosts_ file.

### Devpi spawn error ###
**Error**

    msg: devpi-server: ERROR (spawn error)

**Solution**

The devpi server is obsolete, so we can just create stub for configuration file that is broken:

    sudo cat "{}" > /edx/var/devpi/data/.nodeinfo