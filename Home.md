Welcome to the dev-tools-bash wiki!

I wanted to document a few handy things.

# Recommended setup

First, follow the instructions on the main repo readme to initially set up the repo.

But on top of that, I highly recommend turning on all the [Conditional Commands](/zumba-bash-tools/dev-tools-bash#conditional-commands) - these are the ones that do not follow the normal `dev-` so they have to be "turned on" by adding export to your bashrc.

* `phpunit` - This is great since the different apps have a different way to call phpunit.  This unifies it to be able to always use the same syntax for any app, just `phpunit` then whatever other arguments like relative test to specifically run.
* `listener` and `job` - these are great too!  Imagine a world where you can just CD into a folder and run `listener` and it prints out all the listeners in that app!  (that "feature" not documented on the readme currently).  Then run again but copy/paste whatever listener you want to run at the end.