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