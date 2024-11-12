## What will happen?
> FryRank launches a new feature, "Best fries near me." With this release, "FryRank has become the defacto source of truth for French Fry searching on the internet," according to The Verge. It allows the user to pull out their phone or device wherever they are, click a single button, and get an ordered list of the best-rated french fries near them. They can see the restaurant, its aggregate score, and how many reviews it has. From there, they can simply click in and view the details for any restaurant or add their own review. An excited user named Sui said, "This is amazing because now wherever I travel, I know where to eat the best fries."

## Use Cases
1. P0: The user can view a list of restaurants near them, with the highest aggregate scores
2. P1: The user can "explore" by picking a different location other than their current location. E.g. "What are the best fries in New York City?"

###Requirements
1. Restaurants with reviews can be queried by location
2. Restaurants should be query-able by aggregate review
3. A new frontend page to show the best fries for a certain location

## Proposed Solution
### How to query restaurants by location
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
// The user's location, or a manually-selected location
Point location = new Point(-73.99171, 40.738868);

// Query all restaurants within 10 miles
NearQuery query = NearQuery.near(location).maxDistance(new Distance(10, Metrics.MILES));

// Get the results
GeoResults<Restaurant> = operations.geoNear(query, Restaurant.class);
```

**Risk**: Restaurant locations can change. To mitigate this risk, each review made will make a new write request to the DB which would overwrite the existing location.

### How to aggregate restaurant scores
Each restaurant will have another `score` field in its collection.

#### Option 1: Update the score field after each review
When the user opens a page for a restaurant's reviews, we have retrieved all reviews for a restaurant and have computed the average score to display to the user.

### New Database Schema
```
{
    location: {
        type: "Point",
        coordinates: [-73.856077, 40.848447]
    },
    id: "someRestaurantId"
}
```