# Project description

## Motivation

**Why is this project useful or interesting? What problem are you trying to address?**

Many people who love music and want to play the piano accompaniment for a song cannot read chord sheets, but can read sheet music. My project would meet the need of those who want chords to be presented in the form of notes on a musical staff, instead of in the form of a chord sheet. My DSL will allow musicians (especially newer musicians) to create the accompaniment for a song, depicted on sheet music. 

This project is useful for those who usually look up chord sheets, hoping to play the chords on the piano, but struggle with a grasp of music theory that allows them to quickly translate the letters they see in a chord sheet to what they are more accustomed to reading: sheet music.

Right now, to play the accompaniment of a song, a user has to:
+ Look up the chords on a site like https://tabs.ultimate-guitar.com
+ Read the letters and numbers that make up the name of a chord
+ Understand what notes are in a chord, given its name  
+ Figure out how those chords can be played on the piano

With my DSL, the use would be able to directly translate the name of a chord to a "sheet music depiction" of the chord, dictated on a musical staff. 

+ For example, my language would parse the name of the chord given by the user and translate the name of the chord (such as “GDom7”) into its notation on a musical staff (on sheet music). 
+ On the sheet music, the user would see 4 notes representing “G B D F”, which are the notes that make up the “GDom7” chord. 

The users would be able to more quickly play the accompaniment part of a song they like on the piano! Instead of having to search up the chords and try to decipher how to play each chord, my DSL will help them translate the name of the chord to an image of the musical staff with the chord notated on it.  


**Why is a DSL appropriate for your user(s)** 

A DSL would be appropriate for my users because what they lack is the translation from the name of a chord to visualizing 1) the notes that comprise the chord and 2) the intervals between the different notes. Chords are typically described with a the root, quality, and inversion -- which is a language itself. My DSL would parse that input and translate it into a language that a program such as LilyPad would understand. 

The domain specificity of this language is important; this language does not have to perform the function of a general programming language, but what it should do is provide just enough functionality for users to input the name of a chord and as output, see the chord dictated on a musical staff. If the language was not domain specific, the learning curve might be unnecessarily steep for the function/goal of the language, and might involve a lot of unnecessary elements that are unrelated to the user’s goals.  

My DSL addresses the need because it translates from the name of a musical chord to a visual display of the chord mapped onto sheet music. The chord is in the form of sheet music, which is a better representation of a chord than the "name" of the chord, which is what traditional chord sheets offer. This output that my DSL offers is a more accessible and readable version of chord sheets that the user would otherwise have to struggle to read and understand before he/she can play the chord on the piano. My DSL will hopefully help people find chord sheets more accessible! 

This project matters to me because I am fortunate to have perfect pitch, so it’s always been very easy for me to hear music and know how to play the melody and accompaniment on the piano. I also compose / arrange music using MuseScore, which is a free and relatively-intuitive software. However, I’m always thinking of composing tools for people who can read simple sheet music but do not have the musical theory background that I’ve been fortunate to develop. I think about people like my mom, who can read basic piano sheet music, but cannot read chord sheets (which only display the name and inversion of chords). This requires a much greater understanding of key signatures and intervals because the user is given the name of the chord and must infer the notes in a chord, whereas reading basic piano sheet music just requires pressing all the keys that the sheet music indicates.
 

What is the domain that this language addresses, and why is the domain useful? Who will benefit from this language? Are there any other DSLs for this domain? If so, what are they, and how might they influence your language design and implementation?


## Language domain

I decided to use Java, for now. After discussing the project with Professor Ben, I understand that using Scala would better for parsing. However, I'm much more familiar with Java, and want to at least understand how to build my program in Java before translating it into Scala, if I eventually use Scala. The biggest challenge in terms of Scala is just my unfamiliarity with all the different "data structures" -- case classes, abstract classes, etc. My unfamiliarity with Scala makes it very difficult for me to express what I want to express.

## Language design

This week, I used java to produce the output that LilyPond takes as an input to produce sheet music.

My program currently takes the following information: the clef, key signature, and time signature of the piece. This sets up the basic information about the song.

I also created various arrays to translate from any chord (given its chord root, quality, inversion or root note, and duration) into a syntax that LilyPond can interpret. 



**Method 1**

One design decision I have yet to make is how the user will specify the duration of a note. For people who are more knowledgeable in music, they know that if a song is in 4/4 time and they want to specify half a beat, they will want to have an eighth note. More specifically, in 4/4:
+ the whole note receives 4 beats, 
+ the half note receives 2 beats, 
+ the quarter note receives 1 beat, 
+ the eighth note receives half a beat, and etc. 
Thus, in 4/4 time, if a user wants to specify a measure in which chord A is a quarter note, chord B is an eighth note, chord C is a half note, and chord D is an eighth note, the command would look like this: A4, B8, C2, D8. The "bigger" the integer, the shorter the duration of the note (an eighth note, represented by "8", means 1/8th the duration of the entire measure.)


**Method 2**

However, for people who do not understand what time signatures and quarter notes mean, it might be very unintuitive that a chord with duration "8", as specified above, is actually half the duration of a chord with duration "4". Instead of thinking of duration in terms of the fraction of an entire measure's duration, a user might want to think about duration in the following way, in 4/4 time:
+ a whole note should be represented by 4, because it represents 4 of 4 beats in that measure
+ a half note should be represented by 2, because it represents 2 of 4 beats in that measure
+ a quarter note should be represented by 1, because it represents 1 of 4 beats in that measure
+ an eighth note should be represented by 1/2, because it represents 1/2 of 4 beats in that measure, etc.


**Choose between Method 1 and Method 2, or accommodate both?**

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


**Current idea for language design**

One problem with LilyPond is that when specifying corresponding lyrics and notes, I don't think LilyPond allows more than one word per note/chord. This might prove to be a problem if the user wants to print sheet music that has more than one word per note/chord. However, I think that if the user specified multiple words with underscores between them, the user might be able to trick LilyPond into thinking that it's all one word. I'll do more research into how LilyPond would handle this. So far, a useful tool has been this site: http://lilybin.com/, which puts LilyPond input code and output side by side and compiles the sheet music whenever you'd like it to! 

**Problem**

My original idea was to have the user submit a text file, with each chord name (and optional corresponding lyrics) on a different line. I wanted the user to just be able to copy/paste chord names from a chord sheet. However, this might be a bad idea for several reasons. First of all, this means that my parser would have to understand a lot of different possible ways of expressing a chord. Second of all, this also means that this project would have a very, very limited language design aspect. 


**Solution**

As of now, the following is my idea for the instructions for writing the input txt file:


> "Clef", "SongKey", "SongQuality", "timeSignatureTop/timeSignatureBottom", "Method 1"

> ["ChordRoot" "ChordQuality" {ChordInversion | BottomNote} "ChordDuration"]*


The first line of the txt file must contain all the information specified.

The second line of the chord is more flexible. The user must specify the chord root, chord quality, and chord duration. However, the user can either specify ChordInversion OR specify BottomNote, which are two different representations for the inversion of chord, or neither. The user cannot specify both ChordInversion and BottomNote (it's redundant information).

Given that {ChordInversion | BottomNote} are optional, and the information following it, ChordDuration, is not optional, I thought it might be easier to have the order of the input be:

> ["ChordRoot" "ChordQuality" "ChordDuration" {ChordInversion | BottomNote}], 

which would make it easier to parse. 

However, intuitively, chord are usually represented with information in order of:

> ["ChordRoot" "ChordQuality" {ChordInversion | BottomNote} "ChordDuration"], 

so this would be a more intuitive input.


**Sample valid input for one measure of music**

> Treble, G Major, 4/4, 1

> g major 2
> G Major b 8
> D Major 2 8
> A minor E 4

As you can tell, I can accept strings regardless of whether they contain upper case or lower case letters. This is because I can just call "toLowerCase()" on any input string.


**Next steps**

Right now, my program will be able to accept a txt file, parse it, and output a txt file with LilyPond syntax. The user would have to download LilyPond and copy paste the outputted txt file into LilyPond. That's easy to do , but definitely still a hassle. It would be AWESOME to be able to embed my program in a website, where the user would be able to upload a txt file, and then download both the outputted txt file and a pdf of the LilyPond-generated sheet music!!! I might also want LilyPond to display not only the chords, but also the names of the chords as text in the sheet music? However, this should be pretty easy to do. 
