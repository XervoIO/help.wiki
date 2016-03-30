Modulus provides direct deployment of Meteor applications through the use of the Modulus command line interface. This guide will demonstrate how to properly deploy your Meteor application to the Modulus platform.

# 1. Create a Project

The first step is to create an empty project. This can be done through the web interface or the Modulus command line.

### Command Line

    $ modulus project create
    [?] Enter a project name: My Meteor Project
    Web Interface


# 2. Create a Database​

Meteor applications require a MongoDB database. Databases can be created through the web interface.


The Databases tab on the User Dashboard allows you to create and view MongoDB databases.

​
After clicking create, enter a database label and the default user credentials.


Once the database has been created it will display the connection information. This information can be accessed at any time on the database dashboard's administration tab.

# 3. Deploy Your Meteor Application

Deploy the Meteor application using the Modulus command line.

    $ cd /path/to/app
    $ modulus deploy

The Meteor app is not quite ready yet and the logs will show errors. We have to deploy first in order to receive a URL for Meteor's required environment variables.

# 4. Setup Your Environment Variables

Using the Modulus CLI or web interface enter the MONGO_URL and ROOT_URL environment variables.

Set the `MONGO_URL` environment variable to the connection string provided when the DB was created. Replace the user:pass with the correct user credentials.

    $ modulus env set MONGO_URL \
      "mongodb://user:pass@proximus.modulusmongo.net:27017/8Y4fgyd \
      ?autoReconnect=true&connectTimeoutMS=60000"

Set the `ROOT_URL` environment variable to your project's URL. This is displayed at the top of your project dashboard and in the CLI at the end of the deploy.

    $ modulus env set ROOT_URL http://my-meteor-project-9339.onmodulus.net

These can also be set on the project dashboard's administration tab if desired.

 ​
Restart the project to pick up the new environment variables.

    $ modulus project restart

Your Meteor project is now running. Visit the *.onmodulus.net URL to confirm. At this point you can follow the custom domain and SSL guides to complete your production ready Meteor application.

### Deploying New Code

Now that the environment variables are configured correctly, new versions of the application can be deployed at any time by simply re-running the deploy command.

    $ modulus deploy

### A Note on OpLog Tailing

With the release of Meteor 0.7.0 a new technique for live updates was introduced that involves inspecting MongoDB's operations log. The Modulus shared MongoDB databases do not currently provide access to the oplog. In order to use oplog tailing with a project hosted on Modulus a dedicated replica set is required. Please contact us for available options and pricing for dedicated MongoDB databases.

### Troubleshooting your Meteor App

I'm getting the following when I go to my project URL: `'Unable to Connect to any Application Instances.'`

+ This is a message from the load balancer when it does not receive a response from your application. Typically, this either means that your app is running, but is not listening on the right port, or your app is not running. 

#### 1. The first step you should take is to check the project logs. Checking logs can be done from the web dashboard of your project, or the CLI.

#### 2. If you are getting a Mongo auth error then you will want to check your environment variable for MONGO_URL.
Common issues with the MONGO_URL include:

+ incorrect username / password (this can be set from the mongodb web dashboard)
+ having unicode characters in the connection string (or any env var)
+ having '@' or a colon ' : ' in the password or username

#### 3. Your logs show a ROOT_URL issue

+ this is typically due to not having 'http://' before the rest of the project URL.

#### 4. Logs show 'cannot find property 'example' of null'
or 'cannot read property 'example' of undefined'

    /mnt/app/programs/server/npm/mongo/node_modules/mongodb/lib/mongodb/connection/base.js:246

        throw message; 

        ^

        TypeError: Cannot read property 'done' of null

+ In this case you will want to check all modules which use mongodb, and make sure they are up to date.
+ In similar cases check your configuration for Meteor.  Check your Meteor settings (file or env var)

#### 5. No relevant data is shown in the logs that can help with debugging!

+ Verify the servo size of your project (can be seen in the admin panel of your project dashboard)
+ Check your 'metrics' page of the web dashboard.
+ If you're seeing RAM usage that is high or close (within 50-100MB) of your servo size then you should up your servo size.  The recommended servo size for all meteor projects is a 512MB servo.


[Go to top](https://github.com/onmodulus/help/wiki/Getting-Started-with-Meteor#top)
