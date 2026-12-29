---
title: Foundations of mathematical pedagogy
date: 2026-12-29
show_in_thoughts: true
show_title: true
---

Let's say you and I are both shepherds and for some reason I have to prove to you that the animal standing over there is a sheep. How would I go about doing this?

"Just look at it."

I think that's a perfectly good proof.

<!-- more -->

### What is formalism?

Well, presumably you looked at it and you were convinced. I could go on about the wool, the four legs, the hooves and what have you, but I doubt either of us would have the patience to sit through this exercise. We have both spent a considerable part of our lives looking at sheep.

Now suppose I have the rather ambitious task of convincing every single person in the world that this is a sheep. Some of these people have never seen a sheep. What exactly am I asking them to look at?

I suppose I'll have to start by telling them what a sheep is. I'll list a bunch of properties and then go over to the animal and point out that it has each one of these properties. Someone shows up with a goat that satisfies my entire definition of a sheep. Someone else wants to know what happened to all the sheep I sheared yesterday.

I now have to sit down and think about which of these properties I actually need, what I meant by wool and why on earth I mentioned the number of legs. I'd be quite upset if a sheep of mine lost a leg and in the process ceased to be a sheep.

This is pretty much how I introduce the idea of formalisation to someone new to mathematics. You try to be a little more precise. You supply an argument you left out, draw a boundary around the things you're talking about, make explicit the conditions under which what you said holds. The system of definitions and rules you end up with is a formalism. Often, in the process, you find out that what you said was wrong.

### How formal was "just look at it"?

There's a fair amount of work that went into making that four-word proof possible. It just so happens that the two of us did most of it years before I asked you to look at the sheep.

I don't think anything is inherently formal or informal. I can make my argument more formal in one respect and leave a great deal to your judgement in another. Having gone to all this trouble to define a sheep, I'm still quite happy to point at its back and say "look, wool". I can already hear you asking me what wool is.

What I bought myself with all this effort was a *slightly* more universal way of talking about sheep. Slightly, because I can now have this conversation with a few more people than I could earlier. I have no idea what a language that nobody could possibly misinterpret would look like.

### Who has to be convinced?

I find it a little odd when people tell me that mathematics is a very formal activity. Most of the time I spend trying to understand a proof, I'm trying to figure out what somebody thought was too obvious to bother writing down.

When I say a proof is a convincing argument, the interesting question for me is *convincing to whom?* I could convince you of something false. You could come back tomorrow with the goat. One of the nicest things about writing down a proof is that you can now point to the exact line where I took you for a ride.

Sometimes we agree on every line of the argument and still disagree about what I've proved. Suppose I want to prove that an object with a certain property exists. I assume there is no such object and arrive at a contradiction. A classical mathematician can quite happily go home at this point. An intuitionist can agree that I've ruled out the impossibility of such an object and still ask me how to construct one. In general, that last step from "it can't be the case that there is none" to "there is one" needs a justification the two schools don't share.

This is also why I like the classroom in Lakatos's *Proofs and Refutations*. The students are discussing a proof that, for a polyhedron, the number of vertices minus the number of edges plus the number of faces is two. Someone comes up with a cube with a smaller cubical cavity inside it. Count both surfaces and you get four. Does this thing qualify as a polyhedron? Well, what did the proof do? It started by removing a face and stretching the rest of the surface out flat. What are we going to do with the cube inside?

I'd much rather get to the definition of a polyhedron at this point in the class. By now at least one person in the room has a fairly strong opinion about what ought to go into it.

### Who's buying the wool?

I think something similar happens with modes of production. There's a fairly literal sense in which I'd call capitalist production more formal than the local arrangements typical of much of feudal agriculture.

Suppose you buy wool from me every year. You come over, put your hand into a sack and tell me it's damp. We open a few more sacks, argue for a bit and settle on a price. Now suppose I want to sell this wool to a mill a few thousand kilometres away. The mill wants to know how much clean, dry wool it'll get out of a tonne of the stuff I'm selling. I have a fairly obvious financial incentive to sell you water at the price of wool.

Suddenly it's worth somebody's time to work out how to take a representative sample from a bale, how to wash and dry it, how much moisture to allow for and whose certificate we'll both accept if we disagree. Take a look at the [International Wool Textile Organisation's guide to wool testing](https://iwto.org/wool-supply-chain/wool-testing/) sometime. I find it quite wonderful how much trouble people have gone to in order to say how much wool there is in some wool.

Of course, merchants traded wool across Europe under feudalism too. What interests me about capitalism is the pressure to keep extending the market. If I can realise a larger surplus by selling my goods halfway across the world, I have a very material reason to want a description of those goods that makes sense halfway across the world. And if I own the mill, I'd quite like to be able to compare your wool with that of fifty other suppliers I've never met.

So where did this sudden enthusiasm for precision come from? What used to be settled by two people sticking their hands into a sack now has to be settled in advance, in writing, between strangers. The material conditions under which we deal with each other have changed. Out of that comes the need for a more universal language, and out of trying to build one comes a whole lot of formalism.

### How do you read an equation?

Suppose I've anticipated every objection you could possibly have and written down the most painstakingly formal proof in the world. I hand you the piece of paper.

How do you read it? I mean quite literally, what is the algorithm by which you read it with your eyes?

I can write down an algorithm for recognising the symbols. I can have a computer check the proof. I can even prove that the program checking my proof accepts only valid derivations according to the rules I've specified. I'm all for doing this. I'd still like to know how we established that the statement I fed the computer was the one you and I were arguing about in the first place.

We can formalise that correspondence too. How do we read the new statement?

In §185 of Wittgenstein's *Philosophical Investigations*, a pupil is taught to go on adding two. He does this quite well up to 1000 and then writes 1004, 1008, 1012. When corrected, he's bewildered. As far as he's concerned he's gone on doing exactly what he was taught. It's tempting to say we should have given him a clearer instruction. Fine, give him one. How did he learn to follow *that* instruction?

I see no limit to how far we can go on formalising something. I also don't see how we'd ever arrive at a point where the formalism takes care of its own interpretation. Somewhere in the business of doing mathematics there are people learning from one another how to go on. That's what I mean when I say mathematics is a social practice.

### What do I do with this in a classroom?

Say I'm teaching even and odd numbers. Somebody tells me that the sum of two odd numbers is even. I ask them to convince me. They draw two rows of dots, pair off the dots in each row and join the two leftovers into a pair.

I'm convinced. I think it would be quite dishonest of me to say "very good, now let's do the actual proof".

I'd ask them to send the proof to a friend who thinks they've only proved it for the seven dots in the first row and the nine in the second. Which bit of the drawing would they have to change if I gave them a million and one dots? Which bit would they keep?

At some point it becomes convenient to give a name to the number of pairs in each row. Call them *m* and *n*. Then we can write

*(2m + 1) + (2n + 1) = 2(m + n + 1).*

I like asking where the last 1 on the right came from. It's the pair we made out of the two leftovers. If you can see that pair in the equation, I think I've taught you a little bit about abstraction. If you can't, we can always go back to the drawing.
