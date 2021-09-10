### Music behaviour

Specific areas of the map will play different music. As the player moves between areas, the current music will fade out and the new music will fade in.

### Ambience behaviour

Similar to how music works, areas of the map will play different ambient noises. The game will randomly pick from a list of noises to play at random times.

### Technical details

Music and ambient areas will be defined by trigger areas (separate trigger areas for music and ambience). When the player enters a trigger area, the music/ambience in that area will begin to play. To account for the case where trigger areas may be contained within other trigger areas, when the player exits a trigger area, the game will check if they are still in a trigger area and begin playing that area's music/ambience.

### Music tracks

Currently implemented tracks:

* Beach / forest
* Neighbourhood / summit climb

Planned tracks:

* Intro
* Ball descent