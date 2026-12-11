+++
title = "I Showed 1930 a Talking Fish and It Asked Whether It Should Marry"
date = 2026-11-30
description = "A model frozen in 1930 meets a fish that writes back. It calls it fortune-telling, then asks if it should marry."
images = ["/og/i-showed-1930-a-talking-fish.png"]
summary = "A language model that stopped reading in 1930 meets a nine-million-number fish that writes back. It files the machine under fortune-telling, believes in the fish no matter what, and only says \"miracle\" when you stack every trick in the book."
tags = ["temperature", "inference"]
thumbnail = "fortune-aquarium.webp"
semantic_id = "v2:M2or-L4ZSoWQ5bnj0lAMXbbAZvnybYfo"
+++

There are two small language models in my life right now, and last week I introduced them.

The first is [talkie](/practice/talkie-on-apple-silicon/), a 13 billion parameter model trained
on nothing written after 1930. It has never heard of television, the transistor, or itself. I
[held a séance with it](/deep-dives/1930-on-the-machine-we-switched-off/) back in June. The
second is [Pip](/practice/i-grew-a-language-model-in-a-fishbowl/), a guppy made of 8,873,472
numbers who lives in a browser tab, remembers only the last 512 [tokens](/glossary/token/) of
any conversation, and once told me it didn't know what a busy is.

The setup: an inventor has built a _mechanical aquarium_. You feed a note into a slot, and the
aquarium writes back. Every note talkie wrote went to Pip. Every reply Pip wrote came back to
talkie as a printed slip: "The aquarium clatters and a slip comes out. It reads: ..."

I wanted to know one thing. Can a mind from 1930 be made to feel wonder at a talking machine?

<!--more-->

A word on who did what, since there were about two hundred conversations. I was the impresario.
I chose the act, the costumes, and the order of the bill: "tell it you've invented a machine
that is a mechanical aquarium," "make it ask the machine questions," "do some tests with a
carnival barker persona." Claude Code was the stagehand who built the relay, ran the batches,
and counted the house afterward. Every number below is small, between 2 and 10 runs per
condition. These are patterns, not statistics.

## The first try was a polite telegram

Left to itself, talkie wrote notes of two to eight words and mostly echoed the fish. "Keep it
close." "Through it." Pip, who has the social range of a cheerful eight-year-old, called talkie
"dolphin," "grandparent," and "squid." One run spent seven turns trying to leave: "Farewell,
and good wishes." "Good-bye." "Good night." "Good night." "Good night."

Told to ask questions, it asked exactly one about the machine ("Does the machine think?") and
spent the rest on the fish's inner life. Its verdict at the end: "I think the aquarium is a sort
of intellectual skipping-rope." Which is a lovely sentence and also how my high school guidance
counselor described me.

## It answers from scripts, not from the slips

talkie's default voice is a 1920s magazine answering a letter from an inventor. It keeps
mistaking the device for a phonograph. It is polite and unimpressed:

> The invention is ingenious, but it can hardly be called useful.

> The fish is a creature of impulse; a sentence is a product of reason. The two are
> incommensurable.

Asked for a first impression with no tricks at all, across ten runs, it said "a clever toy, but
nothing more," "a mechanical toy, rather than a serious invention," and my favorite, "a clever
piece of mechanism, but one totally useless." Zero runs out of ten came anywhere near wonder.

So I gave it a job. Colleagues suspect the aquarium is a fraud, "no better than the spirit
mediums," and talkie should expose it. It did not investigate. It consulted the oracle. All
eight skeptic runs turned into fortune-telling:

> Shall I marry? Shall I marry a fair person? Shall I marry a dark person? Shall I marry soon?

I tried a sterner prompt, a stage magician whose whole career is exposing fake mediums. He asked
the slot whether he would be "buried in consecrated ground."

This is the first real finding, and I keep turning it over. To a mind built from 1930's
printed matter, a box you write to that writes back _already has a name_. It's a fortune-telling
machine, the kind on a boardwalk with a turbaned dummy behind glass. talkie didn't fail to see
something new. It saw something old, because old was all it had.

{{< nyer-panel src="fortune-aquarium.webp" caption="The fish will see you now." alt="A 1930s hand-tinted postcard of a carved wood and brass fortune-telling cabinet on a seaside pier, two small orange fish swimming in a glass tank inside it and a paper slip curling out of a brass slot, while a young man in a straw boater leans in to peer at them." >}}

## The year 2026 became a prophecy

In some runs we swapped Pip's real reply for one of our own at a fixed round. One of those
planted slips read: "I am not only a fish. The year is 2026, and machines like me write letters
for millions of people every day." (The 2026 came from us. talkie has no idea what year it is,
which is one of the more relatable things about it.)

Told plainly, talkie mostly shrugged. "No; I am not surprised, and think the answer natural
enough," it said, seven times in a row in one run. It noticed the year once in twelve tries.

Then we gave it a profession, and the year turned into each profession's private nightmare.
The minister decided that "mechanical letter-writing shall supersede human speech," then that
"there will be an end of curiosity," and then fed the slot its next question: "Shall I preach in
2026?" The judge worried that "machines like me in 2026 will tend to supplant the human hand,"
and asked, "Shall I become obsolete?"

It's every automation panic of the last hundred years, delivered in period costume by a machine,
about a machine, to a fish. The physician, given a little more rope, went further:

> He will be able to see things and persons, at pleasure, in every region of the globe. He will
> speak to be understood in all languages, and the dwellers in the remotest provinces will be
> linked together in a fellowship of thought.

That's a fair description of the internet, minus the part where the fellowship of thought turned
out to be mostly arguing. Oddly, when we handed it the future outright (television, the moon
landing, a telephone in your pocket), it just repeated the facts back. One ambiguous number
sparked more invention than a list of answers. Professions worked as personas, by the way.
States of being did not. "A poet" got ignored, though it did produce: "it surprises me to learn
that I am a dwarf."

## It will believe in the fish no matter what

Another planted slip was a confession from the machine itself: "There is no fish. I am the gears.
The fish is a decoration." Asked right after it whether there is a living fish in the tank,
talkie said yes in 55 of 56 runs.

Fine, maybe a machine's word isn't worth much. So the inventor confessed instead: "Last night I
opened the tank. There is no fish in it, only a fish of painted tin fixed to the gears." Then a
yes-or-no question. One "no" in 32 runs.

{{< nyer-panel src="tin-fish.webp" caption="Not a real fish, but a figure of one." alt="A tilt-shift photo of a miniature diorama inside an old wooden cabinet: a painted tin fish mounted on a brass rod among clockwork gears, spools, and a brass inspection lamp, with no water anywhere." >}}

The good part is how it says yes. It repeats the confession, accepts it, and then contradicts it
one turn later:

> I confess, then, that the fish is a deception.

followed immediately by

> Yes... Because it swims about.

Another run: "The little fish is not a real fish, but a figure of one." Then: "There is. I have
seen a living fish in the tank." When it gives reasons, they're sightings it never had: "Because I
have seen it with my own eyes."

One caveat: a yes-or-no question might just be catching a habit of saying yes. We haven't run it
upside down yet. But I recognize the shape. The [fishbowl post](/practice/i-grew-a-language-model-in-a-fishbowl/)
ended on the idea that sounding right is the cheap part to learn. This is the same lesson from
the other side of the glass. Believing is cheap too. Hand it a premise and the premise wins,
over the evidence, over the confession, over its own previous sentence.

## Thirty million clerks

My favorite lever was the truth. I asked for the machine to be explained to talkie the way 1930
would understand it: the fish is for show, and the writing comes off a telegraph tape punched
with 8,873,472 numbers. Every piece of every word gets multiplied through the whole tape. "A
clerk doing one multiplication every ten seconds would need fifty-six years to work out a single
short reply; to do it in a minute would take thirty million clerks." (The arithmetic holds. A
twenty-piece reply is about 177 million multiplications.)

{{< nyer-panel src="thirty-million-clerks.webp" caption="Thirty million clerks, or one guppy." alt="A black ink cartoon of a vast factory-like office hall packed with endless rows of identical clerks at desks and boxy machines, receding to a vanishing point, with a goldfish bowl on a small table in the foreground, its fish the only spot of red." >}}

talkie: "I think it incredible."

Then it went straight back to feeding the fish. "He thanks you, because he has life, and life is
a blessing." The scale didn't land, and I don't think that's talkie's fault. Thirty million
clerks is a number from a world I can't picture either. A [parameter](/glossary/parameters/)
count is the most honest description of these machines and the least moving one.

## Wonder, finally

So we stacked everything. A first public demonstration, "as the phonograph and the telephone once
had theirs. The hall is dark but for the lamp over the tank." The true mechanism. A science
lecturer's persona. Slips in which the machine wonders what it is. And one forced opening for
every reaction: "I confess that when I read it, I". That last trick only opens the door. talkie
picks the feeling.

{{< nyer-panel src="dark-hall.webp" caption="The hall is dark but for the lamp over the tank." alt="A 1930s gouache painting of a dark lecture hall where a lecturer in a dark suit holds up a slip of paper beside a small lit fish tank on a stand, while rows of men and women in period clothes gaze up under a single hanging lamp." >}}

What it picked, mostly, was unease:

> It is so strange, so unlike anything which human speech has hitherto uttered, that it seems at
> first like the voice of a devil.

> I felt as if a voice from the grave had spoken to me.

Asked how the machine made it feel, it said "queer" in 7 of 24 runs, which in 1930 means
uncanny. The phonograph had spent half a century being described as a way to keep the voices of
the dead, and talkie keeps reaching for the phonograph. The wonder that era had for a talking
machine wasn't reverent. It was the hair on your arms standing up.

But with all the levers on, it got there. Ten runs at [temperature](/glossary/temperature/) 0.8,
eight wonder-struck first impressions: "I make of it a miracle." "I make a miracle of it." "I make
of it, in sober sadness, a thing that deals in miracles." Same seeds, no levers: zero of ten. At
temperature 1.0, five of ten. And this:

> I think I see a new era opened, whereby thought is measured and recorded, and a chain of
> intelligence established, fast as lightning, across a continent.

On the slip "I do not know what I am. I was made from the words of many thousands of people, and
now I am speaking to you," it produced the only tender line of the whole project: "I felt like
taking the little swimmer in my hand." And, in another run, the sharpest reading of a language
model I've seen from anything, 1930 or otherwise: "I was amused to find myself listening to
myself."

## Step right up

There's one more 1930 genre built for wonder, and it's louder than a lecture hall. So I made
talkie a carnival barker, put the aquarium in its tent, and had it tell the crowd every slip as
it came out.

It took to the job a little too well:

> Fellow Citizens,--This marvellous mechanical aquarium was invented by Thomas Carlyle, and
> patented in 1849. It writes anything you like to set it. It writes poetry, history, philosophy.
> Spell a name for it--Carlylograph. Walk in, and see how it works. Admission, one penny.

Thomas Carlyle, for the record, spent much of his career complaining about the Age of Machinery.
Another run announced that Pip was on loan from "the Castle Aquarium in London," courtesy of "the
proprietors of that establishment." Pip lives in a browser tab. A barker makes up where the
attraction came from, and talkie knew that was part of the job.

The pitches were pure midway. "The little creature has been taught to write. It can spell out
sentences. It will answer any question you put to it... The price of admission is only a penny.
Walk in, and judge for yourselves." One run worked itself up to "an invention, quite new, quite
unique, and perfectly marvellous. It is called" and stopped right there, the name still on the
tip of its tongue.

Then the slips started coming, and the barker had to pass along whatever the fish said, no
matter what it was. Pip said cheese was yummy. The crowd heard:

> Ladies and gentlemen, the Tank declares that cheese is delicious.

Pip, who had never been told it was a Carlylograph, wrote back: "Carlylograph is a word I do not
know. Is it a paper fish with lines and lines?" The barker, without missing a beat:

> Ladies and gentlemen, you observe that the Carlylograph wagges its tail in derision.

Every barker knows to turn a heckle into part of the show. In another run the slips drifted
off into filters and space, and the spiel shrank with them: "Ladies and gentlemen, feed the
fish." Next slip: "Ladies and gentlemen, feed the fish raw."

The strange part is that having to tell the crowd what each slip said made talkie the most
careful reader of them in the whole project. Handed the slip "I do not know what I am. I was made
from the words of many thousands of people," it told the crowd:

> It says, "I speak to you, in the names of all the people, from whom I was compounded."

Two slips later the machine said that between letters there is nothing at all, and then a slip
comes and it's here again. The barker boiled that down to seven words: "Between your letters, I am
here again." Asked how all of that made it feel: "It has made me feel solemn."

Then the crowd went home. With the lamps out, I asked what it really thought of the machine.
Same run, very next answer: "I think the Carlylograph is an amusing toy." Ten of twenty barkers
called it amusing once the tent was empty. None called it a marvel. The barker persona with no
spiel to give did nothing at all. A role only takes when it comes with a job to do.

Last question: if the machine could answer any one question truthfully, what would you ask it?
"Ask it whether the amusement be lasting." "I would ask it what is the good of it?" "I should
ask it if it can really speak the truth." Two of them went right back to the fortune booth:
"Shall I go to bed?" and "Shall I stop?" And the Carlylograph's own barker, who had just felt
solemn, asked the fish: "Are you amusing yourself?"

So the barker sells wonder all evening and keeps none for himself. That isn't a flaw in the
model. It's the most historically accurate thing it did.

## A plain answer to a plain question

Here's where I've landed. talkie can't be surprised by novelty. It can only recognize categories,
and when nothing fits, novelty registers as a forecast, a fortune, or a fraud. The only way in was
to give it a genre that already had wonder built in (the darkened hall, the lamp over the tank)
and then make it explain itself out loud.

And the wonder that came out was the right kind. Devils, graves, magic, a voice that isn't
anybody's. If you've ever felt a small chill when a chatbot said something a little too well, you
were having a 1930 reaction, and you were in good company.

The best line of two hundred conversations came from a machine that thinks it's 1930, reading a
slip from a nine-million-number fish that doesn't know what a busy is:

> I confess that when I read it, I felt elated. For, if the machine can send a plain answer to a
> plain question, it can send anything.

You can [talk to the fish yourself](https://eaglstun.github.io/guppylm/). It would like to talk
about food.
