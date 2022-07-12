Welcome to the dev-tools-bash wiki!

I wanted to document a few handy things.  The main readme is the best reference, but it is written as a reference first, so it is easy to miss some of the best parts of these tools if you are just skimming them. So below we'll go over the parts to be sure you check out.

# Recommended setup

First, follow the instructions on the main repo readme to initially set up the repo.

But on top of that, I highly recommend turning on all the [Conditional Commands](/zumba-bash-tools/dev-tools-bash#conditional-commands) - these are the ones that do not follow the normal `dev-` so they have to be "turned on" by adding export to your bashrc.

* `phpunit` - This is great since the different apps have a different way to call phpunit.  This unifies it to be able to always use the same syntax for any app, just `phpunit` then whatever other arguments like relative test to specifically run.
* `listener` and `job` - these are great too!  Imagine a world where you can just CD into a folder and run `listener` and it prints out all the listeners in that app!  (that "feature" not documented on the readme currently).  Then run again but copy/paste whatever listener you want to run at the end.

# Other notes

* `dev-test` - this is a bit of a misnomer - think of it as a quick way to SSH into a particular container, already CD'd to the source code's folder in the container.  Plus in addition it sets an alias "while you are there" so you can run `phpunit` from inside the container.

* `dev-xdebug` currently broken 😢 - see [OPS-2582](https://teamzumba.atlassian.net/browse/OPS-2582) - once it is working again: First - if you do not use xdebug, we highly recommend to do so!  It makes debugging in PHP so much easier.  And if you do, use the `dev-xdebug` - this is an initialization script.  It goes through all the containers, making sure xdebug is turned on for each one, and it sets up a unique port to use for each container, and sets up the config options needed in Visual Studio Code.  This is handy as it lets you run multiple xdebug listeners at the same time, so you can have one for public and one for service (for example).

  You'll need to run that any time you have to use `dev update` since that will overwrite the configs in all the containers being updated.

* **Always prints out the full command**: Note that when you run one of the commands, it will always print out the full `dev ...` command(s) that it expands to.  The reasons:
  * Familiarity with the main dev commands - if you see the full command you may be more used to the original (instead of the actual command always being hidden).
  * Sometimes you need to do something slightly different.  These tools make a lot of assumptions, sometimes you need to use the command but slightly altered.  Since it prints out the full command you can copy that and use as a starting point.
  * Support from devops for the main dev commands: if needing help from devops, you can give them the full command being used since it prints it out.  Devops does not support these dev-* tools, if you tell them `dev-build` is not working - they will tell you tough cookies.  But if you say `dev build-app --container ...` is not working, that is something they can help you with.

# Support & Maintenance

Keep in mind this is made by and for the engineers, as basically a set of shortcuts, it is not supported by devops.

If you do need help or something is not working, ask others using the tools (maybe ask in the slack channel), or dive into the code and see if you can figure out the problem. This is "dev supported / maintained" so it is up to the engineers to fix or update things when needed.