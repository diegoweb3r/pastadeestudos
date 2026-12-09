
# Playlist

### Instructions

<p align="justify">

In JavaScript, a set is a list-like structure containing unique values, which can be primitives and/or object references. Unlike an array, a set's elements cannot be accessed by index.

A value cannot be added to a set if it is strictly equal to any of the set's elements.

</p>

```javascript
const set = new Set();
const object = { color: 'lime green' };
const functionallyIdenticalObject = { color: 'lime green' };

set.add(object);
set.add('wow');
set.add(77);

console.log(set.size);
//=> 3

set.add(functionallyIdenticalObject); // added because functionallyIdenticalObject is not strictly equal to object
console.log(set.size);
//=> 4

set.add(77); // not added because 77 is strictly equal to 77
console.log(set.size);
//=> 4
```

<p align="justify">

You can provide an array as an argument when creating a set, and the array's values will become the values of the set, also removing the duplicate values.

</p>

```javascript
const array = [1, 5, 4, 1];
const set = new Set(array); // the set's values become [1, 5, 4]

console.log(set.size);
//=> 3
```

<p align="justify">

To convert a set to an array, you can use Array.from(), which converts an iterable such as a set or a map to an array.

</p>

```javascript
const set = new Set();

set.add(1);
set.add(2);
set.add(3);
set.add(4);

const array = Array.from(set);
console.log(array);
//=> [1, 2, 3, 4]
```

<p align="justify">

Ozan is putting together a playlist for an upcoming roadtrip. He doesn't want to hear the same track more than once, but the playlist has gotten so long that he's having trouble remembering which tracks have already been added.

The API for Ozan's music player only knows how to work with arrays, so he attempts to write some code that uses Array.indexOf() to check for the presence of a track before adding it to the playlist. Unfortunately, his program takes much too long to execute. He needs your help!

Coming to Ozan's aid, you are astonished to find that his playlist contains half a million tracks. Perhaps you know of a different data structure that will allow you to manipulate the playlist more efficiently?

</p>

#### Task 1 - Remove duplicate tracks

<p align="justify">

Implement the removeDuplicates function, which takes a playlist as a parameter and returns a new playlist where all the tracks are unique.

</p>

```javascript
const playlist = [
  'Court and Spark - Joni Mitchell',
  'Big Yellow Taxi - Joni Mitchell',
  'Court and Spark - Joni Mitchell',
];

removeDuplicates(playlist);
//=> ['Court and Spark - Joni Mitchell', 'Big Yellow Taxi - Joni Mitchell']
```

### 💡 Solution

```javascript
export function removeDuplicates(playlist) {
  const set = new Set(playlist);
  playlist = Array.from(set);
  return playlist;
}
```

#### Task 2 - Check if a track exists

<p align="justify">

Implement the hasTrack function, which takes a playlist and a track as parameters and returns a boolean that indicates whether the playlist contains the track.

</p>

```javascript
const playlist = [
  'The Fashion Show - Grace Jones',
  'Dr. Funkenstein - Parliament',
];

hasTrack(playlist, 'Dr. Funkenstein - Parliament');
//=> true

hasTrack(playlist, 'Walking in the Rain - Grace Jones');
//=> false
```

### 💡 Solution

```javascript
export function hasTrack(playlist, track) {
  const set = new Set(playlist);
  return set.has(track);
}
```

#### Task 3 - Add a track

<p align="justify">

Implement the addTrack function, which takes a playlist and a track as parameters and returns a new playlist that includes the track.

</p>

```javascript
const playlist = ['Selma - Bijelo Dugme'];

addTrack(playlist, 'Atomic Dog - George Clinton');
//=> ['Selma - Bijelo Dugme', 'Atomic Dog - George Clinton']

addTrack(playlist, 'Selma - Bijelo Dugme');
//=> ['Selma - Bijelo Dugme', 'Atomic Dog - George Clinton']
```

### 💡 Solution

```javascript
export function addTrack(playlist, track) {
  const set = new Set(playlist);
  set.add(track);
  playlist = Array.from(set);

  return playlist;
}
```

#### Task 4 - Delete a track

<p align="justify">

Implement the deleteTrack function, which takes a playlist and a track as parameters and returns a new playlist that does not include the track.

</p>

```javascript
const playlist = [
  'The Treasure - Fra Lippo Lippi',
  'After the Fall - Klaus Nomi',
];

deleteTrack(playlist, 'The Treasure - Fra Lippo Lippi');
//=> ['After the Fall - Klaus Nomi']

deleteTrack(playlist, 'I Feel the Magic - Belinda Carlisle');
//=> ['After the Fall - Klaus Nomi']
```

### 💡 Solution

```javascript
export function deleteTrack(playlist, track) {
  const set = new Set(playlist);
  set.delete(track);
  playlist = Array.from(set);

  return playlist;
}
```

#### Task 5 - List unique artists

<p align="justify">

Implement the listArtists function, which takes a playlist as a parameter and returns the list of unique artists in the playlist. Note that the names of the tracks are formatted like `<SONG> - <ARTIST>`.

</p>

```javascript
const playlist = [
  'All Mine - Portishead',
  'Sight to Behold - Devendra Banhart',
  'Sour Times - Portishead',
];

listArtists(playlist);
//=> ['Portishead', 'Devendra Banhart']
```

### 💡 Solution

```javascript
export function listArtists(playlist) {
  const set = new Set;
  for (const track of playlist){
    const artist = track.split(" - ");
    set.add(artist[1]); 
  };

  return Array.from(set);
  
}
```
