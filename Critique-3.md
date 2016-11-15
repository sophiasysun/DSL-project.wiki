Critique by: Matthew Bae

Hi Sophia! I think you are making good progress on your DSL. Although I can't see your results in person, your notebook has some promising results.

Your idea of transpositions is really nice. It is intuitive to specify the root key and then specify the designated key. As another idea, maybe you can specify a specific interval to increase or decrease. Two small reasons for this are:
 * It might not be the case that there is a single "root" key. The music might, for some reason, encompass multiple movements or is fairly modern
 * Singers often pick keys that fit within their range. Being able to specify something like "going down a minor 3rd", or "going up a major 2nd" may or may not be more intuitive.

Overall, I'm trying to say it would be nice to just say the interval of transpositions. This is a design decision and is up to you.

For defining new chords, the immediate thing that hits me is to simply specify the the notes in the chord. For a C9 chord, you might have something that does the equivalent of `{c e g b d}`. However, there might be a problem with this method:
 * Suppose someone wanted the tetrachord such as `{a b c# d}`. This is basically a cluster of four notes fitted into a perfect fourth. Should users be able to differentiate this with something like `{a c# b d}`. In other words, if your definition of chords is simply grouping notes, should order matter? For me, the answer is yes (a notable example is the #9 chord. You can ask more about this later if you want).

You may also want users to be able to add notes to existing chords. This is something you mentioned in your notebook, and I think this is a great idea. Chords are often highly connected with one another, and small modifications highlight the connections between chords. Another idea is to be able to modify existing notes in a chord. For example, flatting the third of a CMaj7 chord creates the C minor major 7th chord.

Suspensions can be thought of as another chord, but if you like to think of them differently, please let me know what you are planning!

Keep working hard, and good luck this week!