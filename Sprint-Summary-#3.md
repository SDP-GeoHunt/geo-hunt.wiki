## Guillaume (Scrum Master)
This sprint I have added a script to populate the database with real data from open-street map and automatically push it to the database. I have also perform a lot of refactor on the code to make the process of expanding the database less error prone for the future. Finally I have linked many features together and started removing mock data from the application.

## Marwan
During this sprint, I added profile pictures and a profile edit page. Works seamlessly, in real time with the database. It’s perfect 

## Dario
Worked on enabling local on-disk caching and displaying network connectivity state. The initial plan was to use Room, but during the sprint it was mentioned to me that Firebase already provides local persistence out of the box, and so I stuck with Firebase's implementation. I struggled a lot on testing Kotlin flows, especially since the network monitor's connectivity flow is infinite, and there is no easy solution to add timeouts in JUnit tests. Collecting the flow made the CI hang until it timed out.

## JustNick
During this sprint, I worked first on implementing changes to the "like" button. Specifically, I needed to change how information about each like is stored in Firebase. I spent a considerable amount of time trying to link the button to Firebase, but eventually managed to complete the task.

Afterwards, I worked on clustering Google Maps markers, which proved to be challenging. One major issue was the lack of official support for displaying an InfoWindow for a clusterable marker. I spent a significant amount of time on this problem because the official library example code for integrating clustering into Google Maps was incorrect; it added the same marker twice as both a clusterable and unclusterable version to the map.

Initially, I assumed that the official library code example must be correct, but after some investigation, I discovered an open issue  (#283) in the android-maps-compose library that was directly related to my problems. Based on this information, I adjusted my implementation of the InfoWindow by using a workaround, which enabled me to finally complete the task.

## Kish
Worked on push notifications and tried different methods, including Cloud Messaging (legacy) and FCM but couldn’t figure out a way to do it without writing code on the server using Cloud Functions.

## Alban
During this sprint I worked on making challenges more customizable on creation. I added the notion of challenge difficulty and enhanced the challenge creation UI to allow the user to chose the difficulty. The user now also has the possibility to chose the expiration date of the challenge by selecting a date on a date picker I picked from the internet (the Materials Date Picker wasn't released, it might be a good idea to switch if it becomes available). Everything went pretty smoothly even though there were some problems with the code base. Overall everything took the time expected, except maybe integrating my UI to the already existing one where Guillaume helped me which made it very fast.