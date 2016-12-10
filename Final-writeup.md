Please see `ChordInterpreter` as presented on my [personal website!] (http://sophia-sun.wixsite.com/chordinterpreter/)

##Introduction: 

My domain is music generation, and musicians who can read sheet music but don't know music theory well enough to read chord sheets quickly are the best users for this DSL. The essence of the language is translating a series of chords (given each chord's root, quality, inversion, and duration) into the sheet music representation of that series of chords. 

It's a good language for this domain for the following reasons:
+ As compared to programs such as LilyPond, NoteFlight, and MuseScore, `ChordInterpreter` provides the most abstraction for writing simple music (and is thus the fastest music creation tool). 
+ It also fills in a knowledge gap that a lot of musicians have; many musicians don't know enough music theory to read chord sheets quickly, but most musicians can read sheet music. Through this domain specific language, users can write basic information about the chords in a piece, and receive a sheet music representation of those chords. My DSL essentially works as an interpreter and abstraction so that users can specify simple information and get easy-to-read sheet music in return. 

Experts can use and benefit from this DSL whenever they want to translate inaccessible and often difficult-to-read chord sheets into accessible and commonly-understood sheet music. Users can even use it as a tool for harmonizing to their favorite song; by translating chord sheets into sheet music, users can see a visual representation of the chordal progression and structure of their piece, and they can find the notes that are a great harmonic fit for the melody of the piece.

##Language design details:

A user specifies basic information about the piece (title, composer, key signature, time signature, clef) and then  lists each verse, with all its corresponding chords, in order of appearance in the song. The user then saves this information in a text file, and runs a terminal command with 2 arguments: the `inputFile` and the `location/outputFileName`. After running the terminal command, the sheet music pdf will pop up and will also be saved at the `location` the user specifies.

Even without my DSL, the user wouldn't have to use a general-purpose language to compose sheet music -- the user can use LilyPond. However, asking the user of my DSL to use LilyPond directly would be difficult; LilyPond syntax requires the user to specify every note in a chord, whereas the very problem that many users of my DSL face is that they do not know music theory well enough to specify every note in any musical chord. The syntax of my language helps users write programs more easily than the syntax of a general-purpose language because the syntax is an abstraction of LilyPond syntax and has an appropriately simple grammar for its purpose. 

My language's computational model describes the output of a piece. The program input is a text file specifying all the chords in the song. By specifying all the verses/sections with their respective chords, the user is specifying what they wish to see in the final sheet music. Then, the program produces a pdf of the sheet music corresponding with the verses and chords specified in the input. 

The basic data structures in my DSL are HashMaps and ArrayLists. There are several types of data that the user can specify, but the most significant pieces of data are ```verses```, ```normal chords```, ```custom chords```, and ```custom notes```. The user creates ```verses``` by declaring the ```verse name```, followed by ```{```, and then listing all the chords in this `verse` on separate lines. Every additional ```chord```, whether ```normal chord``` or ```custom chord```, is added to an ```ArrayList of chords``` that accumulates that particular `verse`. When the user is done specifying the chords in a certain verse, the user "ends" the verse with ```}```. Then, the ```verse name``` and the accumulating ```ArrayList of chords``` are placed into a HashMap, with the HashMap key = ```verse name``` and the HashMap value = ```ArrayList of chords``` corresponding with that ```verse```. The ```verse``` is then added to an ```ArrayList of verses```, called the ```song```. When any of the existing ```verses``` are later referenced in the piece, the program looks up the ```verse name``` in ```song```, aka the ```ArrayList of verses```, and finds the ```ArrayList of chords``` that correspond with the ```verse name```. This ```ArrayList of chords``` is then added again to the ```song```. 

There aren't really any basic control structures in my DSL; I use no `for-loops`, `while-loops`, or `if-else-blocks`. The user simply lists, in order, all the verses (and their respective chords) that will be in a song. However, the user can kind of manipulate a control flow of sorts by referencing any previous-declared `verse/section` in the order that the `verse/section` should be repeated in the song.

**Errors**

There are many ways that a program can go wrong, and I list them below:
+ Not surrounding the song title with quotes
+ Not listing the duration of a chord
+ Listing an impossible inversion
+ Declaring a new `verse` OR new `customChord` OR`customNotes` that already exist
+ Referencing a `verse` OR `customChord` OR `customNotes` that does not already exist
+ Declaring a verse with no chords in it
+ Not appropriately starting or ending a verse with curly brackets 

If there are any errors, the language stops processing the file, prints the error message, and does not print the pdf of the score. However, one feature I didn't get to implement was tool support, such as error-checking or development environments for the code. While I provide instructions and bash scripts to minimize the amount of work the user puts into typing commands to do I/O redirection.

**Other DSLs** 

There are no other DSLs for this domain of interpreting chord names and translating them into sheet music; most music generating programs require users to specify all the notes in the music, instead of allowing users to specify chords that the DSL interprets and displays. Other tangentially-related DSLs transpose music or randomly generate chord progressions / note progressions. 

**Example program**

On my [personal website](http://sophia-sun.wixsite.com/chordinterpreter/examples), you can find an example input program input, based on a chord sheet I found online. This page also shows the corresponding output sheet music pdf when the user alters the example input by specifying a transposition. 

**Language implementation**

I chose to use Java, because it's the language I'm most familiar with. While I don't know much about Java's disadvantages as compared to other programming languages, I am familiar with reading and writing to files in Java, and I know that the parsing my DSL requires is simple enough for Java to handle. 

An external DSL is a language separate from the main language of the application it works in, and a script in an external DSL will usually be parsed by code in the host application using text parsing techniques. My DSL fits very cleanly under the external DSL category -- it doesn't look like Java code at all, aside from the use of `{` and `}` to mark the separation of various sections. This proved to be the right design decision. After all, I wanted it to appeal to musicians and coders of all levels, and I know I was successful in designing an intuitive language because friends who had never coded before found the syntax to be readable and writeable upon first glance.

**Overview of the architecture of my DSL**

+ Front end: the [documentation] (http://sophia-sun.wixsite.com/chordinterpreter/documentation) and the [example input and output] (http://sophia-sun.wixsite.com/chordinterpreter/examples) are detailed on the website that I created for this project. There's not much "front-end _design_"; the user can open any text editor, enter their input, save the text file anywhere they'd like, and use the correct `filepath`/`file name` as the first argument when running the language. The bash scripts I used also count as the front end, because the user interacts with them directly after downloading the project file from my website. I learned to use `sh` files to implement the bash scripts. I used bash scripts because I wanted to minimize the number of commands that the user would have to write. 
+ Middle end: I'd like to think of the middle end as the parser. `Parser` is a java class that parses tokens from every line of the input that is not blank and not a comment. `WriterHelper` is a java class (that I didn't write) that supports reading and writing to files
+ Back end: The `NoteProducer`, `Notes`, `QualityIntervals`, `StringManipulation`, and `Verse` serve as the backend of this project.

**"Parsing"**

The first step in processing the input file is taking the user program and turning it into something that can be executed. My DSL uses a BufferedReader and BufferedWriter to parse the input text file. The BufferedReader traverses through the entire text file, adding non-empty and non-comment lines to `ArrayList<String> txtFile`. The DSL expects `txtFile.get(0)` to contain either information about the `title` and `composer` (but this is optional) or to skip directly to information about the `clef`, `octave`, `key signature`, and `time signature`. Then, if the program arrives at a line containing `{`, it grabs the name of the `verse`, which appears before the `{`, and sets the variable `inVerse = true`. It sets the current `verseName` to the name specified, and creates a new `ArrayList` that will store all the chords that are in this verse. Then, the parser goes to the next line, sees that the variable `inVerse = true`, and then figures out if that line specifies a `noteGroup`, `customChord`, or `regularChord`. 

+ If `noteGroup`, the parser adds the name of that `noteGroup` with the notes associated with that `noteGroup` to a `noteGroup HashMap`, so that future references to this `noteGroup` by name will get the notes associated with this `noteGroup`. 
+ If `customChord`, the parser will read the notes (either listed individually, or listed using a `noteGroup` reference), parse the optional inversion and duration, and pass all the relevant data to a declaration of a `NoteProducer` object that handles building the LilyPond input for this specific chord.
+ If 'regularChord', the parser will again read the notes, which are listed individually, parse the optional inversion and duration, and create a `NoteProducer` object that handles building the LilyPond input for this specific chord.

Then, when the parser reaches a line with `}`, the program knows that the verse has ended. All the chords for a particular verse are added to a HashMap with the key as the name of the verse, and the value as the `ArrayList` of accumulated chords. `inVerse` is set to `false`.

Then, the parser continues to read through the file; either another verse is being declared, or it's being referenced. If the next line contains `{`, then the parser believes that a new `verse` is being declared, and it checks to make sure that the `verseName` at that line is not already a key in the HashMap that stores all the `verseNames` with their corresponding `ArrayList` of `chords`. If so, throw an error. If else, start a new verse. However, if the next line does not contain a `{`, then the parser believes that a `verse` that was once declared is being referenced. It checks whether the `verseName` at that line is in the HashMap that stores all the `verseNames` with their corresponding `ArrayList` of `chords`. If not, throw an error: "This verse has not been declared yet!" Otherwise, retrieve the `ArrayList` of `chords` associated with that `verseName` and add it as the next verse in the song. 

This entire process, given the data the parser aggregates, connects the parser to the underlying semantic model I create in my host language. This process also connects to the computational model, "constraint satisfaction", because the parser teases out each component of the final output, as described by the input text file, and translates the input into an output that can be processed by LilyPond (this is an intermediate step that the user does not see) and eventually into the final output: a pdf of the sheet music whose appearance is what the input txt file describes under this constraint satisfaction model.

The semantics of my host language differ greatly from the semantics of my DSL; while the host language uses many, many `ArrayLists` and `HashMaps`, these data structures don't appear in my DSL. For example, while the host language accumulates/constantly updates new `notes` that are added to `chords`, new `chords` that are added to `verses`, and new `verses` that are added to the `song`, the user cannot tell how these elements are all being added together in the host language because the user only lists what they want to see in the output of the program, and the user doesn't have to specify any of the data structures that are used to produce this output. Again, this was an intentional design decision -- I intended to make this DSL useful and accessible to people of all coding and music backgrounds, and given the "constraint satisfaction" model, in which programs describe the solution, I felt that it would be appropriate for the DSL to be a significant abstraction of the host language. 

**Evaluation**

My language is very "DSL-y" and very far from a general-purpose language. `ChordInterpreter` is a computer programming language, has a language nature, has limited expressiveness, and has a domain focus.
+ **Computer Programming Language:** The user types commands into a text file, then calls my program on that language to execute the proper computations needed to generate the output: sheet music in pdf form.
+ **Language Nature:** `ChordInterpreter` has a set of syntax that allows its expressions to be composed together. Although there is flexibility in ways to indicate transposition and inversion, and shorthand/abbreviations for specifying the quality of each chord, other parts of the language are more structured and strict in terms of how the syntax is constructed. The smallest component of a `chord` is a `note`, and `notes` can be explicitly named, one after another, or combined into `customNotes`. Then, groups of `notes` can be used in `chords`. `Chords` are group together to form a single `verse`, and 1 or more `verses` form a `song`.
+ **Limited Expressiveness:** `ChordInterpreter` is object-oriented, and requires the user to declare objects that they can then use later in the program. However, this language can only express progressions of chords in music; it's not as well-suited for expressing progressions of individual notes, nor is it suited to add lyrics to the music. 
+ **Domain Focus:** `ChordInterpreter` is used specifically to translate chords, given their names (aka given their root, quality, duration, and optionally their inversion) into pdf sheet music.

**Reflection** 

Transposing works especially well in my language! I tried to very thoroughly test every possible edge case (transposing from original key, which can have flats, sharps, or no accidentals, to new key, which can also have flats, sharps, or no accidentals, while including all the different types of chords in the body of the input.) I'm also pleased with the [simple download/install procedures](http://sophia-sun.wixsite.com/chordinterpreter/install) that you can find on my website. 

Although I implemented all the features that I hoped to implement, including bringing it all together with a website, I think my code could be improved. I should have used the method Daniel mentioned to parse the input, and if I continue to build on my project, I will change the overall architecture for parsing before implementing new features. I think that it also might be a hassle for the user to place every chord on its own line; maybe a more space efficient and "aesthetically pleasing" way to write the input would be to do put all the chords in a single phrase in one line. I think there are two ways to do this:

> d M, 1, 2 | c M, e, 8 | c M, e, 8

OR

> (d M, 1, 2) (c M, e, 8) (c M, e, 8)

Listing one chord on each line makes the input very long, and if the user is copying the chords from a chord sheet, it might be easier for the user to keep track of where they are in the chord sheet and input file if the user could mirror the chord sheet (for example, if the chord sheet lists 3 chords in a certain phrase, and 2 chords in a certain phrase on the next line of the chord sheet, then the user can list the 3 chords in one line and 2 chords on the next line). This would also make it easier to implement another feature: `phrases`. `Phrases` can be thought of like "mini verses" in that they're sections of chords that are repeated again and again. I think the current implementation matches the larger vision I had for the language from the conception of this idea, but I'm also open to other ideas about how to improve the user's experience and create a more simple / cohesive implementation.

The most significant way by which I evaluated the quality of my design is by asking friends of different musical backgrounds to try out my DSL. With some friends, I asked them to verbally list the chords that they wanted in their song, and for other users, I asked them to pull up a chord sheet of their favorite song and try to write the chords using the `ChordInterpreter` syntax. My users didn't provide any additional feature ideas, but I did incorporate a lot of the ideas from my critique partners, including how to specify rhythm/duration of chords, using 2 methods to transpose, and using `customChords`.

I ran into some trouble when I wanted to have multiple ways to specify inversion given transposition (with integers or with note names). There were a lotttt of tricky edge cases because I had to account for enharmonic notes and using the correct `qualityArrayUsed` (there are 5 total). Specifying inversion with `integer inversion` is easy; as long as I could figure out the `original key` of the piece, the `offset` (# half steps) between the `original key` and the `new key`, I could get the `root` of every chord, find the appropriate notes in a given `qualityArrayUsed`, apply the offset, and then shuffle the order of the notes given the inversion. However, specifying inversion with `note name inversion` was much more difficult, at first, because I had to also apply the offset to the chord's `inversion` note, and then create the list of notes for that chord and making sure the transposed `bottom note` of the chord, as specified by the `note name inversion`, was indeed at the bottom of the chord. However, this eventually got rather messy and confusing, given the many options of `qualityArrayUsed` and the many different cases I had to keep track of for assigning `qualityArrayUsed`. Thus, I came up with another way of specifying inversion with `note name transposition`, with or without transposition. When I encounter a chord with an inversion, I initially completely disregard whether the chord is part of a piece that is going to be transposed. Instead, I chose a `qualityArrayUsed` that contained both the `root` and `bottom note` of the chord, and found the relationship between them. This essentially turned any `note name inversion` case into an `integer inversion` case, and cut down on the code I had to debug. I think finding this pattern/relationship was important, and it was a good idea to combine 2 cases into 1 general case.

Another issue I wasn't able to solve is




That being said, at the end of the day, there were no features that I found impossible to implement (even though I implemented many features in a roundabout way) and I didn't ever regret using Java as a host language!

One really important lesson I learned from creating `ChordInterpreter` is that regardless of how simple a feature may be, you should always try to implement it in the most efficient and scalable way possible. I really appreciated Daniel's recent comment about creating parsers. He suggested the following: "I would suggest, instead, storing the tokens in a linked list. Then, each time you check a token, you "consume" it (pop_front, or something similar), and so you are only ever looking at the beginning of the list. This is a somewhat common strategy that we learned about in PLs. It seems especially suited to your language, since you don't need to look very far past the current token you are consuming to know how to parse it. Also, this might make it easier to provide useful parser errors. I would definitely recommend including useful and descriptive error messages, since the domain of your language is for beginners." If I had more time on this project, I would transform my parsing method into this one, instead of looking at each line, splitting up the line by spaces into an array of strings, and going through each index of that array. 



