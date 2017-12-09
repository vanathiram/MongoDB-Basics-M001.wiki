Compass is the visual Interface for MongoDB.

To downloaded Compass, please follow these instructions. 

Please download Compass from the MongoDB Download Center.
Install Compass on your computer from the download.
Launch Compass.
When Compass opens you will see a page titled "Connect to Host".

https://s3.amazonaws.com/edu-static.mongodb.com/lessons/M001/compass_connect_screen.png
Use the following information to complete this form, but do not click "Connect" yet. Hostname is cluster0-shard-00-00-jxeqq.mongodb.net. Username is m001-student. Password is m001-mongodb-basics.
Click "Add to Favorites" so that you can easily connect to our class MongoDB deployment after closing and restarting Compass at some point in the future.
Now, click "Connect" and load the databases in the M001 class MongoDB deployment.

Atlas is MongoDB's Database as service.

## Exploring Data sets in Compass.

From the compass when you connect to a cluster the navigation panel on the left lists all the Databases in that cluster. The collections the databases contain are nested below them. 

### Schema:
For example, lets click the video database and select movies collection.By clicking the schema view we will be able to see the details about all the fields in the documents within that collection.This provides the summary of schema or data fields.
In schema view field is represented by its name, datatype and graph showing the fraction of document having a given value.Hovering over the graph gives what fraction of documents with given value.

### Documents:
This view helps us to see all the documents in this collection along with the fields.

String integer dates and float are the common data type.Double is one type of float used in MOngoDB. Sometimes multiple data types may be used for same field.Compass has the ability to accept multiple data types which will be of great help.

Scalar value types
MongoDB supports Aggregate data types and Geo spatial data.
Fields with documents as values.nested fields are fields within one field.Documents can be nested inside a field.The fields might have values like strings, int, float,date. MongoDB supports filtering documents based on the values to fields nested in that documents.

In addition to nested documents MongoDB supports array values for fields. It has flexible data models.

Mixing document values fields and array value fields.Array having nested documents.Arrays nested in documents and documents having nested arrays as objects.

Geo spatial  is not value type per say using doc structure it stores varies shapes,calculate distance radius.Filter data using collections with ref to Geo spatial data.
As is evidenced by the Compass user interface, MongoDB provides specific support for documents, arrays, and geospatial data. Rainfall and air pressure may be represented as decimal, integer, or other types of values, but neither Compass nor MongoDB recognize any type of weather data in order to provide specialized support.


