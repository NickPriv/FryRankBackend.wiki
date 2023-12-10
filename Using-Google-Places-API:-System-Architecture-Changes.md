# Overview

In order to use Google's Places API, we must change our system architecture. First, take a look at the updated system architecture diagram below.

## System Architecture Diagram

![download](https://github.com/NickPriv/FryRank/assets/13524231/61645979-d536-4da0-bcf0-24aa2626ea85)

# Changes Being Made

## Change 1: Removal of Restaurants Table in the FryRank MongoDB

The Restaurants table in the FryRank MongoDB currently stores all restaurants used by the application. However, by using Google's Places API, we are retrieving restaurant information from this external source, and so have no need to store restaurant information locally.

## Change 2: Replace FryRank Restaurant IDs with Google Restaurant IDs

Because we are using Google's restaurant store instead of our own, the restaurants will have different IDs. Since we have a very small amount of reviews, we can wipe our reviews table and just start creating new ones. This way, all reviews will be associated with Google restaurant IDs, and we don't need to migrate old reviews over (by updating the restaurant ID).

## Change 3: Frontend calls Google's endpoint to get restaurant information

Currently, our frontend calls a FryRank backend endpoint to get restaurant information. Instead, each of those calls for restaurant information will be replaced with a call to the Google Places API.