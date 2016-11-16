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

+ During class, my critique group tried out my DSL! We learned that there are random errors for certain chords that are specified, so I'm going to 
+ During class on Monday, I made some changes, and now my DSL can parse reference_verse instead of just declare_verse. declare_verse are blocks of code in the DSL where the user declares a new verse of a song by designating its name, followed by {, followed by a list of chords, followed by } to close that declaration. reference_verse are verses that have already been declared, but appear in the text file because the user wants to insert that section of music again without having to specify all the chords that are in that verse. 
+ My next tasks are to be able to parse strings to replace "#" in strings with "sharps" and "b" with "flats".
+ My critique group also asked about how they could specify dotted notes. I'll do some research on LilyPond and figure that out. 
+ My critique group also asked about how the user could specify the octave of a piece. We played around with LilyPond and figured out how to do it in their input syntax, and I will add that as another parameter for the user to be able to specify (and I'll choose a default octave if it's not specified by the user). This now works for any number of octaves, and for both treble and bass clef!
+ I cleaned up my code, adding new classes to de-clutter the NoteProducer class.



## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

**What questions do you have for your critique partners? How can they best help
you?**

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
