- question: system which can take extracted rules and build full formulations to define concepts (e.g. hasHead(x) = (isHuman(x) or ...))
- question: full understanding of a knowledge extraction system

ConceptNet 5.5: An Open Multilingual Graph of General Knowledge

- seems to have the kinds of relation data that you want
- generated from NLP extraction stuff
- can it generalize its information?

WebChild 2.0: Fine-Grained Commonsense Knowledge Distillation

- seems to be generated from information retrieval and NLP techniques (non-deep learning I think)
- some cited techniques address certain problems: word ambiguity, etc

Commonsense in parts: Mining part-whole relations from the web and image tags

- uses images, tags, and relations collected from text
- mines the isVisibleComponentOf (e.g. nose vs kidney for a human) and cardinality relationships from images

Distilling Task Knowledge from How-To Communities

- uses Open IE, then some kind of clustering to assemble frames
- I skipped the Youtube Search use case section
- Next Step: Open IE or Ollie (Open information extraction: The second generation)

Reporting Bias and Knowledge Acquisition

- good paper
- **reporting bias**: discrepancy between commonality of information in text vs reality
  - one aspect is that the more times you see something does not necessarily mean its true (e.g. reading the Earth revolves around the sun and vice versa)
  - events: e.g. "murder" may occur more often in text than "inhale"
  - outcomes: e.g. motorcycle crashes happen less often in text, but they are more likely over miles traveled
  - properties: text talks about people having eyes more than spleen
- being maximally informative in communication results in:
  - **conversational maxim of quantity**: communication should be as informative as necessary but no more, leaving unstated information that can be expected to be known or can be inferred from what is said using commonsense knowledge.
    - e.g. people saying they bought groceries, and not likely saying they used money
  - being interesting: we are more likely to talk about things we personally find interesting
- hypotheses from the paper
  1. **more expected => less likely to communicate**: e.g. I paid for a book, then I owned it.
  2. **human values are important**: e.g. in forest fire reports, we are less interested in the amount of chipmunks killed.
  3. **usual properties typically primarily talked about**: e.g. a man with 2 legs, a yellow pencil. Instead, we usually mention unusual things (e.g. a man with one leg).
    - this adds a particularly challenge
  4. **unusual properties may be omitted if they're trivial**: e.g. scratch of left bicep
  5. **varies by literary genre**: frequencies vary comparing sports magazines vs. etc
  6. **certain fundamental "obvious" knowledge doesn't get stated in text**: this can be because they are learned before language is acquired (e.g. physical objects can’t be in different places at the same time; solid objects tend to persist (in shape, color and other properties) over time)
- 3 problems
  - information extraction
    - TextRunner system
  - knowledge extraction
    - Knext system
      - researcher found that if a rule found 2x is better than 1x, but beyond that frequency does not improve average validity
      - mentions sharpening of extractions (Quantificational sharpening of commonsense knowledge paper)
        - e.g. t ‘A PERSON MAY HAVE A HEAD’ -> ‘ALL OR MOST PERSONS HAVE A HEAD’
- another issue could be "true lies" leading an AI to think lies can be true
  - learn implicit rules in a collection of specific extractions
- Addressing Reporting Bias
  - **disconfirmed expectations**: e.g. ‘Sally crashed her car into a tree but wasn’t hurt.’ => If a person crashes her car, she may be hurt
  - **Implicit denials**: e.g. ‘The tree had no branches.’ => Trees usually have branches.
  - **Presupposed numbers and frequencies**: e.g. ‘Both my legs hurt.’ => A person normally has two legs
