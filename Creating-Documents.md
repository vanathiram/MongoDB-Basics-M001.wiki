_id values created for us by MongoDB are of type ObjectId not int32. The rest of the statements are true and either mentioned or illustrated in the preceding lesson video.

There are duplicate _id values for the two entries for "Star Trek II: The Wrath of Kahn". The second instance of this movie appearing in the array will not be inserted. However, since we are specifying that insertMany() should perform an unordered insert, all other documents will be inserts for a total of 4.

You can find this answer in either the mongo shell or in Compass.

In the shell, assuming you've loaded movieDetails into the video database and assuming you are connected to your Atlas sandbox cluster, you can issue the following query.

db.movieDetails.find({"awards.wins": 2, "awards.nominations": 2}).count()
In Compass you can use the following filter in the Documents tab for the movieDetails collection.

{awards.wins: 2, awards.nominations: 2}

You can find this answer in either the mongo shell or in Compass.

In the shell, assuming you've loaded movieDetails into the video database and assuming you are connected to your Atlas sandbox cluster, you can issue the following query.

db.movieDetails.find({rated: "PG", "awards.nominations": 10}).count()
In Compass you can use the following filter in the Documents tab for the movieDetails collection.

{rated: "PG", awards.nominations: 10}

You can find this answer in either the mongo shell or in Compass.

In the shell, assuming you've loaded movieDetails into the video database and assuming you are connected to your Atlas sandbox cluster, you can issue the following query.

db.movieDetails.find({writers: ["Ethan Coen", "Joel Coen"]}).count()
In Compass you can use the following filter in the Documents tab for the movieDetails collection.

{writers: ["Ethan Coen", "Joel Coen"]}

You can find this answer in either the mongo shell or in Compass.

In the shell, assuming you've loaded movieDetails into the video database and assuming you are connected to your Atlas sandbox cluster, you can issue the following query.

db.movieDetails.find({genres: "Family"}).count()
In Compass you can use the following filter in the Documents tab for the movieDetails collection.

{genres: "Family"}
You can find this answer in either the mongo shell or in Compass.

In the shell, assuming you've loaded movieDetails into the video database and assuming you are connected to your Atlas sandbox cluster, you can issue the following query.

db.movieDetails.find({"genres.1": "Western"}).count()
In Compass you can use the following filter in the Documents tab for the movieDetails collection.

{genres.1: "Western"}

For update operations, update operators specify how to modify specific fields in documents matching a filter. Fields may be added, deleted, or have their value changed in some way. Update operators define what modifications to make with respect to one or more fields in matching documents.

ProblemText
As we saw in a couple examples in this chapter, $set is the only operator or modifier required for a simple update operation such as this.

