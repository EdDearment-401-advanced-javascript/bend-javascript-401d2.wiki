DOCUMENT MIDDLEWARE

Validate
This method is called pre save and if a validation rule is violated, save is aborted and the error is returned to your callback.

Save
Saves the document

Remove
Removes the document from the database

Init
Initalizes the document without using setters

QUERY MIDDLEWARE:

count -DEPRECATE
Counts the number of documents

deleteMany
Deletes everything that matches the filter

deleteOne
Deletes one item

find
Finds all that match the selector

findOne
finds the first that matches

findOneAndDelete
finds a match and then deletes it

findOneAndRemove
finds a match then removes it

findOneAndUpdate
finds a match and then updates it with the passed in argument then returns it

remove
Removes all matching documents

update
updates a query

updateOne
same as update it just can't update many

updateMany
same as update but will update all

AGGREGATE MIDDLEWARE

aggregate
Process data and return the results

MODEL MIDDLEWARE

insertMany
validate an array and insert them into MongoDB