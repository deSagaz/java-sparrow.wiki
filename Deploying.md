First login to Heroku and gain permissions to the app. Then connect to it with `heroku git:remote -a javasparrow`.


To deploy to Heroku, run the following command in the main folder: `git subtree push --prefix javasparrow-server/ heroku master`