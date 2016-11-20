# Design notebook entry

## Last week's critique

**TODO:** Fill in this part with a summary and reflection on the critique you
received for last week's work. Answer questions such as:  How, specifically, did
the feedback help improve the project? Did the feedback point out or offer
something you hadn't considered? Did it help you make a design decision? Was it 
helpful in addressing the most pressing issues in your project? How will you
incorporate the feedback into your work? Will you change something about the 
design, implementation, or evaluation as a result?

+ I really like this piece of feedback from Matthew! 

>Your idea of transpositions is really nice. It is intuitive to specify the root key and then specify the designated key. As another idea, maybe you can specify a specific interval to increase or decrease. 

+ I think he's entirely correct -- this design change would allow for flexibility for the user; some find it easier to specify the original and new keys, and others find it easier to specify the interval to change the key. Parsing the original/new keys is actually more difficult than parsing the interval to change the key, especially given the way I designed the parsing and interpretation of the relationship between the original and new keys. The challenge now is: what would be the most intuitive way for the user to express wanting to move the key up / down a certain number of half steps? The first options I considered were the following (I want the syntax to be simple, intuitive, and as similar/analogous as possible to the syntax for specifying an original and new key). **I would really appreciate feedback regarding this design decision!** (Daniel says he likes 3rd and 4th options.)

For comparison, this is how I currently have the user specifying the original/new keys: 
> bass'', c major -> d major, 3 4 

Ideas for specifying the new key as a number of half steps above/below the original key:

> bass'', c major -> ^ 2, 3 4 

> bass'', c major -> v 2, 3 4 

> bass'', c major -> up 2, 3 4 

> bass'', c major -> down 2, 3 4 

> bass'', c major -> > 2, 3 4 

> bass'', c major -> < 2, 3 4 

+ I also appreciate Matthew's comment about declaring chords. I think I'd like the user to be able to specify a new chord at any point of the song, and be able to reference it by name in any verse of the song. Matthew suggested surrounding the notes with { }, but since the chords in each verse are surrounded by {}, I think it would be easier for my parser, and more intuitive for the user, if I surrounded the notes in the chord with () instead. For example, the user could specify ```C9 = (C E G B D)``` and be able to use it later. I'm faced with another a design decision now: should the user have to specify ```C9_1``` for ```(E G B D C)```, which is the 1st inversion of ```C9```? Or, instead of having to declare an entirely new chord, should I give the user an option to specify the inversion of the chord, like I do with every other chord they can specify? I'm leaning towards the latter, for simplicity. **Daniel, what do you think?**

## Description

**TODO:** Fill in this part with information about your work this week:
important design decisions, changes to previous decisions, open questions,
exciting milestones, preliminary results, etc. Feel free to include images
(e.g., a sketch of the design or a screenshot of a running program), links to
code, and any other resources that you think will help clearly convey your
design process.

+ During class, my critique group tried out my DSL! We learned that there are random errors for certain chords that are specified, so I'm going to test my code more and find out patterns in when errors occurs, so I can start addressing them.
+ During class on Monday, I made some changes, and now my DSL can parse ```reference_verse``` instead of just ```declare_verse```. ```declare_verse``` are blocks of code in the DSL where the user declares a new verse of a song by designating its name, followed by ```{```, followed by a list of chords, followed by ```}``` to close that declaration. ```reference_verse``` are verses that have already been declared, but appear in the text file because the user wants to insert that section of music again without having to specify all the chords that are in that verse. 
+ My next tasks are to be able to parse strings to replace ```#``` in strings with ```sharps``` and ```b``` with ```flats```.
+ My critique group also asked about how they could specify dotted notes. I'll do some research on LilyPond and figure that out. 
+ My critique group also asked about how the user could specify the octave of a piece. We played around with LilyPond and figured out how to do it in their input syntax, and I will add that as another parameter for the user to be able to specify (and I'll choose a default octave if it's not specified by the user). This now works for any number of octaves, and for both treble and bass clef!
+ I cleaned up my code, adding new classes to de-clutter the ```NoteProducer``` class.
+ I added a functionality -- the ability to specify/declare and reference custom chords! These are chords that are declared inside any verse, and once they are declared, the user can call them, by their name, in any other verse. As of now, I've written my code so that it can handle multi-word Verse/Section names and multi-word custom chord names.


** I'd like to describe some of the syntax options of my language!
![](http://i.imgur.com/mfzPyMy.png)

**Lines 1-3 describe the different elements a user can specify in the header.**
+ Basic: ```clef```, ```root``` ```quality```, ```timeSignatureNumBeats``` ```timeSignatureType```
+ The user can specify the octave: ```'``` for one octave above the default, ```,``` for one octave below the default.
+ The user can specify transposition in 2 ways. The user can specify the old and new key signature using ```oldRoot oldQuality -> newRoot newQuality.``` Or, the user can specify the number of half steps to move from the original key signature using ```oldRoot oldQuality -> (up|down) int```.

**Section names**
+ Each time the user specifies a section of chords, the user must give it a name (for example, ```Verse 1```, ```Section2```, ```Chorus```, etc). Once a section is *declared*, it can be *referenced* later, by name, and the song will append all the chords in that section of music without the user having to specify all the chords in that section again. Sections cannot be embedded within each other, though.

**Custom chords**
+ The user can also specify custom chords, using ```name_of_chord = (list_of_notes, optional_inversion, duration)```. One defined/declared/created, the chord can be referenced and used in any later section of the music.


And here is an example of the input txt file, and corresponding output txt file that I upload to LilyBin to produce the sheet music!!

![](http://i.imgur.com/OktjnVL.png)

![](https://i.imgur.com/Q9FDybP.png)


## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**
+ I have one small implementation issue left, and that's to account for chords that might not be able to be generated by my algorithm (certain 7th chords, because of double flat / double sharp properties, would be difficult to generate). I also sometimes get random IndexOutOfBounds errors, but haven't been able to understand when exactly these errors occur.
+ I'm also wondering if I should let the user be able to specify sus chords in the same way that the user can specify major/minor/maj7/etc chords, or whether the user should just specify those chords as custom chords. 
+ I'm evaluating my design and implementation by showing a demo of my DSL to people who might use the DSL. I explain the syntax rules of my DSL, and ask them to provide feedback regarding whether my design decisions are effective and intuitive. 

**What questions do you have for your critique partners? How can they best help
you?**
+ I've included questions in the sections above about different design decisions. The first question is regarding how the user should specify different octaves above and below the default octave respective to the chosen clef. The second question is regarding how the user should specify inversions and durations for a custom chord. For example, if the user specifies ```chord1_8 = (a c e f, 8)``` but then later wants a chord with the exact same notes, but have a different duration, should the user specify an entirely different chord, such as ```chord1_4 = (a c e f, 4)``` ? Or should the user be able to specify the notes in a certain chord, using ```chord1 = (a c e f)``` and then specify ```chord1_8 = chord1, 8``` and ```chord1_4 = chord1, 4``` when using the notes in ```chord1``` later? Should the user even have to say ```chord1_8 = chord1, 8``` and ```chord1_4 = chord1, 4``` or should writing ```chord1, 8``` and ```chord1, 4```?

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
~8 hours
