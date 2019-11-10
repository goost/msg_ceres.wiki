# msg Code&Create 2019: Meet Snack Go

## Breaking down the problem

To develop a usable prototype as quickly as possible, we split the problem into smaller tasks and prioritized the most important points.

Functionality of each prototype:

1. Setting a vote and resetting the election
1. Adding a new location
1. Switching the election group
1. Entering another group
1. Adding a new group

## Mockup

First we had a more complicated design in mind with multiple views.
We then settled on a design that is centered around the current election of the most recently chosen group.
This simplified the implementation and we believe that the UX is also better.

![Picture of mockup]()

## Choice of Framework

Flutter because of its cross-platform capabilities (Android, iOS and PWA).
According to [The State of the Octoverse](https://octoverse.github.com/) Flutter had the third most contributors in the past year.

## Implementation

## Demo

![Screenshot of application prototype]()

## Project enhancements

- Change `dynamic` `dataConvertedToJSON` to `Object`
- Notification feature
- Automatic election creation and end time

## Enhancements to the API

- Enable CORS via HTTP response header
- The `PUT` API endpoints should allow to only amend one attribute. At the moment all attributes need to be defined. To change one attribute, the others first have to be requested via GET and then reset in the PUT request.
- There are two endpoints for adding a user to a group
- What is the difference between _lunch locations_ and _choices_? Are _lunch locations_ automatically added as _choices_ when a new election is created?