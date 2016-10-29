# Project description

## Motivation

I want to create this language to allow musicians (especially newer musicians) to compose the chordal accompaniment for a song. The chordal accompaniment will be in sheet music form.

## Language domain

I decided to use Java, for now. After discussing the project with Professor Ben, I understand that using Scala would better for parsing. However, I'm much more familiar with Java, and want to at least understand how to build my program in Java before translating it into Scala, if I eventually use Scala. The biggest challenge in terms of Scala is just my unfamiliarity with all the different "data structures" -- case classes, abstract classes, etc. My unfamiliarity with Scala makes it very difficult for me to express what I want to express.

## Language design

This week, I used java to produce the output that LilyPond takes as an input to produce sheet music.

My program currently takes the following information: the clef, key signature, and time signature of the piece. This sets up the basic information about the song.

I also created various arrays to translate from any chord (given its chord root, quality, inversion or root note, and duration) into a syntax that LilyPond can interpret. 

_Method 1_

One design decision I have yet to make is how the user will specify the duration of a note. For people who are more knowledgeable in music, they know that if a song is in 4/4 time and they want to specify half a beat, they will want to have an eighth note. More specifically, in 4/4:
+ the whole note receives 4 beats, 
+ the half note receives 2 beats, 
+ the quarter note receives 1 beat, 
+ the eighth note receives half a beat, and etc. 
Thus, in 4/4 time, if a user wants to specify a measure in which chord A is a quarter note, chord B is an eighth note, chord C is a half note, and chord D is an eighth note, the command would look like this: A4, B8, C2, D8. The "bigger" the integer, the shorter the duration of the note (an eighth note, represented by "8", means 1/8th the duration of the entire measure.)

_Method 2_

However, for people who do not understand what time signatures and quarter notes mean, it might be very unintuitive that a chord with duration "8", as specified above, is actually half the duration of a chord with duration "4". Instead of thinking of duration in terms of the fraction of an entire measure's duration, a user might want to think about duration in the following way, in 4/4 time:
+ a whole note should be represented by 4, because it represents 4 of 4 beats in that measure
+ a half note should be represented by 2, because it represents 2 of 4 beats in that measure
+ a quarter note should be represented by 1, because it represents 1 of 4 beats in that measure
+ an eighth note should be represented by 1/2, because it represents 1/2 of 4 beats in that measure, etc.

_Choose between Method 1 and Method 2, or accommodate both?_ 

Maybe both of these are great, and my language should be flexible enough to accommodate both ways to specify the duration of each note! 

In my language design, I can ask my user to specify which method they'd like to use (I have yet to come up with a good name for both of them). Because LilyPond's input syntax follows the duration specification in Method 1, if the user selects Method 2, I will have to translate the intended durations to the equivalent durations in Method 1. However, this isn't too difficult. For example: 

+ In 4/4 time, Method 1 denotes a whole note "1" and Method 2 denotes a whole note with "4".
+ In 4/4 time, Method 1 denotes a half note "2" and Method 2 denotes a half note with "2".
+ In 4/4 time, Method 1 denotes a quarter note "4" and Method 2 denotes a quarter note with "1".
+ In 4/4 time, Method 1 denotes an eighth note "8" and Method 2 denotes a quarter note with "1/2".
+ (4 in the numerator means that there are 4 beats per measure, 4 in the denominator means that the quarter note receives 1 beat)

+ In 2/4 time, Method 1 denotes a half note "2" and Method 2 denotes a half note with "2".
+ In 2/4 time, Method 1 denotes a quarter note "4" and Method 2 denotes a quarter note with "1".
+ In 2/4 time, Method 1 denotes an eighth note "8" and Method 2 denotes a quarter note with "1/2".
+ (2 in the numerator means that there are 2 beats per measure, 4 in the denominator means that the quarter note receives 1 beat)

As you can see, you can translate a value in Method 2 into its equivalent value in Method 1 by calculating (value / time_signature_denominator).

As of now, I think I will allow the user to choose either, and when parsing, I will do the calculations necessary.

_Current idea for language design_

One problem with LilyPond is that when specifying corresponding lyrics and notes, I don't think LilyPond allows the 
