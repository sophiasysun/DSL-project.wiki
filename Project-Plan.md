# Project plan

## Language evaluation

**How will you know that your language has accomplished its goals?**

I have some functionalities in mind for the language, but I will also involve the opinions of people who might use the language. Throughout the design process, I will be involving their opinions by asking about:
+ functionalities they'd like to see, 
+ priorities in functionalities, 
+ barriers to usage, 
+ unintuitive language decisions, etc.
If language is able to address their highest-priority functionality requests and some of the lower-priority functionality requests, I think that means that my language has accomplished its goals.

**What tools, techniques, or measurements will you use to evaluate your language design?**

**What tools or practices will you use to ensure that your language implementation is of high quality?**

One thing I can do is to check all the possible edge cases that I can think of, so I can anticipate possible user inputs and respond properly.

I will also keep good documentation of my code and design decisions.


## Implementation plan

_How much time do you think you'll need for the various components of your language (e.g., finding a host language, implementing the semantics, the parser, tools, etc)? Provide a brief schedule (e.g., with a deliverable every week) for your project._

**Host language**

I decided to use Java, for now. After discussing the project with Professor Ben, I understand that using Scala would better for parsing. However, I'm much more familiar with Java, and want to at least understand how to build my program in Java before translating it into Scala, if I eventually use Scala. The biggest challenge in terms of Scala is just my unfamiliarity with all the different "data structures" -- case classes, abstract classes, etc. My unfamiliarity with Scala makes it very difficult for me to express what I want to express. This week, I used java to produce the output that LilyPond takes as an input to produce sheet music.

**Implementing the semantics** 

I actually already finished part of this, in Java! Given the clef, key signature, and time signature of a song, the user can specify all 3-note chords (chord root, quality, inversion/bottom note, duration) and the program will print out a string that can be used to generate sheet music in LilyPond! This took ~4 hours.

Next steps for implementing the semantics (in order of importance):
+ Allowing the user to specify 4-note chords (Dom7, Maj7, min7, dim7) (1 hour) 
+ Handle "states" -- how does the program know how to jump from printing notes for Verse 1, to notes for the chorus, to notes for Verse2, then back to notes for the chorus? (2 hours?) 
+ Handle outputting String to a txt file instead of just printing it in the console.
+ Handle accepting output from a parser.

**Implementing the parser** 
I have no idea how to do this in Java, so this would take a lot of time... 5 hours?

**Implementing the tools**
Ideally, I can create a website that "hosts" my DSL. 
+ The user navigates to the website.
+ The user uploads the txt file of chords.
+ My DSL parses the txt file, and creates a txt file that LilyPond can read, and puts the content of the txt file into LilyPond.
+ LilyPond compiles, and allows the user to download the sheet music.

I don't expect there to be many GUIs for this, aside from the upload button, but at this point, I don't even know if this is feasible! I'd expect this to take 10 hours.

+ By Sunday, 11/5: finish semantics (how to account for both methods of specifying note duration, and figure out "states" (chorus, verse 1, verse, bridge, etc)), converting every array in my existing java file to an ArrayList, get started on parser and at least understanding challenges/issues with parser so I can ask for help
+ By Sunday, 11/12: understand what additions I can make, and make changes to semantics and parser
+ By Sunday, 11/19: try to finish the website/external tools? 


## Contingency plan

What obstacles (technical and logistical) might you encounter while working on your project? 

I think obstacles include parsing in Java. Like Prof. Ben said, there are definitely challenges to parsing in Java that I wouldn't encounter if I used Scala to parse. However, I'm very reluctant to move my existing code over to Scala.

The logistical obstacle I envision is having the output txt file from my Java program be directly inputted into a LilyPond program. Ideally, the user would upload a txt file and directly get a LilyPond sheet music score, instead of only getting a txt file in LilyPond syntax that the user can then input into LilyPond (this would require the user to download LilyPond).


## Teamwork plan 

None! 
