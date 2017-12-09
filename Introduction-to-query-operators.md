Querry operators can be used for all CRUD operations.

Given that upserts are a form of create operation, all CRUD operations can make use of a filter. The query operators we are going to discuss in this chapter are used in filters.

https://docs.mongodb.com/manual/reference/operator/query/ Gives reference for all query operators.

db.movieDetails.find({runtime:{$gte:180}},{_id:0}) fetches some data.

for Using the $in operator, filter the video.movieDetails collection to determine how many movies list either "Ethan Coen" or "Joel Coen" among their writers. Your filter should match all movies that list either of the Coen brothers as writers regardless of how many other writers are also listed. Select the number of movies matching this filter from the choices below.
The answer is 
db.movieDetails.find({writers: {$in: ["Ethan Coen", "Joel Coen"]}}).count()  ans 3.

## Element operators:
https://docs.mongodb.com/manual/reference/operator/query/type/

Connect to our class Atlas cluster from the mongo shell or Compass and answer the following question. How many documents in the 100YWeatherSmall.data collection do NOT contain the key atmosphericPressureChange.

You can find this answer in the mongo shell or in Compass.

In the mongo shell, assuming you've connected to the M001 class Atlas cluster, you can issue the following commands to find this value.

use 100YWeatherSmall

db.data.find({atmosphericPressureChange: {$exists: false}}).count()
In Compass, navigate to the 100YWeatherSmall.data collection and then apply the following filter in either the Schema or Documents view.

{atmosphericPressureChange: {$exists: false}}

## Logical operator:
Connect to our class Atlas cluster from the mongo shell or Compass and view the ships.shipwrecks collection. In this collection, watlev describes the water level at the shipwreck site and depth describes how far below sea level the ship rests. How many documents in the ships.shipwrecks collection match either of the following criteria: watlev equal to "always dry" or depth equal to 0.

You can find this answer in the mongo shell or in Compass.

In the mongo shell, assuming you've connected to the M001 class Atlas cluster, you can issue the following commands to find this value.

use ships

db.shipwrecks.find({$or: [{depth: 0}, {watlev: "always dry"}]}).count()
In Compass, navigate to the ships.shipwrecks collection and then apply the following filter in either the Schema or Documents view.

{$or: [{depth: 0}, {watlev: "always dry"}]}

The answer is 2331.

## Array operators $ all:

Connect to our class Atlas cluster from the mongo shell or Compass and view the 100YWeatherSmall.data collection. The sections field in this collection identifies supplementary readings available in a given document by a three-character code. How many documents list: "AG1", "MD1", and "OA1" among the codes in their sections array. Your count should include all documents that include these three codes regardless of what other codes are also listed.

You can find this answer in the mongo shell or in Compass.

In the mongo shell, assuming you've connected to the M001 class Atlas cluster, you can issue the following commands to find this value.

use 100YWeatherSmall

Connect to our class Atlas cluster from the mongo shell or Compass and view the 100YWeatherSmall.data collection. The sections field in this collection identifies supplementary readings available in a given document by a three-character code. How many documents list: "AG1", "MD1", and "OA1" among the codes in their sections array. Your count should include all documents that include these three codes regardless of what other codes are also listed.
Choose the best answer:

db.data.find({sections: {$all: ["AG1", "MD1", "OA1"]}}).count()
In Compass, navigate to the 100YWeatherSmall.data collection and then apply the following filter in either the Schema or Documents view.

{sections: {$all: ["AG1", "MD1", "OA1"]}}

The answer is 10200.

## Array operator $size:(similar to length)
Connect to our class Atlas cluster from the mongo shell or Compass and view the 100YWeatherSmall.data collection. How many documents in this collection contain exactly two elements in the sections array field?
You can find this answer in the mongo shell or in Compass.

In the mongo shell, assuming you've connected to the M001 class Atlas cluster, you can issue the following commands to find this value.

use 100YWeatherSmall

db.data.find({sections: {$size: 2}}).count()
In Compass, navigate to the 100YWeatherSmall.data collection and then apply the following filter in either the Schema or Documents view.

{sections: {$size: 2}}

The answer is 2656.

## Array Operators :$elemMatch:
In the M001 class Atlas cluster you will find a database added just for this week of the course. It is called results. Within this database you will find two collections: surveys and scores. Documents in the results.surveys collection have the following schema.

{_id: ObjectId("5964e8e5f0df64e7bc2d7373"),
 results: [{product: "abc", score: 10}, {product: "xyz", score: 9}]}
The field called results that has an array as its value. This array contains survey results for products and lists the product name and the survey score for each product.

How many documents in the results.surveys collection contain a score of 7 for the product, "abc"?

You can find this answer in the mongo shell or in Compass.

In the mongo shell, assuming you've connected to the M001 class Atlas cluster, you can issue the following commands to find this value.

use results

db.surveys.find({results: {$elemMatch: {product: "abc", score: 7}}}).count()
Note that it is incorrect to use the following query.

db.surveys.find({"results.product": "abc", "results.score": 7})
because in addition to correct results, this will return the document.

{"_id": 4, "results": [{"product": "abc", "score": 8}, {"product": "xyz", "score": 7}]}
This document does contain an entry for "abc" and a score of 7 in the results array, but the 7 is the score of the "xyz" product, not "abc".

In Compass, navigate to the results.surveys collection and then apply the following filter in either the Schema or Documents view.

{results: {$elemMatch: {product: "abc", score: 7}}}

The answer is 124.

This problem is provided as a supplementary learning opportunity. It is somewhat more challenging that the ordinary labs. It is ungraded. We do not ask you submit an answer.

In the M001 class Atlas cluster you will find a database added just for this week of the course. It is called results. Within this database you will find two collections: surveys and scores. Documents in the results.scores collection have the following schema.

{"_id": ObjectId("5964e8e5f0df64e7bc2d7373"), "results": [75, 88, 89]}
Connect to our class Atlas cluster from the mongo shell or Compass and view the results.scores collection. How many documents contain at least one score in the results array that is greater than or equal to 70 and less than 80?

The answer is 744. You can find this answer in the mongo shell or in Compass.

In the mongo shell, assuming you've connected to the M001 class Atlas cluster, you can issue the following commands to find this value.

use results

db.scores.find({results: {$elemMatch: {$gte: 70, $lt: 80}}}).count()
In Compass, navigate to the results.scores collection and then apply the following filter in either the Schema or Documents view.

{results: {$elemMatch: {$gte: 70, $lt: 80}}}




