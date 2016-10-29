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

**What constitutes a program in your language?**

**What happens when a program runs?**

*What kinds of input might a program take, and what kinds of output might it produce?**

**Are there data or control structures that you know will be useful?**

**What kinds of things might go wrong in a program in this domain (e.g., syntax errors, compile-time errors, run-time errors)? How might you design your language to prevent such errors or to clearly communicate the results of errors to the user?**


