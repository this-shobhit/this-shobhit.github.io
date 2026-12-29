---
title: Bijections and abstractions
date: 2026-12-29
show_title: true
---

Let's say you're a sheep herder and you're getting really annoyed because every evening when your sheep come back you have no idea whether you've lost a sheep or not. You have no fucking sense of counting. You're dumb as rocks.

<!-- more -->

So what you do is you tie a little stick around the neck of every single sheep. In the morning when you're letting them out, you take the stick off each sheep's neck and keep it with you. And in the evening as they're coming back in, you pick up a stick, tie it around the neck of a sheep, let it in and so on. If you're left with a stick you've lost a sheep. If you've run out of sticks and there's still a sheep standing outside, somebody else's sheep has probably joined your herd.

I mean obviously you could've lost a sheep and somebody else's sheep could've joined your herd and you'd have absolutely no idea. All you know if everything pairs up is that you have as many sheep as you had in the morning. Which I find quite interesting because you have no idea how many sheep you had in the morning either.

Now if everything paired up and I were to describe to a mathematician what you just did I'd say you established a bijection between the sheep that went out in the morning and the sheep that came back in the evening. You can actually tell me which sheep you paired with which. Whichever sheep I took this particular stick off in the morning, I paired with whichever sheep I tied it to in the evening.

But you don't know what the fuck a bijection is. And say I come along and I want to know whether I have as many sheep as you do. You can just give me your sticks and I'll go try them on my sheep. In fact if you're willing to bring your sheep over we can get rid of the sticks altogether and just let one of yours and one of mine through the gate at a time.

At some point you notice that every single time you're trying to figure out whether you have as many of one thing as you have of another, you're doing more or less the same thing. You're pairing them up, each thing on either side gets paired exactly once. And I think you can quite reasonably come up with the notion of a bijection yourself this way.

Now somebody might have an objection to what I said in [the previous entry]({{ '/notes/math-pedagogy/' | relative_url }}) about making abstractions over things that exist in the world. Does that mean you can only ever abstract over things that actually exist?

I mean, no. You can assume pretty much any random shit you want and then reason about it. Say you've learnt to count by now and I ask you what happens if you have *n* sheep and I have *k* sheep. You can tell me that if *n* is greater than *k*, you'll be left with *n − k* sticks. You didn't have to go get those sheep. In fact you didn't have to settle on any particular value of *n* or *k* and what you just told me works for infinitely many choices of the two.

And then you can ask what happens if I actually have infinitely many sheep. Say I have a sheep for every positive integer and a stick for every positive integer. I tie stick 1 to sheep 1, stick 2 to sheep 2 and so on. Now I lose sheep 1. I can tie stick 1 to sheep 2, stick 2 to sheep 3 and so on. I've very definitely lost a sheep and I can still pair up all the sticks with all the sheep. I didn't even have to get somebody else's sheep to join my herd.

I don't know how I'd go about physically tying sticks to infinitely many sheep. I can sit here and reason about the pairing itself fairly easily. And then I can make abstractions over these pairings and abstractions over those abstractions and so on and so forth.

I mean somebody could very reasonably say that I've made up this whole story about a sheep herder to make a point I already wanted to make. Which I have. I have no idea if anybody ever tied sticks around the necks of their sheep. So what about some actual history of how people came up with some of this "higher mathematics"?

Say you're trying to draw a tiled floor. You draw the lines going away from you so that if you extended them they'd all meet at a point in the drawing. You're quite capable of doing this and simultaneously being convinced that the lines on the floor are parallel. In fact if I asked you to draw another line on the floor parallel to these lines, the way you'd go about doing it in the drawing is by making sure it passes through that very same point.

[Girard Desargues](https://mathshistory.st-andrews.ac.uk/Biographies/Desargues/) wrote about how to draw in perspective, how to cut stones, how to make sundials etc. He was also one of the people who developed projective geometry in the 17th century. What I find interesting here is that you can take this thing you were doing to draw the floor and make it part of what you mean by a plane. You give all the parallel lines going in a particular direction a common point, a point at infinity. You do this for every direction. All these extra points themselves form a line.

Now there's a fairly funny problem if you're interested in counting things. How many times does a straight line intersect a parabola? Take *y = x²*. The line *y = 1* intersects it twice. Bring it down to *y = 0* and it intersects it once. Bring it down a little further to *y = −1* and it doesn't intersect it at all. And then you open a book on algebraic geometry and there's a theorem named after [Bézout](https://mathshistory.st-andrews.ac.uk/Biographies/Bezout/) according to which, under the appropriate conditions, the answer in all three cases is two.

What exactly are we counting then?

For *y = −1* you're solving *x² = −1* and if you're willing to allow complex numbers you have two solutions, *i* and *−i*. For *y = 0* you're solving *x² = 0*. Both the solutions you were following as you brought the line down have ended up at zero. If all I give you is the set of solutions, i.e. {0}, you've lost the distinction between *x = 0* and *x² = 0*. If I give you the equations you can see that the factor *x* occurs twice in the second one. We say the intersection has multiplicity two.

Okay, take the vertical line *x = 0*. It intersects the parabola at the origin and goes straight through it. There's no repeated factor here and you can allow me as many complex numbers as you want, I'm still only going to get *y = 0*.

This is where you can use the point at infinity we were talking about earlier. Take a line *y = mx* through the origin. It meets the parabola at the origin and at *(m, m²)*. Keep increasing *m*. The line gets closer and closer to being vertical and the other point of intersection moves further and further up the parabola. In the projective plane you can say where it ends up. The parabola and the vertical line share the point at infinity corresponding to the vertical direction.

So if you take two plane curves of degrees *m* and *n*, with no common component, work in the complex projective plane and count the intersections with their multiplicities, you get *mn* intersections. That's Bézout's theorem. I quite like the fact that if you asked me to establish a bijection between the points I can see in some of these drawings and a set of two sticks I'd have to tell you I can't.

I'm obviously skipping a few hundred years of people doing mathematics here. I don't think Desargues was sitting around trying to figure out what to do about the vertical line in my example. What's interesting to me is that once you've abstracted out this notion of a direction and made it into a point, it's available to somebody else who's trying to do something as unrelated to drawing in perspective as counting solutions to polynomial equations.

There's a much more direct example of what I mean by material conditions in [Kantorovich's own account](https://www.nobelprize.org/prizes/economic-sciences/1975/kantorovich/biographical/) of how he got interested in economics. In 1938 he was asked by the Laboratory of the Plywood Trust in the Soviet Union to figure out how to distribute raw material amongst machines so as to maximise their productivity under certain constraints. He describes the same problem in the very next sentence as maximising a linear function on a convex polytope.

I think it's worth spending some time on how the fuck he got from one sentence to the other. Say you have two machines, each requiring an operator, and at most 100 hours of labour to distribute between them. You give *x* hours to one and *y* to the other. Now *x + y ≤ 100*, *x ≥ 0* and *y ≥ 0*. Draw all the possible ways of allocating these hours on a piece of paper and you've drawn a triangle. Every point in that triangle is a possible allocation. If one machine produces 3 units an hour and the other produces 5, you're looking for the point in the triangle where *3x + 5y* is the largest. You can keep adding restrictions on how much raw material you have, how long each machine is available etc. and each time you might cut off a bit of the triangle. With a whole bunch of variables you end up doing geometry in a whole bunch of dimensions.

My made-up example is fairly trivial. In his case there were so many vertices that the perfectly good suggestion of checking the value at each vertex was practically useless. This was one of the problems that led him to develop linear programming.

Now suppose the workers at the plywood factory had asked him to figure out how to produce the amount of plywood they were required to produce using as few hours of labour as possible so they could go home early. You can do that too. What was earlier the thing you were trying to maximise can now be one of your constraints and what was earlier a constraint, the number of hours you had at your disposal, can become the thing you're trying to minimise. I don't think there's anything in the geometry of a triangle that's going to tell you which of these two problems the people working at the university are going to be paid to solve.

I'm not a Platonist. I also don't think that if you give me any arbitrary mathematical abstraction I should be able to trace it all the way back to some sheep herder trying to keep track of his flock. What I was trying to get at was why anybody would bother coming up with a particular abstraction in the first place. I think there are usually very material and political reasons for that. I don't think there necessarily have to be.
