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


+ I got my parse + NoteProducer class to work!! I was really frustrated for the longest time because I knew that my Parser was working correctly (I used a lot of print statements to make sure). However, there seemed to be some miscommunication between what I parsed and what my NoteProducer was reading in as input. I was really confused about why I was getting a lot of null pointers, especially because I knew my Parser was working correctly and because I knew that NoteProducer was working correctly according to my previous iteration of NoteProducer (for which I directly provided input, and did not ask it to read input from the output of a Parser class). Long story short, I used a lot of print statements and realized that my problem was using == instead of .equals() for strings. To be honest, I'm a little confused about why this is the case, because == seemed to work fine in the old version of NoteProducer...
+ Right now, the user has to type in the exact correct syntax or else my parser cannot handle it. I want to decide if I want the input syntax to be strict, or to allow some sort of short hand. For example, "M" often replaces "major" and "m" often replaces "minor" in music theory short hand. 
+ In addition, "M7" often replaces "Major 7", "m7" often replaces "minor 7", "d7" often replaces "diminished 7". 
+ ^ I spent a few minutes adding these translations into my Parser class.
+ I'm also thinking of replacing something like "a sharp" with "a#" and "a flat" with "ab" so users can be more concise in their expression. 
+ ^ Something about my string manipulation is off. Will ask for help about this later.
+ Something I incorporated this week is allowing my user to specify "comments" in the DSL. Comments must have their own line, and each comment must begin with "//". However, this also doesn't quite work, and I'm not sure why...will ask for help! 
+ I also want to allow the user to specify chords for which there is an additional note that is added on to the basic chord structure. I could either have the user define their own chords, or incorporate the option to add an additional note (the 2nd, for example), into the input syntax. **This is something I'd like to get feedback on!!**
+ I also want to eventually incorporate suspension chords. 
  

## Questions

**What is the most pressing issue for your project? What design decision do
you need to make, what implementation issue are you trying to solve, or how
are you evaluating your design and implementation?**

**What questions do you have for your critique partners? How can they best help
you?**

+ I want to allow the user to specify chords for which there is an additional note that is added on to the basic chord structure. I could either have the user define their own chords, or incorporate the option to add an additional note (the 2nd, for example), into the input syntax. 
+ If I provide the user with the option to define their own chords, how should that look? What would be the most intuitive way to express this?

**How much time did you spend on the project this week? If you're working in a
team, how did you share the labor?**
+ I worked about 5 hours on this.