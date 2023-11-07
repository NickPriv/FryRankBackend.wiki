## Overview

Our application should allow users to select any real-world restaurant to review, rather than relying on a pre-set list of restaurants existing within our application. Therefore, our application must be able to call an external service to retrieve real-world restaurant information. The rest of this document outlines some options for restaurant retrieval, and proposes which one to use.

## Options

### 1. Google Places API
[Google Places API](https://developers.google.com/maps/documentation/places/web-service/overview) is a service offered by Google to retrieve place data. It contains the same place data that you would find in Google Maps. 

The use of the word "Place" indicates the broadness of the location data stored here, and as a restaurant-reviewing application, we only care about a subset of that information. Helpfully, Google classifies places into [many different categories](https://developers.google.com/maps/documentation/places/web-service/supported_types), and we can request to only search places of `type: restaurant`.

#### How do we call Google Places API?

##### a. Text Search: Searching for a specific restaurant

The following is a request for at most ten results for a restaurant named McDonald's on Uncle Sam Street in Houston. The result returned will comply with the `FieldMask` by only returning the `displayName` and `formattedAddress` fields. This sort of request can be used to search for a restaurant.
```
curl -X POST -d '{
  "textQuery" : "McDonald's Uncle Sam Street Houston",
  "maxResultCount": 10,
  "includedType":"restaurant",
}' \
-H 'Content-Type: application/json' -H 'X-Goog-Api-Key: API_KEY' \
-H 'X-Goog-FieldMask: places.displayName,places.formattedAddress' \
'https://places.googleapis.com/v1/places:searchText'
```

[Text search on Google's website](https://developers.google.com/maps/documentation/places/web-service/text-search)

##### b. Nearby Search: Displaying the closest restaurants to the user's location

The following request returns the first ten restaurants located most close to the user's location, specified as latitude and longitude. *Note: we will need to be able to retrieve the user's location from their browser in order to do this.*

```
curl -X POST -d '{
  "includedTypes": ["restaurant"],
  "maxResultCount": 10,
  "locationRestriction": {
    "circle": {
      "center": {
        "latitude": 37.7937,
        "longitude": -122.3965},
      "radius": 500.0
    }
  }
}' \
-H 'Content-Type: application/json' -H "X-Goog-Api-Key: API_KEY" \
-H 'X-Goog-FieldMask: places.displayName,places.formattedAddress' \
https://places.googleapis.com/v1/places:searchNearby
```

[Nearby search on Google's website](https://developers.google.com/maps/documentation/places/web-service/nearby-search)

##### c. Place Details: Getting all details for a place

The following is a request for place details, given a place's ID.

```
curl -X GET -H 'Content-Type: application/json' \
-H "X-Goog-Api-Key: API_KEY" \
-H "X-Goog-FieldMask: displayName,formattedAddress" \
https://places.googleapis.com/v1/places/ChIJj61dQgK6j4AR4GeTYWZsKWw
```

We can select in our FieldMask as many of the place's details we want to show. At this point, we only care about the name and address -- these are the details we display on the restaurant's reviews page. All of the place fields can be seen [here](https://developers.google.com/maps/documentation/places/web-service/reference/rest/v1/places).

[Place details on Google's website](https://developers.google.com/maps/documentation/places/web-service/place-details)

#### One more thing: API Keys

For authentication and billing purposes, Google requires that we register to get an assigned API Key. This key is used in all of our requests, so Google knows they are coming from our application. Additionally, if we pass a threshold of usage, then Google will bill us :)

We don't want other people to use our API key. Therefore, Google provides instructions for restricting usage of the API key to certain addresses owned by our application. All details below on Google's website.

[API Keys on Google's website](https://developers.google.com/maps/documentation/javascript/get-api-key)

### 2. Yelp Fusion API

#### How do we call Yelp Fusion API?

##### a. Search Businesses: Searching for a specific restaurant

The following request returns the twenty best-matching restaurants matching the location `2nd Amendment Pl Dallas` and term `McDonald's`. This request can be used when the user searches for a specific restaurant.
 
```
curl --request GET \
     --url 'https://api.yelp.com/v3/businesses/search?location=2nd%20Amendment%20Pl%20Dallas&term=McDonald%27s&categories=restaurants&sort_by=best_match&limit=20' \
     --header 'Authorization: API_KEY' \
     --header 'accept: application/json'
```

[Business search on Yelp's website](https://docs.developer.yelp.com/reference/v3_business_search)

##### b. Search businesses: Using the same API, but to get nearby restaurants

The following request returns the twenty closest restaurants to the specified latitute and longitude. This request would be used to display nearby restaurants to review.

```
curl --request GET \
     --url 'https://api.yelp.com/v3/businesses/search?latitude=37.7937&longitude=-122.3965&radius=40000&categories=restaurants&sort_by=best_match&limit=20' \
     --header 'Authorization: API_KEY' \
     --header 'accept: application/json'
```

The `radius` field allows specifying a maximum radius. In this case, the request is using the maximum radius of 40,000 meters, or about 25 miles.

##### c. Business details: Getting details for a specific restaurant

The following request gets details for a business with the specified ID.

```
curl --request GET \
     --url https://api.yelp.com/v3/businesses/sljkh378ysajkhd \
     --header 'Authorization: API_KEY' \
     --header 'accept: application/json'
```

We care about two fields returned: `name` and `location` (`location` contains different address components as subfields). It is not immediately clear how we can create a field mask like Google provides. There is a long list of data returned by this API, and it's possible that we get a large response even when we only care about the two aforementioned fields.

[Business details on Yelp's website](https://docs.developer.yelp.com/reference/v3_business_info)

#### How do API Keys work?

We register on Yelp's website and enter app information.

[API Key details on Yelp's website](https://docs.developer.yelp.com/docs/fusion-authentication)

## The preferred option

Google Places API may be slightly better adapted to our use case, for the following reasons:

1. Field masking: We can tell Google to only return specific fields that we care about. This reduces the load of the API call.
2. Request body: Google allows us to add request details to a request body (JSON object), whereas Yelp only allows us to create a query string. It will be easier to create and manipulate a JSON object than it would be to do so for a query string.
3. Additional Google integrations in the future: We may eventually want to set up user accounts on our website. Google allows third party websites to enable logins with Google. It would be simpler to have integrations with Google for place and account details.