The Open edX codebase changes rapidly. When people deploy new instances from the latest version of the codebase, each person ends up with slightly different code, which makes it difficult for people to share knowledge and improvements. To solve this problem, edX is creating a series of releases of the Open edX codebase. These releases will provide stable points in time for people to cluster around, so that it's easier to talk about your Open edX installation and benefit from the Open edX community. edX will also provide stable upgrade paths to go from one named release to the next.

Developer Stack and Full Stack
====================================
The Open edX [Developer Stack](https://github.com/edx/configuration/wiki/edX-Developer-Stack) ("devstack") and [Full Stack](https://github.com/edx/configuration/wiki/edX-Full-Stack) ("fullstack") both support Open edX releases.

For more detail, please visit [our release wiki page](https://openedx.atlassian.net/wiki/display/DOC/Open+edX+Releases) and also check out the [documentation for the latest Open edX release](http://edx.readthedocs.org/projects/open-edx-release-notes/en/latest/).

Roll Your Own
=============
A named release is simply a set of [git tags](http://git-scm.com/book/en/Git-Basics-Tagging) (or, in the case of a release candidate, [git branches](http://git-scm.com/book/en/Git-Branching)) that is applied to all of the main Open edX repositories: [edx-platform](https://github.com/edx/edx-platform), [ORA2](https://github.com/edx/edx-ora2), [Forums](https://github.com/edx/cs_comments_service), [XQueue](https://github.com/edx/xqueue), and [certificates](https://github.com/edx/edx-certificates). You can roll your own release simply by checking out the tag or branch that corresponds to the release you want to run before running the project.