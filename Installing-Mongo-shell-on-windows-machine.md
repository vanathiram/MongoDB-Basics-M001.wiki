Download from enterprise service tab and select for windows. SSL support is required to connect to Atlas.

Select msi for options.
The folder gets saved in programs File and contains Bin folder where all the executables are stored.
Mongo shell is run by Mongo and server by Mongod.

Open the command line.by typing cmd.

To run shell we have to set up the path.

To do this search for edit system environment variables in the computer search bar.Click on the environmental variable from the default advanced setting.
Then from system variables select edit which will take you to a new window.Move up the Mongo path to the top.
When you type mongo in the cmd window will look for Mongo in each folder in order for executables.By keeping on top we can avoid executing older versions by mistake.It is separated by semicolons in window 10.After clicking ok restart cmd prompt.To check without connecting lets type mongo --noDB which will give the version installed.TO quit mongo type quit().

Visit this page for elaborate explanation.https://docs.mongodb.com/v3.4/tutorial/install-mongodb-enterprise-on-windows/

Please use the following command to connect to the class Atlas cluster. You should issue this command in the cmd shell, the OSX Terminal application, or another command-line interface of your choice.

mongo "mongodb://cluster0-shard-00-00-jxeqq.mongodb.net:27017,cluster0-shard-00-01-jxeqq.mongodb.net:27017,cluster0-shard-00-02-jxeqq.mongodb.net:27017/test?replicaSet=Cluster0-shard-0" --authenticationDatabase admin --ssl --username m001-student --password m001-mongodb-basics

Enter this in bin folder.
This will connect to the atlas cluster.This needs SSL for connecting.Shell will connect to the primary as specified in the path.

Type show dbs which will show all databases in that cluster.Use video will enter into the video database.Now show collections will show all the collections inside video database.

The Atlas clusters we've looked at are replica sets. Replica sets are designed so that if the primary node goes down, one of the other nodes will step up to take its place so that clients can continue reading and writing data as if nothing had happened. The mongo shell is one such client.
