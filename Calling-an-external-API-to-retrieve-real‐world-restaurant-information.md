## Overview

Our application should allow users to select any real-world restaurant to review, rather than relying on a pre-set list of restaurants existing within our application. Therefore, our application must be able to call an external service to retrieve real-world restaurant information. The rest of this document outlines some options for restaurant retrieval, and proposes which one to use.

## Options

### 1. Google Places API
[Google Places API](https://developers.google.com/maps/documentation/places/web-service/overview) is a service offered by Google to retrieve place data. It contains the same place data that you would find in Google Maps. 

The use of the word "Place" indicates the broadness of the location data stored here, and as a restaurant-reviewing application, we only care about a subset of that information. Helpfully, Google classifies places into [many different categories](https://developers.google.com/maps/documentation/places/web-service/supported_types), and we can request to only search places of `type: restaurant`.

#### How do we call Google Places API?
