**Describe what you've done to evaluate your design. Have you tried it out on potential users? If so, what did you ask the users to do?**
+ I've asked 3 friends, who fit the persona of my intended audience, to try out my DSL. I explained the basic syntax of my DSL to them, but also asked them to propose ideas about the most intuitive way to represent something.

**What works well? What are you particularly pleased with?**
+ I like how there are multiple ways to specify certain features, such as transposition and the inversion of each chord.
+ I also like how all the information for the song (clef, octave, key signature, time signature) is on the top of the input file. I think this is intuitive, and I think I came up with a good way to parse all this information even though there are many different ways to specify the information in this top line.
+ I like how I assign default values to chord inversions and the octave of the song.



**What could be improved? For example, how could the user's experience be better? How might your implementation be simpler or more cohesive?**

+ There are random bugs in my code -- some chords return NullPointers, but I haven't been able to figure out all the cases in which this happens.
+ I'm not sure about how my implementation could be simpler or more cohesive, so I definitely welcome feedback!
+ I could definitely include more informative print statements that anticipate the syntax errors the user could make.

**Re-visit your evaluation plan from the beginning of the project. Which tools have you used to evaluate the quality of your design? What have you learned from these evaluations? Have you made any significant changes as a result of these tools, the critiques, or user tests?**

I learned a lot from the people I asked to use my DSL, including my critique partners. 

The following are significant changes I made as a result of feedback from my critique partners:
+ I thought of two ways for the user to specify duration of each chord, and stuck with the idea of having the duration value correspond to the type of note (8th, 4th, whole, etc) instead of the number of beats (1/2 beat, 1 beat, 4 beats, etc)
+ I implemented custom chords (but am still in the process of hammering out specific design decisions regarding custom chords).
+ I implemented 2 ways for the user to specify transposition: either by specifying the original and new key signatures, or by specifying the number of half steps to move up or down from the original key.
+ I allow the user to specify comments in the DSL.
+ I allow the user to specify the octave that the chords occupy. 

**Where did you run into trouble and why? For example, did you come up with some syntax that you found difficult to implement, given your host language choice? Did you want to support multiple features, but you had trouble getting them to play well together?**

+ The syntax was all relatively easy to implement. However, I think that when I started, I did not consider the many changes and additions I would end up making, so the parsing becomes more inefficient and clumsy as the code scales. However, this hasn't gotten in the way of my ability to support multiple features (at least not yet).

**What's left to accomplish before the end of the project?**

+ I want to provide a way for the user to optionally designate the tempo marking of the piece.
+ I also want to build a website where the user can upload the input txt file, and can download the output txt file from my code. The website will also include a link to the LilyBin page (http://www.lilybin.com/) where the user can copy paste the contents of the output txt file and watch the sheet music be generated!

**If you worked as a pair, describe how you have divided your labor and whether that division has worked well.** 

Did not work with a partner on this.
