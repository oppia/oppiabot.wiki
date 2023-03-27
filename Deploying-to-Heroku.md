1. Install heroku on your system using [the official instructions](https://devcenter.heroku.com/articles/heroku-cli#install-with-ubuntu-debian-apt-get).
1. Do `heroku login` and follow the instructions.
1. Make sure you're in the oppiabot repository and do `heroku git:remote -a murmuring-castle-33250`.
1. Make sure you are on the master branch and pull the lastest changes from upsetream (`git pull upstream master`).
1. Do `git push heroku master`, or if it does not work `git push heroku master --force` (force is fine in this case as we want basically want the latest master deployed and do not care about what was deployed before).