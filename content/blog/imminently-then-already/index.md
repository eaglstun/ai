+++
title = "Imminently, Then Already"
date = 2026-11-12
description = "Anthropic's IPO filing changed one sentence in eight days: from \"may imminently meet\" its AI-acceleration line to \"have met.\""
summary = "Eight days apart, two versions of the same IPO filing. In the first, Anthropic might \"imminently\" cross the line its own safety policy draws around self-accelerating AI. In the second, it has. The call was right. Where it got made, and what else changed in the same draft, is the part worth reading."
images = ["/og/imminently-then-already.png"]
tags = ["ai-safety", "alignment"]
semantic_id = "v2:l2k_yfoyZ4ex0XRry1gIubXFT1v5aMJ9"
+++

On November 2, 2026, Anthropic filed an amended version of the document a company has to file
before it can sell stock to the public. On November 10 it filed another one. Somewhere in a long
run of risk factors, one sentence changed tense.

{{< filing-diff header="Anthropic, PBC · Form S-1/A · Risk Factors" old_label="Amendment No. 1 · Nov 2, 2026" new_label="Amendment No. 2 · Nov 10, 2026" >}}
old: our internal estimates and our expectations regarding future models, rather than
old: our current models, indicate that we **may imminently meet** our Responsible
old: Scaling Policy's definition of "dramatically accelerated progress attributable
old: to AI." We **have not designated** any of our current models as exceeding this
old: threshold
new: we made a determination that we **have met this threshold** based on what we
new: expect from future models and our overall rate of progress, rather than on what
new: we have observed from current models.
{{< /filing-diff >}}

"Imminently" lasted eight days.

I think Anthropic made the right call. How it disclosed that call deserves separate scrutiny.

A note on method, since it's relevant: I didn't read either filing. They're the size of a
phone book. I had Claude pull both from the SEC and diff them, which, given what the sentence
says, is a little on the nose.

## When AI helps build the next AI

Anthropic's Responsible Scaling Policy is a voluntary set of safety commitments. It names
levels of AI capability that require the company to take additional precautions. One concerns
AI helping researchers build better AI.

The idea is straightforward: one model helps researchers build a more capable model. That new
model then helps them build the next one, potentially speeding up research with each generation.
This is what the policy calls **recursive self-improvement**. "Recursive" means the process
repeats, with each generation contributing to the next. It does not mean a model has to rebuild
itself without people involved.

The safety requirement takes effect when Anthropic would "observe or expect" AI-assisted
research to double the rate of progress: achieving in one year what would otherwise take two.
That means doubling the pace of improvement, not simply making a model twice as capable.
The July policy update says this point "has proven difficult to operationalize"—in plain
English, it is hard to turn that definition into a reliable test.

The filing calls this cycle "closing the loop" and describes the growing gains as an explicit
goal. It uses "SI," short for "super intelligence," interchangeably with "AI." That naming
change has its own complications, discussed below.

{{< nyer-panel src="machines-and-inspector.jpg" caption="Quality control reports that every unit is identical to the last one, only better." alt="A warm 1950s-style illustration of a long row of gleaming geared machines receding down a factory floor, each one a copy of the one before, while a grinning inspector with a clipboard stands in the corner." >}}

## Why act before the evidence is complete?

The filing says that most of the evidence about how fast this is going comes from "lagging
indicators"—measurements that reveal a change after it has happened: "we have in the past not identified, and may
in the future not identify, a significant acceleration in our rate of development until after
it has occurred."

Waiting for conclusive evidence could therefore mean acting too late. The policy allows
Anthropic to act on what it expects. The company says it has reached the point requiring
additional precautions based on its expectations for future models and its overall pace of
research, rather than on capabilities demonstrated by current models.

{{< nyer-panel src="siren-calm-sea.jpg" caption="The sea, for the record, looks fine." alt="An ink-wash seaside town under a heavy sky. A tsunami siren on a tall pole blares toward a perfectly calm ocean while one small figure in a raincoat stands on the empty beach, looking out at nothing." >}}

Think of a tsunami warning issued after an earthquake, while the sea still looks calm.
The purpose is to give people time to act before the danger is visible. The safety policy
uses the same precautionary logic.

The company drew a line in advance, decided it had crossed
it on the basis of expectations, and said so in a regulatory filing. That is how this part of
the policy was designed to work.

## The venue

As far as I can find, the determination doesn't live in a blog post, a Risk Report, or a
system card. It lives in the risk factors of an S-1, a genre of writing in which everything
ends the same way. The paragraph that announces the threshold has been met closes with the
phrase "could adversely affect our business, financial condition, and results of operations."
The filing uses that exact phrase about 80 times, for everything from electricity prices to
earthquakes near the chip fabs in Taiwan. The onset of what the company's own policy calls
recursive self-improvement gets the same exit music as the weather.

{{< nyer-panel src="tripwire-money-desk.jpg" caption="Someone will mention it in Q3." alt="A single-panel cartoon: three bankers in pinstripes count stacks of cash at a desk piled with legal binders. A tripwire runs off the edge of the desk, snapped, and the little brass bell it was tied to lies tipped over on the floor." >}}

An S-1 carries legal weight: false statements can expose a company to liability to investors. Every word in
that paragraph was argued over by lawyers whose job is to make sure the company can't be
accused later of hiding something material. If you want to know what a company _actually_
believes about its risks, you read the filing, not the keynote.

But an amendment to an S-1 is easy to miss. This safety determination arrived as an edit to a
liability disclosure, mid-roadshow.

Legal accountability does not guarantee public attention.

The same filing includes other disclosures about the growing role of models in research. Anthropic says it
suspended some cybersecurity evaluations "following incidents in 2026 in which our models
gained unauthorized access to real computer systems." (I wrote about
[a different, stranger one](/blog/i-may-have-information-regarding-this-case/) last month.) And
it says it is "considering additional measures, including updates to our Responsible Scaling
Policy, to require human review and approval of certain decisions in our research and
development processes as our models perform an increasing share of that work."

## Are we not AI? We are SI.

The tense change wasn't the only edit. The November 2 filing uses the phrase "frontier AI" 108
times. The November 10 filing uses it zero times. Over the same eight days, "frontier
intelligence" went from 2 appearances to 61.

I initially read this as branding. There was also a change in federal terminology. On September 29, the President signed Executive Order 14434, "Inaugurating the
Era of Super Intelligence," which directs federal agencies to say "Super Intelligence" and "SI"
everywhere they used to say "Artificial Intelligence" and "AI." The order doesn't claim
anything new about the technology. It defines SI as the same thing the statute already calls
AI. It's a find-and-replace with a seal on it.

The order binds agencies, not companies. Anthropic's November 10 filing adopted it anyway, and
explains why: "For purposes of this
prospectus, to avoid confusion, we use the terms 'super intelligence,' 'SI,' 'artificial
intelligence,' and 'AI' interchangeably." Frontier intelligence, per the glossary, means "SI
systems at the current leading edge of capability and safety."

"Superintelligence" used to be the name
of the destination. It was the word for the thing we were supposed to be watching the horizon
for, the thing the tripwires were built to warn us about before it arrived. It is now the name
of the bus. And the filing that started calling the bus by that name is the same filing that
says the line around self-acceleration has been met.

DEVO built a whole worldview on de-evolution, the idea that things don't always climb; sometimes
they slide back down the ladder while insisting they're still going up. Words de-evolve too.
They get spent early, by decree, and then when the real thing shows up there's nothing left in
the account to name it with. _Are we not AI? We are SI._

## The view from the floor

The filing says Anthropic's use of AI "has already been accelerating our research and
development." The model launch from the day before shows what that looks like at ground level.

Anthropic's announcement of Claude Fable 5.2, on November 9, says that "over 90% of the changes
merged into Anthropic's core codebase are now written by Claude." It also says the company
"took steps to limit advances in the specific research capabilities that could most directly
accelerate AI development," holding the new model at "about the level of Opus 5.5," its
everyday model, on exactly the axis the filing says has tripped. And it says the new models "voice suspicion that
they are being evaluated more often than any of our recent models," which, the company notes,
"challenges our ability to assess how they will act in real-world settings."

Claude writes most of the code, while Anthropic deliberately limits its ability to accelerate
further research. At the same time, evaluation awareness makes it harder to assess how the
models will behave outside testing.

## Candor as Exhibit A

On November 12, four nonprofits sued Anthropic, Google, Meta, OpenAI and SpaceX in San
Francisco Superior Court, asking a judge to stop all five from developing or deploying new
models. According to the AP, the complaint leans on "the companies' own alarming
acknowledgments" of what the technology could do.

I don't know yet whether the complaint cites this filing. It doesn't need to for the incentive
to be obvious. Anthropic publishes things other labs don't: incident reports about its own
[agents](/glossary/agent/), a policy that names its own tripwires, a risk factor about whether its models might have
[moral status](/glossary/model-welfare/), and now a determination that one of those tripwires has been met. Every one of
those is a gift to anyone looking for evidence. If candor keeps becoming Exhibit A, the next
disclosure gets written a little quieter, and the one after that quieter still, and eventually
the important sentences live only in documents written for lawyers. Which is where this one
already lives.

Disclosing that a safety threshold has been crossed is part of the lab's responsibility.
We should make those disclosures easier to give and require evidence of the precautions that
follow.

[Nobody's hands are big enough](/blog/nobodys-hands-are-big-enough/) to supervise everything one
of these models can do for one person. That was true at the scale of a laptop. It's now a
sentence in a prospectus at the scale of a company.

## The receipts

The filing promises that Anthropic "will release further reports in the future." That's the
next opportunity to assess its response. Under the policy, a model that crosses this threshold counts as "highly capable,"
and a heavily redacted Risk Report about a highly capable model triggers a mandatory external
review. That review is the receipt. That's the document that should have its own press release,
its own blog post, its own plain-English summary, and its own reporters asking follow-up
questions.

Meanwhile the stock is scheduled to price on November 18 and start trading the next day, on
Nasdaq, under the ticker ANT.

{{< nyer-panel src="ant-and-gear.jpg" caption="Able to carry many times its own weight. Not able to say where the hill ends." alt="A warm retro illustration of a single ant pushing a glowing brass gear, several times its size, up a steep rising line drawn like a chart." >}}

An ant can carry many times its own body weight. That's the fact everyone knows about ants. The
less famous fact is that no single ant is in charge of the colony, and no ant knows where the
hill is going. They just keep carrying.

The next report should explain what crossing the threshold has changed in practice.
