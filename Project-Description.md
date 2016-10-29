# Project description

## Motivation

**Why is this project useful or interesting? What problem are you trying to address?**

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


**Why is a DSL appropriate for your user(s)?** 

A DSL would be appropriate for my users because what they lack is the translation from the name of a chord to visualizing 1) the notes that comprise the chord and 2) the intervals between the different notes. Chords are typically described with a the root, quality, and inversion -- which is a language itself. My DSL would parse that input and translate it into a language that a program such as LilyPad would understand. 

The domain specificity of this language is important; this language does not have to perform the function of a general programming language, but what it should do is provide just enough functionality for users to input the name of a chord and as output, see the chord dictated on a musical staff. If the language was not domain specific, the learning curve might be unnecessarily steep for the function/goal of the language, and might involve a lot of unnecessary elements that are unrelated to the user’s goals.  

My DSL addresses the need because it translates from the name of a musical chord to a visual display of the chord mapped onto sheet music. The chord is in the form of sheet music, which is a better representation of a chord than the "name" of the chord, which is what traditional chord sheets offer. This output that my DSL offers is a more accessible and readable version of chord sheets that the user would otherwise have to struggle to read and understand before he/she can play the chord on the piano. My DSL will hopefully help people find chord sheets more accessible! 

This project matters to me because I am fortunate to have perfect pitch, so it’s always been very easy for me to hear music and know how to play the melody and accompaniment on the piano. I also compose / arrange music using MuseScore, which is a free and relatively-intuitive software. However, I’m always thinking of composing tools for people who can read simple sheet music but do not have the musical theory background that I’ve been fortunate to develop. I think about people like my mom, who can read basic piano sheet music, but cannot read chord sheets (which only display the name and inversion of chords). This requires a much greater understanding of key signatures and intervals because the user is given the name of the chord and must infer the notes in a chord, whereas reading basic piano sheet music just requires pressing all the keys that the sheet music indicates.
 

## Language domain

**What is the domain that this language addresses, and why is the domain useful?**

The domain is sheet music generation.

**Who will benefit from this language?**

Many people who love music and want to play the piano accompaniment for a song cannot read chord sheets, but can read sheet music. My project would meet the need of those who want chords to be presented in the form of notes on a musical staff, instead of in the form of a chord sheet. My DSL will allow musicians (especially newer musicians) to create the accompaniment for a song, depicted on sheet music. 

**Are there any other DSLs for this domain? If so, what are they, and how might they influence your language design and implementation?**

The other DSLs in this domain are LilyPond and MuseScore. However, both of these languages require the user to specific all the specific notes that you want in the sheet music. However, that is a barrier for my users, who don't know enough music theory to understand which specific notes comprise a chord. 

However, LilyPond is a great program, and will be very useful to my DSL. LilyPond takes a "programming code"-like input and outputs sheet music.

## Language design

**If you had to capture your DSL's design in one sentence, what would it be?**

Specify chords that will be transcribed into sheet music! 

**What constitutes a program in your language?**

The following describes the evolution of my ideas for what constitutes a program in my language.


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


**What happens when a program runs?**

The first line of the program will be parsed, and information provided by these strings will be saved as variables.

Then, the program reads parses every line of the txt file. Each line represents information about one chord. I will have some sort of array that contains all the possible notes in a chord. The array starts with A, and each note is a half step apart: 
A A# Ab B B# Bb C C# Cb D D# Db E Eb F F# G G# Gb 
Index 0: A
Index 1: A# / Bb
Index 2: B 
Index 3: B# / C 
Index 4: C# / Db
Index 5: D 
Index 6: D# / Eb
Index 7: E
Index 8: F
Index 9: F# / Gb
Index 10: G
Index 11: G# / Ab

My program takes the root of the chord and the quality of the chord and finds the notes that are in this chord. If the input specifies the root but not the quality of the chord, then I know that a lower case root represents a minor chord with that root, and an upper case root represents a major chord with that root. For example, that means that the input string BMin is the same chord as b. 

All chords of the same quality (Major, minor, diminished, augmented, diminished 7th, Dominant 7th, Major 7th, etc) are composed of notes that are the same interval apart. For example, an A major chord is A C# E, and a C major chord is C E G. As you can see from the array above, 
A = index 0, 
C# = index 4, 
E = index 7, 
and 
C = index 3,
E = index 7, 
G = index 10. 

As you can tell, the difference between the first note and the second note is 7-3 = 4-0 = 4 half steps.
The difference between the second note and the third note is 10-7 = 7-4 = 3 half steps. I will tell my program what set of intervals are between the different notes depending on the quality of the chord, and it will return the notes that are in the chord!!
Then, the program would look at what inversion was specified (and if there was no inversion, assume a root position of the chord), and rearrange the order of the notes in the chord accordingly.

Then the program compiles my DSL into a LilyPond program/code, 
and LilyPond actually creates the sheet music for the user based on the notes and the order of the notes generated by my program. LilyPond then does all the hard work of displaying the notes.

*What kinds of input might a program take, and what kinds of output might it produce?**

The program will take a txt file. My program will generate a txt file that represents code in LilyPond syntax. Then, the program will output sheet music!

**Are there data or control structures that you know will be useful?**

I don't think this program will require a lot of if statements or for loops. However, it could be really interesting to have various states represent different sections of music, such as the chorus, the verses, etc. It might be useful to be able to jump to different sections of the input txt file so that the user can describe when he/she wants a section to be repeated. This helps the user avoid needing to copy and paste sections of code.

The user might be able to wrap sections of code in curly brackets. For example, the following code would execute sequentially until Verse2 ends. Then, the code will jump back to Chorus, execute the code in chorus, and then jump back down to Verse3.

> Verse1 {
> G Major 4
> C major 4
> }

> Chorus {
> D Major 4
> C minor 4
> }

> Verse2 {
> F Major 4
> D major 4
> }

> Chorus

> Verse3 {
> E Major 4
> G major 4
> }




**What kinds of things might go wrong in a program in this domain (e.g., syntax errors, compile-time errors, run-time errors)? How might you design your language to prevent such errors or to clearly communicate the results of errors to the user?**


There are ways to express a chord that may be outside of what I'm programming my parser to be able to understand. For example, I am parsing "Maj" and "Major" as a major chord. However, it's possible that a non-standard input might be "MAJOR" or "MAJ" or "Maj." My program could suggest a few possible key words that can replace the input, and tell the user which line threw an error. 

It's also possible that the chord sheet proposes a chord that doesn't exist (typo). The user might copy/paste
in the name of a chord such as T Major with an inversion of 6/2. In this case, the program doesn't recognize T as a possible root, and it would return that in an error message.

It is also possible that the note a user optionally chooses to be the bottom note in a chord doesn't exist in that chord. If that's the case, I would return an error message that specifies that.

