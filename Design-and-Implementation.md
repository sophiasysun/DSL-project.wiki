# Language design and implementation overview

## Language design. 

Give a high-level overview of your language. Be sure to answer the following questions and note any changes from your original design:

**How does a user write programs in your language (e.g., do they type in commands, use a visual/graphical tool, speak, etc.)?**

The user types commands into a txt file. The commands include 3 types of information:
+ specifications about the time signature/key signature of a piece
+ different sections of the music (verse 1, chorus, verse 2, etc) in order of appearance in the eventual sheet music
+ chords in each section of music

**What is the basic computation that your language performs (i.e., what is the computational model)?**
We learned about 6 basic computational models, and I will comment on how each is possibly relevant to the basic computation that my language performs.

+ Data interpretation: programs describe input. I'd say this is the most relevant to my DSL -- the input txt describes the various chords that will be translated to sheet music. 
+ Decision table: programs describe choices. This doesn't describe my DSL -- the program accommodate the description of choices.
+ Production rule: programs describe conditions & actions. This doesn't describe my DSL -- there are not any conditions or actions. The txt file gets processed from top to bottom, and the input txt file doesn't include conditions or control structures. 
+ State machine: programs describe states & transitions. This is kind of relevant to my DSL -- each section of the song can be described as a "state" and the user has to declare a state before (optionally) referencing it again. For example, if the song includes verse 1, chorus, verse 2, and chorus, verse 3, when the program reaches the 2nd chorus, it will refer to the declaration of chorus after verse 1, execute the chords in the chorus, and jump to verse 3.
+ Dependence graph: programs describe a partial order. Not relevant to my DSL.
+ Constraint satisfaction: programs describe the solution. Not relevant to my DSL.

**What are the basic data structures in your DSL, if any?**
The basic data structures include a "case class" called Verse. I use a LOT of arrays and arraylists to implement the Verse and to build the data structures that calculate which specific notes to output given the name/quality/inversion of a chord.

**How does a the user create and manipulate data?**
The user writes commands in the txt file. The user can also specify specific "custom made" chords, that they can later reference in any section of the music. The user does not manipulate the sheet music directly -- the user only has control over the input txt file.

**What are the basic control structures in your DSL, if any?** 
There are not any basic control structures!

**How does the user specify or manipulate control flow?**
The user can specify when to create a certain section of music, and when to repeat certain previously-declared sections of music. 

**What kind(s) of input does a program in your DSL require?** 
The user types commands into a txt file. The commands include 3 types of information:
+ specifications about the time signature/key signature of a piece
+ different sections of the music (verse 1, chorus, verse 2, etc) in order of appearance in the eventual sheet music
+ chords in each section of music
The input is all text. 

**What kind(s) of output does a program produce?**
The program produces a txt file of LilyPond input syntax. The user can then copy paste contents of the output txt file into a LilyPond program to produce the sheet music representation of their input chords. 

**Error handling: How can programs go wrong, and how does your language communicate those errors to the user?**
The user can:
+ fail to specify certain aspects of a chord, 
+ spell something incorrectly, 
+ forget to include commas and brackets when necessary.
The language will produce error messages to notify the user.

**What tool support (e.g., error-checking, development environments) does your project provide?**
I will include a description of the language and examples of proper and improper input. At this point, it's not a priority to create any IDE of sorts. 

**Are there any other DSLs for this domain? If so, what are they, and how does your language compare to these other languages?**
Nope! 

## Example computations: 

**Describe some example computations in your DSL. These computations should describe what happens when a specific program in your DSL executes. Note that you shouldn't describe the syntax of the program. Rather you should describe some canonical examples that help someone else understand the kinds of things that your DSL will eventually be able to do.**

Input: 

treble, g major, 4 4 

Verse 1 {

c maj7, e, 2

c diminished, 2, 8

e maj7, 8

}

Verse 2 {

d maj7, 4

d diminished, 8

c maj7, 2

f major, 8

}

Verse 1

Chorus {

d major, f sharp, 4

d diminished, 2, 8

}



Output:

\score {
    \relative c{
        \clef treble
        \time 4/4{ 
        \key c  \major{  
   
        % Verse 1
        < e g b c > 2
        < g b c e > 8
        < e gis b dis > 8
   
        % Verse 2
        < d fis a cis > 4
        < d fis a cis > 8
        < c e g b > 2
        < f a c > 8
        < a d fis > 8
   
        % Verse 1
        < e g b c > 2
        < g b c e > 8
        < e gis b dis > 8
   
        % Chorus
        < d fis a > 4
        }
     }
   }
}



## Language implementation:

Give a high-level overview of the implementation decisions you've made, including:

**Your choice of an internal vs. external implementation and how and why you made that choice.**
**Your choice of a host language and how and why you made that choice.**
**Any significant syntax design decisions you've made and the reasons for those decisions.**
**An overview of the architecture of your system.**