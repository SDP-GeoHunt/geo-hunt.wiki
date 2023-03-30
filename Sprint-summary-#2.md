# Dario (Scrum Master)

Worked on implementing the follow feature on Firebase and in the client-side code. I expected the setup on Firebase to take some time but it ended up being quick. The real problems arose when testing with the emulator and trying to implement batched writing, which would require a full restructuration (issue [#88](https://github.com/SDP-GeoHunt/geo-hunt/issues/88)).

The team overall did well and was reactive, both before, during and after the standup meetings, and especially at the end of the sprint. There was no particular issue raised during the sprint.

# Marwan

Worked on the profile page using Compose. It was pretty straightforward except some issue with testing on my part (with the CI). I passed a lot of time struggling to start the firebase emulator on my own machine. Wrote tests, added integration of the user with the database so it's pretty cool 👍

# Alban

I worked on the active hunt screen using Compose. No real issue as the interface is already in place. There may be problems in the future with i18n as I used composed strings and couldn't find a way to use string resources. I also made the decision to fit the image on the screen by distorting (if necessary) it which may also cause problems later if we don't agree on some image format/size standard. Overall everything took the time that was expected, except maybe linking with firebase was way faster than initially expected.

# Guillaume

I worked on the challenge view that enables the user to view a specific challenge. I have also created a page to view an image that supports zoom gesture. A lot of these features a not implemented in the backend and as such are not linked at all.

# Kishlay

I spent a good amount of time to connect the Home Screen to firebase but I kept on running into errors regarding location.  To avoid spending my entire time of the sprint on one task, I decided to work on the other user story and finishing that. I worked on the claiming a challenge functionality. That included the UI to click photos and take user’s location as input and uploading it to Firebase. The firebase upload took a fair bit of time but now works as expected.

# Nicolas

During this sprint, I focused on two main tasks. Firstly, I successfully migrated the Google Maps implementation from a fragment-oriented approach to Jetpack Compose, which has resulted in a more streamlined and efficient implementation. Additionally, I implemented the ability to "like" challenges within our Firebase backend and integrated this functionality into the challenge page's like button. I passed a lot of time struggling on problems regarding the connection between the firebase and the like button.
