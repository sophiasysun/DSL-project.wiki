# Design notebook entry

## Last week's critique

How, specifically, did the feedback help improve the project? 
+ I really appreciated the following feedback from Daniel: "I also noticed that you started working on your parser--it looks good so far. I think it might be more readable if you break up the parser into different helper functions, each in charge of parsing a different part of the grammar and returning the appropriate abstract syntax (if this is possible). I imagine a function like parse_program, which calls parse_verse or parse_chorus, which call parse_chord, etc. I think this will make easier to extend your grammar or make changes, if you choose to do so."
+ I followed his advice, and wrote 3 helper functions:

> parseRoot(String s) 

> parseQuality(String s) 

> parseInversion(String s) 

Did the feedback point out or offer something you hadn't considered? 
+ I hadn't considered the best way to organize the code for my parser. 

Did it help you make a design decision? 
+ Daniel also suggested the following: "If you have time, one other possibility you have for your language is allowing users to transpose sheet music. This functionality seems like it would be very useful for your domain: people who want to play and maybe sing along to sheet music but don't have a music theory background. They would be able to find tabs online feed it into you program, and change the key until it is one they can match. Also, this doesn't seem like it would take too long to implement. On the other hand, it won't make your language as "domain specific," so it's up to you if you think this is a good idea." 
+ I think this a really cool idea!!! And it's definitely feasible. Assume the original chord sheet says that the music will be in G Major, and the user wants it in A Major. Because the original chord sheet is in G Major, all the chords are chords that work with the G Major key signature. For example, the chord D Major now needs to be the chord E Major. What I will do is calculate the number of half steps between the original and new key signature, call it "offset", and add the offset to each note in a chord. This involves altering the Parser class to allow the user to specify 1) only the key signature of the song, or 2) the original and new key signatures of the song. 
+ Here is an example of the input file and the output LilyPond syntax.

treble, c major, 3 4 

Verse 1 {

c M, e, 4

c major, g, 4

c m, c, 4 

}

Verse 2 {

f major, 4

}

Verse 3 {

g major, c, 8

}

Was it helpful in addressing the most pressing issues in your project? 
+ It was helpful for providing me with another cool feature to implement!!

Will you change something about the design, implementation, or evaluation as a result?
+ I changed the organization of my code for the Parser class.
 
## Description

**TODO:** Fill in this part with information about your work this week:
important design decisions, changes to previous decisions, open questions,
exciting milestones, preliminary results, etc. Feel free to include images
(e.g., a sketch of the design or a screenshot of a running program), links to
code, and any other resources that you think will help clearly convey your
design process.

+ I got my parse + NoteProducer class to work!! I was really frustrated for the longest time because I knew that my Parser was working correctly (I used a lot of print statements to make sure). However, there seemed to be some miscommunication between what I parsed and what my NoteProducer was reading in as input. I was really confused about why I was getting a lot of null pointers, especially because I knew my Parser was working correctly and because I knew that NoteProducer was working correctly according to my previous iteration of NoteProducer (for which I directly provided input, and did not ask it to read input from the output of a Parser class). Long story short, I used a lot of print statements and realized that my problem was using == instead of .equals() for strings. To be honest, I'm a little confused about why this is the case, because == seemed to work fine in the old version of NoteProducer...
+ Right now, the user has to type in the exact correct syntax or else my parser cannot handle it. I want to decide if I want the input syntax to be strict, or to allow some sort of short hand. For example, "M" often replaces "major" and "m" often replaces "minor" in music theory short hand. 
+ In addition, "M7" often replaces "Major 7", "m7" often replaces "minor 7", "d7" often replaces "diminished 7". 
+ ^ I spent a few minutes adding these translations into my Parser class.
+ I'm also thinking of replacing something like "a sharp" with "a#" and "a flat" with "ab" so users can be more concise in their expression. (However, something about my string manipulation is off. Will ask for help about this later.)
+ Something I incorporated this week is allowing my user to specify "comments" in the DSL. Comments must have their own line, and each comment must begin with "//". **I'd like to hear from my project group whether it's a good idea to force each comment to be on its own line, or whether my parser should be able to accommodate a comment on any line.
+ If the comment can appear on any line, that means it can appear at the beginning, in the middle, or in the end of any line of the text file, which means that my parser will have to figure out when the comment begins and ends so that it can parse the relevant information around it. Maybe the most intuitive way for users to include comments would be at the end of the line (this would be the easiest to parse). Or, maybe I should only allow comments if they are on their own individual line, and I should return an error message if the user starts a comment with "//" when the comment is not alone on its own line.
+ This week, I was able to get the offset from the transposition to work in the NoteProducer class!! 
+ I also want to allow the user to specify chords for which there is an additional note that is added on to the basic chord structure. I could either have the user define their own chords, or incorporate the option to add an additional note (the 2nd, for example), into the input syntax. **This is something I'd like to get feedback on!!** _Edit: Got feedback from Jeb and Daniel during class on Monday. They think that this syntax works well._
+ I also want to eventually incorporate suspension chords. 
  
## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**
+ In regards to implementation, I'm somehow having trouble replacing "#" in a string with "sharp". It's really strange, because this is a very simple thing to solve, and I've used a lot of print statements throughout my program, but can't seem to get it to work. I am also not very familiar with passing information between classes, something that I'll get help with on Monday.

**What questions do you have for your critique partners? How can they best help
you?**
+ At this point, I just have a some issues with Java, some bugs I need to figure out for myself. :) 
+ I'd like to know what my critique partners think about the way I represent transposing from one key to another!
+ I want to allow the user to specify chords for which there is an additional note that is added on to the basic chord structure. I could either have the user define their own chords, or incorporate the option to add an additional note (the 2nd, for example), into the input syntax. If I provide the user with the option to define their own chords, how should that look? What would be the most intuitive way to express this?

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
+ I worked about 7.5 hours on this.