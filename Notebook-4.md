# Design notebook entry

## Last week's critique

**TODO:** Fill in this part with a summary and reflection on the critque you
received for last week's work. Answer questions such as:  How, specifically, did
the feedback help improve the project? Did the feedback point out or offer
something you hadn't considered? Did it help you make a design decision? Was it 
helpful in addressing the most pressing issues in your project? How will you
incorporate the feedback into your work? Will you change something about the 
design, implementation, or evaluation as a result?

## Description

**TODO:** Fill in this part with information about your work this week:
important design decisions, changes to previous decisions, open questions,
exciting milestones, preliminary results, etc. Feel free to include images
(e.g., a sketch of the design or a screenshot of a running program), links to
code, and any other resources that you think will help clearly convey your
design process.


### NEW FEATURES!
Last week, I implemented ```customChords```. An example of a ```customChords``` is: ```cc1 = (a c e f# g, 2, 8)``` (the inversion, which can be specified by an int < numNotes OR by the note name of the bottom note, is optional). 

This week, I decided to implement ```customNotes```. Instead of specifying an entire chord, complete with the ```noteNames```, optional ```inversion```, and ```duration```, I now allow the user to just declare the ```noteNames``` in the form of ```customNotes```.

The idea for customNotes came from an inconvenience I observed: if a user commonly uses a certain set of notes in a chord, for example, ```a c e f# g```, but wants to change the duration and inversion, the user has to "re-declare" the ```customChords``` each time. It would be useful to have a shorthand for a commonly-used set of notes. Thus, ```customNotes```! 

The user can declare ```customNotes``` very similarly to the way the user can declare ```customChords```. The user declares the ```name_of_customNotes``` ~ ```=``` ~ ```(``` ~ any_number_of_notes ~ ```)``` . (No two ```customChords```and ```customNotes``` can share the same name.) The user can then substitute the ```customNotes``` for any group_of_notes used in the ```customChords```, and alter the inversion and/or duration.

The following is an example input that utilizes ```customNotes``` inside ```customChords```! 

![] (http://i.imgur.com/Nu9KsHQ.png)

# BUGS:

**




**Inconsistencies with enharmonic notes during transposition**

![](http://i.imgur.com/loeXn1N.png)
![](http://i.imgur.com/hmlbdOt.png)

As you can tell from the photos above, c# and db are two ways to describe the "same note" but they produce different chords. I speculate that this is due to the way I assign quality arrays (either sharps, flats,  or ).
When the transposition is ```up``` I assign the ```sharps``` (or ```sharps_eb```) array, but when the individual chord name has a flat, I assign the individual chord the ```flats``` (or ```flats_cf```) array. I need to rethink the logic for assigning these arrays, and letting individual chords override the overall assignment due to transposition direction.



## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

**What questions do you have for your critique partners? How can they best help
you?**

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
