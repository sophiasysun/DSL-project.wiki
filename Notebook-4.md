# Design notebook entry

## Last week's critique

**TODO:** Fill in this part with a summary and reflection on the critque you
received for last week's work. Answer questions such as:  How, specifically, did
the feedback help improve the project? Did the feedback point out or offer
something you hadn't considered? Did it help you make a design decision? Was it 
helpful in addressing the most pressing issues in your project? How will you
incorporate the feedback into your work? Will you change something about the 
design, implementation, or evaluation as a result?

+ One question I asked my group was about choosing how to represent chords after transposition. For example, if the original key signature was ```C Major``` and the user wanted to transpose it up 1 step, would it now be considered ```C# Major``` or ```Db Major```? Daniel and Matthew agreed that it's more intuitive to think of a note as # when transposing up, and b when transposing down. Thus, ```C Major -> up 1``` would assign ```C# Major``` to the song, whereas ```D Major -> down 1``` would assign Db Major to the song. However, when then thought about the case for which the original key has a sharp or flat. 

+ However, when I started coding the assignment, I thought of two edge cases we had not considered. Would it really make sense for ```Gb Major -> up 2``` to lead to ```G# Major```? Wouldn't it make more sense for ```Gb Major -> up 2``` to lead to ```Ab Major```? Likewise, would it really make sense for ```G# Major -> down 2``` to lead to ```Gb Major```? Wouldn't it make more sense for ```G# Major -> down 2``` to lead to ```F# Major```? Thus, I concluded that if the root note of the original key signature didn't have an accidental, the direction of the transposition would determine whether the new chord would have # or b if the new key signature root landed on a black key. However, if the root note of the original key signature has a flat, then regardless of the direction of the transposition, I would iterate through the ```flats``` array to find the new key signature, and vice versa if the root note of the original key signature has a sharp.

+ Code structure: I completely agree with the following comment from Daniel _"[For the Parser class,] I have a couple of thoughts (only if you have time to reorganize the code. If you're more excited about adding features, that's understandable). It seems like you go line by line, and split each line into an array of tokens. You then parse the line by accessing different elements in the array (for example, arr[4].contains("down")), which makes sense. My only concern is that if you later decide to add another keyword to the beginning of a line, you will have to change all of the indices. Also, does this mean that all the lines must have the same structure? I would suggest, instead, storing the tokens in a linked list. Then, each time you check a token, you "consume" it (pop_front, or something similar), and so you are only ever looking at the beginning of the list. This is a somewhat common strategy that we learned about in PLs. It seems especially suited to your language, since you don't need to look very far past the current token you are consuming to know how to parse it. Also, this might make it easier to provide useful parser errors. I would definitely recommend including useful and descriptive error messages, since the domain of your language is for beginners. Some of these could be pretty simple. For example, in your function convertChordQuality, you can add an else case, which throws an error "unrecognized chord quality on line _". Other error messages could include "expected { but got _ instead", or something along those lines."_ I completely agree with this! My Parser code is really messy and not extensible -- I definitely need to think of a more general way to parse the lines of code that don't describe chords. However, this wasn't a priority this week, because I was working on the ```NoteProducer``` class. I'll get to this after I figure out the I/O redirection!


## Description

**TODO:** Fill in this part with information about your work this week:
important design decisions, changes to previous decisions, open questions,
exciting milestones, preliminary results, etc. Feel free to include images
(e.g., a sketch of the design or a screenshot of a running program), links to
code, and any other resources that you think will help clearly convey your
design process.


### NEW FEATURES!

**Custom Chords vs Custom Notes in Custom Chords**

Last week, I implemented ```customChords```. An example of a ```customChords``` is: ```cc1 = (a c e f# g, 2, 8)``` (the inversion, which can be specified by an int < numNotes OR by the note name of the bottom note, is optional). 

This week, I decided to implement ```customNotes```. Instead of specifying an entire chord, complete with the ```noteNames```, optional ```inversion```, and ```duration```, I now allow the user to just declare the ```noteNames``` in the form of ```customNotes```.

The idea for customNotes came from an inconvenience I observed: if a user commonly uses a certain set of notes in a chord, for example, ```a c e f# g```, but wants to change the duration and inversion, the user has to "re-declare" the ```customChords``` each time. It would be useful to have a shorthand for a commonly-used set of notes. Thus, ```customNotes```! 

The user can declare ```customNotes``` very similarly to the way the user can declare ```customChords```. The user declares the ```name_of_customNotes``` ~ ```=``` ~ ```(``` ~ any_number_of_notes ~ ```)``` . (No two ```customChords```and ```customNotes``` can share the same name.) The user can then substitute the ```customNotes``` for any group_of_notes used in the ```customChords```, and alter the inversion and/or duration.

In summary, the user can now declare ```customChords``` by specifying each of the notes in the  ```customChord``` individually, OR the user can declare ```customNotes``` that can be reused in any ```customChord```.

The following is an example input that utilizes ```customNotes``` inside ```customChords```! 

![] (http://i.imgur.com/Nu9KsHQ.png)


**Header**

The user can also now specify ```name_of_song``` ~ ```by``` ~ ```name_of_composer```!


### BUGS:

The following are the bugs I fixed/questions I addressed:  

Edge cases for transposition include: 
+ when the original key has sharps or flats
+ when the new key has sharps or flats
+ when each of the chords has a root with a sharp or flat (either in the original key, in the new key, or both)

Testing:
+ I made sure to start with 3 different types of keys: keys with roots with no accidentals, with sharps, and with flats. 
+ I started at the original key and went up every possible half step and down every possible half step (for ex, up 1, up 2, up 3... up 12, down 1, down 2, down 3... down 12. 

**Inconsistencies with enharmonic notes during transposition**

![](http://i.imgur.com/loeXn1N.png)
![](http://i.imgur.com/hmlbdOt.png)

As you can tell from the photos above, c# and db are two ways to describe the "same note" but they produce different chords. I speculate that this is due to the way I assign quality arrays (either sharps, flats,  or ).
When the transposition is ```up``` I assign the ```sharps``` (or ```sharps_eb```) array, but when the individual chord name has a flat, I assign the individual chord the ```flats``` (or ```flats_cf```) array. I need to rethink the logic for assigning these arrays, and letting individual chords override the overall assignment due to transposition direction.

So far, I've created separate arrays to handle creating chords with enharmonic notes in them. 
+ ```sharps``` contains:      a, a#, b, **c**, c#, d, d#, e, **f**, f#, g, g#
+ ```flats``` contains:       a, bb, **b**, c, db, d, eb, **e**, f, gb, g, ab

However, how would I handle chords with b# instead of c, e# instead of f, cb instead of b, and fb instead of e? I created two other arrays: 
+ ```sharps_eb``` contains:   a, a#, b, **b#**, c#, d, d#, e, **e#**, f#, g, g#
+ ```flats_cf``` contains:    a, bb, **cb**, c, db, d, eb, **fb**, f, gb, g, ab

I also made a list of chords (root & quality) that include b# instead of c, e# instead of f, cb instead of b, and fb instead of e. 

For example:

+ Has e#: c# major, c# dom7, c# maj7, a augmented
+ Has b#: g # major, g# major7, g# dom7, e augmented 
+ Has cb: f diminished (handled by another data strucutre), cb major, ab minor, fb major
+ Has fb: fb major, fb minor, fb dom7, fb dim7, fb maj7, d b minor, bb minor 

I then created ```sharpExceptions``` and ```flatExceptions```:
+ ```sharpExceptions``` are chords (that contain e# and b# instead of f and c) and iterate through ```sharps_eb``` 
+ ```flatExceptions``` are chords (that contain fb and cb instead of e and b) and iterate through ```flats_cf``` 

However, chords with notes that have ```double sharps``` or ```double flats``` are still not accounted for. Thus, I also created ```enharmonicChords``` to account for chords with ```double sharps``` or ```double flats```. 



**Other bugs**

I don't have names for these other bugs, but it took an immense amount of time (~6 hours) to check every single possible transposition. What's really tricky is deciding what ```qualityArray``` to use depending on:

1. the accidental (sharp, flat, or no sharps/no flats) of the original key
2. the direction of the transposition
3. the accidental (sharp, flat, or no sharps/no flats) of the root of each chord

The following image displays an example of an incorrect output: 

![](http://i.imgur.com/I0CpIZB.png)

+ a cis e is incorrect


**Changing implementation of handling inversions specified using note names**

Before changing the implementation, I ran into a lot of bugs when the user specifies transposition and also specifies an inversion for a chord using note names (I'll call a ```noteName-designated inversion``` the ```bottomNote```. Essentially, the challenge lay in using the correct ```qualityArray``` to transpose both the rootNote of the chord and the bottomNote of the chord. My new implementation involves first calculating the relationship between the ```rootNote``` and ```bottomNote``` of each chord, translating the ```noteName-designated inversion``` into an ```integer-designated inversion```, and then using my general function ```shuffleArrayIndex``` to change the order of the notes, regardless of whether the original inversion was a ```noteName-designated inversion``` or an ```integer-designated inversion```.

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**
+ As of now, the user specifies the input file, runs the LilyPondGenerator, and copies the output into LilyBin for the desired sheet music in online and pdf form. The most pressing issue is to use shell scripting to do i/o redirection so that the user can specify the input file and get the LilyPond pdf directly. I think I've almost figured this part out.
+ The next task is to create some sort of "documentation" to teach the user what kinds of input are valid.
+ I've only been testing 3-note chord so far -- I also need to run tests on 4 note chords.

**What questions do you have for your critique partners? How can they best help
you?**
+ As of now, the user can specify ```customNotes``` and ```customChords```. If the user uses transposition, I decided that all the chords that are **not** ```customChords``` will be translated. However, do you think that the notes in the ```customChords``` should also be translated? 

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

About 25 hours...
