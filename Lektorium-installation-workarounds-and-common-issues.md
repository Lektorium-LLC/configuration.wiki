We're using Open edX on Ubuntu14.04, so we played a lot with different issues, here are solutions for some of them.

### Mongo installation issiue:
**Error:**
Failed global initialization: BadValue Invalid or no user locale set. Please ensure LANG and/or LC_* environment variables are set correctly.

**Solution:** reconfigure locales

edit _/etc/default/locale_ and set:

    LANG="en_US.UTF-8"
    LANGUAGE="en_US:en"
    LC_ALL="en_US.UTF-8"`

then run:

    $ sudo locale-gen "en_US.UTF-8"
    Generating locales...
      en_US.UTF-8... done
    Generation complete.
    $ sudo dpkg-reconfigure locales
    Generating locales...
      en_US.UTF-8... up-to-date
    Generation complete.