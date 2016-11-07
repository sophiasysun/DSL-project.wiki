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
My language is a DSL because it meets all the criteria for a DSL:

1. Computer Programming Language: My DSL is executable by a computer.

2. Language Nature: My DSL has a set of syntax that allows its expressions to be composed together. 

3. Limited Expressiveness: My DSL is object-oriented and its functions are limited specifying chords by their name, quality, and inversion. It also only produces output readable by LilyPond.

4. Domain Focus: Again, my DSL is object-oriented and its functions are limited specifying chords by their name, quality, and inversion. It also only produces output readable by LilyPond.

I'm choosing to use an external DSL! I'm designing my DSL using Java, but I don't want my DSL to be inaccessible to anyone who is not familiar with Java syntax and control structures. 

**Your choice of a host language and how and why you made that choice.**

I chose Java because I'm most familiar with it. Also, although there are limitations to Java's parsing abilities, I changed my DSL a bit to increase the language design portion and lessen the systems design portion. This will allow greater flexibility for the user in expressing the types of chords he/she would like to create. Also, parsing the DSL won't be that difficult, and from what I've implemented so far, Java can handle it perfectly (my original plan was to code everything in Java first, to see if it's generally feasible in a language I understand, and then to switch over to Scala if necessary).

**Any significant syntax design decisions you've made and the reasons for those decisions.**

+ first line specifies the basic structure of the music, such as clef, key signature, time signature. it's easiest to parse this information when I know I can expect it to be at the top of the txt file.
+ When declaring a new section, the section name is followed by an open bracket, and then chords at every subsequent line. After the last chord, the following line of the input file is a closing bracket. 
+ When referencing an already-declared section, the user only needs to mention the name of the section on its own line (no brackets!). I figured that this was the least-syntax-heavy way to express these two actions, and it's also easy for parsing
+ For each chord, the user specifies key quality comma inversion (either note name or int) comma duration.
Or, if there is no inversion, the user can specify key quality comma duration. This is easiest for me to parse (when I see an int, I can tell if the user means for it to be an inversion or duration), and I think the commas separate the information needed to specify one chord. 

**An overview of the architecture of your system.**

The parser class reads a txt file, line by line, ignoring the blank lines. There are 4 types of lines it can see:
+ beginning of a verse (line consists of verse name and { )
+ chord
+ end of a verse (just a } )
+ referencing a verse that was also ready declared

This is how the parser works:
+ When we reach a line with { , then you know you are starting a new verse and the next lines will consist of chords
+ Parse each line that describes a chord, and add that chord into an array of chords for the current verse 
+ When you each a line with a }, you have reached the end of a verse. Create a new verse object with the name of the section and the array of chords you have been accumulating for that section. Add that verse to the array of verses that represents the song.
+ If you are not in a verse, and you reach a line that does not have {, you're referencing a verse that was already declared. Get the chords associated with that verse and create a new verse object with the name of the referenced verse and its respective chords. Add this new verse object into the song array. 

Then, my Note Producer class goes through all the chords in all the verses, and uses a lot of arrays and hashmaps to translate all the chords into strings that LilyPond can read! 