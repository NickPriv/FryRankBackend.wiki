# What will happen?
> FryRank launches a new feature, "Best fries near me." With this release, "FryRank has become the defacto source of truth for French Fry searching on the internet," according to The Verge. It allows the user to pull out their phone or device wherever they are, click a single button, and get an ordered list of the best-rated french fries near them. They can see the restaurant, its aggregate score, and how many reviews it has. From there, they can simply click in and view the details for any restaurant or add their own review. An excited user named Sui said, "This is amazing because now wherever I travel, I know where to eat the best fries."

# Use Cases
1. The user can view a list of restaurants near them, with the highest aggregate scores, for an inputted radius (e.g. within 10 miles)
2. The user can "explore" by picking a different location other than their current location. E.g. "What are the best fries in New York City?"

## Requirements
### Functional Requirements
1. Restaurants with reviews can be queried by location
2. Restaurants should be query-able by aggregate review
3. A new frontend page to show the best fries for a certain location

### Non-functional requirements
1. Review average scores are accurate
2. Review average scores are updated quickly and show up in a search soon after the review is made (e.g. within 5 seconds)

# Proposed Solution
## How to query restaurants by location
To query restaurants by location, all restaurants which have been reviewed will be stored in a new database collection, mapping the restaurant ID (which comes from Google) to its latitude and longitude. 

In the new collection, the location is stored as a [GeoJSON object](https://www.mongodb.com/docs/manual/reference/geojson/#std-label-geospatial-indexes-store-geojson), like this:

```
location: {
    type: "Point",
    coordinates: [-73.856077, 40.848447]
}
```

We can then make a query to find all restaurants near that location (within a certain radius), with the following query:

```
// The user's location, or a manually selected location
Point location = new Point(-73.99171, 40.738868);

// Query all restaurants within 10 miles
NearQuery query = NearQuery.near(location).maxDistance(new Distance(10, Metrics.MILES));

// Get the results
GeoResults<Restaurant> = operations.geoNear(query, Restaurant.class);
```

**Risk**: Restaurant locations can change. To mitigate this risk, each review made will make a new write request to the DB which would overwrite the existing location.

## How to aggregate restaurant scores
### Option 1 (preferred)
The existing API to create a review will be modified to also update the new restaurants table. It will increment the restaurant entry's `totalReviews` and `totalScore` fields, and then calculate the average by dividing the total score by the total reviews, and update the `averageScore` field for that entry.

We also have to refactor the existing upsertion logic. Currently, upserting will occur automatically by MongoDB if a review already exists by that author for that restaurant. However, now we need to know whether to increment the `totalReviews`, or to alternatively change the `totalScore` by the different between the user's old score and their new score. We can have a ready to fetch the review to see if it exists so that we can proceed appropriately.

#### Concerns about data reliability during simultaneous writes
Let's say there are 10 simultaneous review write requests on the same restaurant. As per the specs above, each review write will have 3 write operations on the restaurants table, `inc(totalScore)`, `inc(totalReviews)`, and `div(totalScore, totalReviews)`. While each single operation is occurring the DB is locked, so each increment will occur one after the next. No matter what, the last request of those 10 must be the `div()` operation, which will set the average score to the appropriate value. There could be intermittent noise as, for example, `totalScore` has been incremented twice while `totalReviews` has only been incremented once. However, the time for the DB to correct itself is only milliseconds long.

### Option 2
We will create a message queue that receives all new restaurant scores. This queue will have its messages processed by a worker dyno, which can process messages either 1 by 1 or in batches (enabling batch message processing is preferred as it can enable a higher throughput at times when many messages are being published). A message queue solves the problem of having a potential race condition if two write requests are being sent to the DB by FryRank backend simultaneously -- the message queue will receive one or more messages and process them together, making one write request to the DB for each restaurant that appears in those messages.

The average will be computed by adding the score to the `totalScore` of the restaurant and dividing by 1 + `totalReviews` for that restaurant. These two fields will be added to the DB schema, in addition to the average score, to enable the computation of the average to take place.

#### Implementation
We can leverage AWS SQS and Lambda to host our queue and worker respectively. (Both of these services are advantageous because they are free under significant usage; both are free for under 1 million requests per month).

1. The FryRankBackend Spring service will send a message to the queue after a review is posted and saved to the database.
2. The queue will push messages to a Lambda worker
3. The Lambda worker will process messages one-by-one. Note, we can also process messages in batches, but this will increase latency, and assumes a high usage, e.g. accumulate messages over a period of 1 second and process all simultaneously.

### Option 3
See the appendix for a description of Option 3.

## New Database Schema
We will adopt the following schema, which will be used for a new `restaurants` collection in our MongoDB database.

```
{
    id: "someRestaurantId" // Restaurant ID, provided by Google
    location: {
        type: "Point",
        coordinates: [-73.856077, 40.848447]
    },
    totalScore: 167 // a total of every review made (should be a long int to store potentially large values)
    numberOfReviews: 23 // how many reviews have been made for the restaurant
    averageScore: 7.26 // a double representing the totalScore / numberOfReviews
}
```

## Implementation
A new GET API is created to fetch nearby restaurants, their average scores, and their total number of reviews.

***GET /recommended***
Input:
```
{
    location: GPS coordinates (either the user's location or a searched location)
}
```

Output:
```
{
    restaurants: list of restaurants, each containing the ID, average score, and total number of reviews
}
```

We also update the current `createReview` API to write to this new restaurants table. The logic for this has already been described above at the beginning of the "Option 1" section.

# UI Mocks

# Appendix
### Option 3
Each restaurant will have another `score` field in its collection. The score must be the average of all reviews. In the case of a small number of reviews per restaurant, it would be simple to retrieve all reviews for a restaurant, add the scores together, and then compute a new average every time a review is made. However, with a large volume of reviews, in the thousands for example, this process becomes an expensive one for simply submitting a review. Therefore, we propose something more sophisticated.

We create a scheduled job which computes the average score for each restaurant at that time. This job can run at a reasonable fixed interval. While we have low traffic, an hourly or even daily job is fine. With significant traffic, we may run the job significantly more often; for example, every 15 minutes.

Aggregate Review Calculation Logic:

```
Iterate through each restaurant in the new restaurant collection. For each restaurant:
    a. Scan the DB to get all reviews for that restaurant (if there is a large enough number of reviews, pagination of the results may be necessary). For each review:
        i. Add it to a running sum of the scores for that restaurant.
        ii. Add 1 to the counted number of reviews for that restaurant.
    b. Compute the average by dividing the total score by the number of reviews
    c. Save that as the new average score for that restaurant
```

It could be more efficient to save the last job's timestamp so that reviews do not need to be re-counted. However, this poses a risk because the time between the timestamp being captured and the scanning taking place could allow for an extra review to be published and then scanned. However small that likelihood is, for now, recalculating the entire score is extremely cheap.

#### Implementation
We use the [Heroku Scheduler](https://elements.heroku.com/addons/scheduler) add-on to spin up a one-time dyno every time we want to run a job. This free add-on can run as frequently as every 10 minutes. However, we can initialize with a daily job to incur the least cost for dyno usage as possible.

I propose setting up an independent microservice in Go which performs this daily sync job. First of all, the service is independent from the existing backend REST application so that the backend web dyno does not need to be started up every time the sync job occurs. Additionally, a one-off dyno only accrues cost while its command is being run. This seems to indicate the dyno will be shut down as soon as the job is finished. In contrast, the web dynos accrue additional unnecessary usage as they stay live for a certain period of time after the last use before finally shutting down. All this is to say that the one-off dyno will reduce cost.

Now why in Go? Well, Go is a popular language for writing backend microservices and can connect to MongoDB. More than anything, it's an opportunity for us to write code in Go. We could also write it in Java and that would be relatively straightforward, but using Go provides us the opportunity to expand our skillset.

Also exciting is that we can see this microservice running a scheduled job as extendable. For example, it could also periodically read review data and feed that to an LLM.

To implement: Create a Go file, e.g. `myTask.go`:

```
package main

import (
    "fmt"
    "time"
)

func main() {
    fmt.Println("Task executed at:", time.Now())
    // Your task logic here
}
```

Then, set the command `go run mytask.go` as the command for the Heroku Scheduler to execute.