## Marwan (Scrum Master)

I implemented the whole login flow and navigation. It was OK. Maybe working without the Firebase implementation was a bit rough (we could not have an interface yet due to many coming changes). My first time as a Scrum Master was hard (I am a bit shy and talking to people is a bit hard sometimes). I aim to get better next time.

## Guillaume

pain.

Work on the database skeleton and implement the firebase realtime database and firebase storage along
with image caching and pooling to prevent refetching multiple time a single reference. Also create utilities
for permissions utilities, and camera intent creation. Finally implement the UI to create new challenges. Add
testing for all of that and setup the emulator to the CI.

## Dario

Worked on the Leaderboard UI using Compose, which took longer than expected. Tests were easily done using the Compose testing API. I expected to integrate the leaderboard with our current Firebase architecture but it was not possible so we stuck with mock users. It will be integrated in the following sprints.

## Kish

Worked on the Homescreen UI. Took a bit longer than expected since I was just starting out with compose. Added tests for the UI using the compose testing API. Firebase integration to fetch the challenges was not possible so used mock data instead.

## Alban

I worked on the UI to submit a guess, had way more issues with Jetpack Compose than expected, which took a very long time to fix. I don't know if it's my computer or if it's the case for everyone but everything runs really slowly which makes it really hard to work on. I also added the part that computes the points given two position, there isn't that much code but most of the time was spent researching the best way to do it. I also had to come up with tests for this part but they are pretty subjective and reflect what I think the point calculating function should look like, not that there is any other way to do it. I tried to write the code of the function in such a way that we can easily tweak it later.

## Nicolas

Worked on the integration of Google Maps into the application. The application is now able to retrieve the live location of the user, which is displayed as a blue dot on the map. By clicking on an appropriate button, the view becomes centered at the place where the user is currently at.
Also, I implemented the displaying of relevant events on the map that are important for playing the game. The events are displayed on the maps as pins. After clicking on a pin, the user can now see the cyan square representing mocked challenge image (that will be fetched from the database), along with the expiry date for the challenge. Implemented the data structure class for the marker placement on the map. Wrote tests for the Google Maps by using uiautomator.