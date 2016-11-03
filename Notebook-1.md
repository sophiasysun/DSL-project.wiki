# Design notebook entry

## Last week's critique

Link to Matthew's critique: https://github.com/sophiasysun/DSL-project/wiki/Critique-1

I really appreciate Matthew's comments and personal reflection on the usefulness of my DSL! :) 

**Summary: **

*How, specifically, did the feedback help improve the project?*
+ gave me good ideas for features, and how to prioritize the implementation of those features

*Was it helpful in addressing the most pressing issues in your project?*
+ yes! one of my concerns was about making the Java output txt file communicate with a LilyPond program (I want the txt file to be the LilyPond input). Daniel mentioned that I can probably find some Java library that helps me do this. I now know to look for this program!

*How will you incorporate the feedback into your work? Will you change something about the 
design, implementation, or evaluation as a result?*
+ see my evaluation of the feature suggestions that Matthew offered!

*Did the feedback point out or offer something you hadn't considered? Did it help you make a design decision?*
+ see my evaluation of the feature suggestions that Matthew offered!

**More thorough response to design notebook prompts:**

*How should the user specify duration? If I will eventually offer multiple ways to specify the duration of a chord, which method should I prioritize?*

Response to Matthew's comment about prioritizing the creation of a minimum viable product and deciding which method to indicate the duration of a chord:

+ I think he's right in saying that I should "pick the first method (the one that is natural to people who already know music)" which would "help the user learn about understanding time in music. I remember you have a lot of background in music, so I imagine you can keep track of time fairly well. However, I know many other students are not as proficient at keeping track of time and reading rhythms. The first method would help students internalize rhythm and time, something I really want."

+ I never thought of my DSL as a way to help teach people about basic music theory -- I always saw it as a tool to help people overcome their unfamiliarity with music theory. Eventually, my goal is to create a website that allows people to upload a txt file and download the sheet music. However, I might even use the website as a platform to include basic information about music theory! :) 

+ I also agree that prioritization is important, and I would prioritize this method over the other method because this method involves syntax that is easier to parse. (Thanks for helping me figure out a design decision!)  However, I've also figured out how to parse the syntax of the other method, and will definitely try to implement that somewhere down the line. 

*Possible feature: tempo marking?* 
+ _"It would also be good to allow the user to write a tempo marking at the top, but that is not important for us right now."_

+ This is definitely a great feature (and would be easy to implement!), but not a priority now!

*Allowing the user to define their own chords* 

+ _"One thing for me is that there are many chords beyond the usual ones people come across. I think it would be interesting if your DSL allowed users to define their own chords and then repeatedly use their definitions if desired."_

+ This is a really interesting idea!! Although I've come up with a way to interpret most chords, given their root/quality/inversion/bottom note, I haven't accounted for 1) chords in which a certain note is raised/lowered by half a step, and 2) more "obscure" chords that would be difficult for my DSL to interpret. Matthew's idea to specify chords is a GREAT ONE, and means that my DSL has to do less work to "calculate" the notes in every possible input chord. This idea definitely motivates me to get through as many features as possible so I can incorporate this one as well.

*Alternate ways for a user to specify a chord* 

+ _"Another direction would be to allow users to input notes and output what kind of chord it is. If I typed "c eb g", something I might expect is "c minor." I believe both of these ideas are directions you can certainly take if you have the time. On the other hand, It might just be the case that you want your DSL to be very specific and simple to make it easy to learn and use."_

+ I actually had never thought of this before, since I envisioned my DSL to be a tool for people who either don't know music theory well enough to name all the notes in a chord given by a chord sheet, or don't want to type out all the notes in a chord. I think this would have educational value for certain users, but I don't know how I feel about parsing input that involves both a chord in "root + quality" form and a chord in "name all the notes in this chord" form. 

*Implementation detail*

+ _"I notice your array of chromatic notes starts with 'A'. Although I think you already know this, I wanted to mention that it would be good to use modular arithmetic to create chords just in case. The G major chord based on your array of notes has indices 11, 3, 6, which correspond to g, b, and d respectively. I think modular arithmetic would handle this case nicely."_
+ Yup, I do this!! :) Glad to know that you also thought of this solution -- hopefully it means that it's a good way to handle creating chords.










## Description

**Design decisions**
+ a lot of my ideas for design decisions are not seen in the code I'm currently working on
+ however, I decided to use ArrayLists instead of arrays in my code, as appropriate, because ArrayLists can increase in size whereas arrays require me to declare the size of the array 
+ I changed the way I printed the string that represents each chord to better account for the fact that the LilyPond input has to account for any possible number of chords, arranged in different sections of the music (chorus, verses, bridge, etc)
+ I created an ArrayList to store different sections of the song, in the order that the user wants them to appear in the sheet music (verse1, chorus, verse2, chorus, etc). Each section of the song can have any number of chords
+ I have yet to find an input that breaks my code, but would like to better anticipate possible input errors so that my code can handle them properly.
+ In my code, I created a HashMap to store the association between the ArrayList<String[]> representing the chords in the section and String name of the section (this is for printing purposes)
+  the output txt file now includes comments outlining different sections of the song

HOWTO INSERT IMAGE



Problems moving forward:
+ I have to figure out how to translate the concept of Scala case classes to their equivalent in Java. I talked to Professor Ben about this issue in class, and he said that I can just use normal Java classes. 
+ Assigning names of arrays based on parsed input: I'd like to find a way to parse a String that represents the name of a section of music, and use that name in naming the ArrayList that stores those chords. Professor Ben 


IR block — has array of chords and has a string assoc with it, that is its name
name is part of IR 
declaration
use 
error checking phase — program is a collection of declaration or uses
make sure every use has a declaration
if that passes, do the translation 





## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

**What questions do you have for your critique partners? How can they best help
you?**

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**

***
