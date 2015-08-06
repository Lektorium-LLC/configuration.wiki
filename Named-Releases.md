The Open edX codebase changes rapidly. When people deploy new instances from the latest version of the codebase, each person ends up with slightly different code, which makes it difficult for people to share knowledge and improvements. To solve this problem, edX is creating a series of named releases of the Open edX codebase. These named releases will provide stable points in time for people to cluster around, so that it's easier to talk about your Open edX installation and benefit from the Open edX community. edX will also provide stable upgrade paths to go from one named release to the next.

Developer Stack and Full Stack
====================================
The Open edX [Developer Stack](https://github.com/edx/configuration/wiki/edX-Developer-Stack) ("devstack") and [Full Stack](https://github.com/edx/configuration/wiki/edX-Full-Stack) ("fullstack") both support named releases. To bring up a devstack or fullstack installation that uses a named release instead of the latest version of the codebase, simply set the `OPENEDX_RELEASE` environment variable to the named release that you want before running `vagrant up`. For example, to bring up a devstack using the Birch.2 release, simply follow these instructions:

```
mkdir devstack
cd devstack
curl -L https://raw.githubusercontent.com/edx/configuration/master/vagrant/release/devstack/Vagrantfile > Vagrantfile
vagrant plugin install vagrant-vbguest
export OPENEDX_RELEASE="named-release/birch.2"
vagrant up
```

You'll notice that the only difference to the [standard devstack installation instructions](https://github.com/edx/configuration/wiki/edX-Developer-Stack#installing-the-edx-developer-stack) is the addition of the line `export OPENEDX_RELEASE="named-release/birch.2"`. This line tells vagrant to check out the `named-release/birch.2` tag of the various different Open edX repositories before setting up the system.

Roll Your Own
=============
A named release is simply a set of [git tags](http://git-scm.com/book/en/Git-Basics-Tagging) (or, in the case of a release candidate, [git branches](http://git-scm.com/book/en/Git-Branching)) that is applied to all of the main Open edX repositories: [edx-platform](https://github.com/edx/edx-platform), [ORA2](https://github.com/edx/edx-ora2), [Forums](https://github.com/edx/cs_comments_service), [XQueue](https://github.com/edx/xqueue), and [certificates](https://github.com/edx/edx-certificates). You can roll your own named release simply by checking out the tag or branch that corresponds to the named release before running the project.