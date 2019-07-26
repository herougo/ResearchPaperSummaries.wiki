[https://github.com/herougo/ResearchPaperSummaries/wiki/NLP](https://github.com/herougo/ResearchPaperSummaries/wiki/NLP)
[https://github.com/herougo/ResearchPaperSummaries/wiki/NLP-KB-Building](https://github.com/herougo/ResearchPaperSummaries/wiki/NLP-KB-Building)
[https://github.com/herougo/ResearchPaperSummaries/wiki/Computer-Vision](https://github.com/herougo/ResearchPaperSummaries/wiki/Computer-Vision)
[https://github.com/herougo/ResearchPaperSummaries/wiki/Logic](https://github.com/herougo/ResearchPaperSummaries/wiki/Logic)
[https://github.com/herougo/ResearchPaperSummaries/wiki/Inverse-Computer-Graphics](https://github.com/herougo/ResearchPaperSummaries/wiki/Inverse-Computer-Graphics)
[https://github.com/herougo/ResearchPaperSummaries/wiki/Discovering-State-Space-of-POMDPs](https://github.com/herougo/ResearchPaperSummaries/wiki/Discovering-State-Space-of-POMDPs)
[https://github.com/herougo/ResearchPaperSummaries/wiki/Automated-Feature-Engineering-and-Association-Rule-Learning-Algorithms](https://github.com/herougo/ResearchPaperSummaries/wiki/Automated-Feature-Engineering-and-Association-Rule-Learning-Algorithms)
[https://github.com/herougo/ResearchPaperSummaries/wiki/NN-and-Symbolic-AI](https://github.com/herougo/ResearchPaperSummaries/wiki/NN-and-Symbolic-AI)
[https://github.com/herougo/ResearchPaperSummaries/wiki/Automatic-Code-Manipulation](https://github.com/herougo/ResearchPaperSummaries/wiki/Automatic-Code-Manipulation)
[https://github.com/herougo/ResearchPaperSummaries/wiki/Unsorted](https://github.com/herougo/ResearchPaperSummaries/wiki/Unsorted)

### NLP

Harnessing Deep Neural Networks with Logic Rules (2016)

- Tries to incorporate knowledge from rules into NN weights using a teacher-student formulation

Traversing Knowledge Graphs in Vector Space (2015)

Deep Neural Networks with Massive Learned Knowledge (2016)

- **soft logic rules**: 
- **fuzzy constraints**: 
- **structured models**: 

Language to Logical Form with Neural Attention (2016)

- QA without without access to target logical forms left as future work

Learning Executable Semantic Parsers for Natural Language Understanding (2016)

- overview of semantic parsing
- briefly mentions learning grammar

Differentiable Learning of Logical Rules for Knowledge Base Reasoning (2017)

- Presents an "end-to-end differentiable method for learning the parameters as well as the structure of logical rules for knowledge base reasoning"
- learns rules I believe
  - "Neural LP does not embed the knowledge base, but instead learns to compose operators defined on the knowledge base"
- good results

Leveraging Knowledge Bases in LSTMs for Improving Machine Reading (2017)

### NLP KB Building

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

### Computer Vision

Learning to Segment Everything (2018)

- Facebook paper on semi-supervised instance segmentation (generalizes to new objects)

Large-Scale Visual Relationship Understanding (2018)

- Facebook paper with visual relationship extraction with 80,000 entities (unprecedented scale)

FVQA: Fact-based Visual Question Answering (2016)

- [http://www.cs.toronto.edu/~fidler/slides/2017/CSC2539/vicol_knowledgebasevision.pdf](http://www.cs.toronto.edu/~fidler/slides/2017/CSC2539/vicol_knowledgebasevision.pdf)
- learns a mapping from questions to KB queries
- By classifying questions into categories, and extracting parts
- Uses 3 KBs: DBpedia, ConceptNet, WebChild

The More You Know: Using Knowledge Graphs for Image Classification (2016)

- uses KB and graph NN to improve image classification

### Inverse Constructive Solid Geometry

(from a 3D mesh, construct a parse tree of shapes and operations to form a CSG which reproduces the input)

InverseCSG: Automatic Conversion Of 3D Models To CSG Trees (2018)

- One of the first papers I found on the topic. Very cool!
- Can also restrict the number of primitives it can use
- It seems to mainly work with 3D rendered meshes.
- What happens when you try it on real images?

CSGNet: Neural Shape Parser for Constructive Solid Geometry (2017)

- neural approach which is faster and better wrt shape detection
- uses supervised learning and RL
- I don't think it can use more complicated curves than circles/spheres

### Logic

- question: how to make common sense inferences in an efficient manner (e.g. given that x is human, we should probably focus on how he has a job as opposed to having skin cells)

### Inverse Computer Graphics

Picture: A Probabilistic Programming Language for Scene Perception

- I don't understand much
- seems to have a language, which is used to render 3D models, and a system (e.g. NN) which maps images to 3D models or something


### Reinforcement Learning



### Discovering State Space of POMDPs

A novel orthogonal nmf-based belief compression for pomdps

- belief sample with |S| = number of states, n = size of sample, l = reduced dimension
- belief state: pmf over current state
- F be a |S| × l transformation matrix
- doesn't look like it's what I'm after, which is determining the state space and transition from a POMDP

Point-based value iteration: An anytime algorithm for POMDPs

- Uses beliefs so probably not what I'm after

Learning explanatory rules from noisy data

- uses gradient descent to generate and revise code
- haven't looked at the paper much though
- seems like a nice read for combining symbolic AI and deep learning

Building Relational World Models for Reinforcement Learning

- inductive logic programming: seems like this is on the right track
- given the state space, it determines the transition function
- from what I understand, for each (s, a) pair, it determines positive examples (states s' where a is taken and s is the resulting state) and negative examples and uses this to build heuristics (subsampling for multiple iterations to save computation)
- rules seem to be pre-programmed

Learning Rules of Simplified Boardgames by Observing (2012)

- uses "simplified boardgames" problem
- consider chess, and each move is represented as e.g. (0, 1, e), (0, 1, e), (0, 1, p) for moving 2 squares and capturing a piece
- represents each piece in a chess board with a DFA
  - DFA language should be the moves which are legal (it seems like the system has access to the board state as a graph when generating legal moves)
- seems very restricted
  - seems restricted using chess
  - the move formulation significantly helps DFA compatibility
  - does not determine board state, termination conditions, or learn that you can't jump over a piece
  - "castling, en-passant, and two-step pawn moves are not allowed"

Regular Language Inference for Learning Rules of Simplified Boardgames

- uses "simplified boardgames" problem
- (I only skimmed it)
- seems to be similar to "Learning Rules of Simplified Boardgames by Observing," but with a model which is much faster as well as being less likely to end up with an error-prone DFA.

Acquiring planning domain models using LOCM (2009)

- fairly popular paper on discovering rules
- makes assumptions about the world, and has an algorithm naturally following those assumptions
- universe of objects can be partitioned into sorts
- **sort**: "a collection of objects acted on similarly" (ie sort of wrenches w1, w2, w3)
  - you can think of it as a python variable type
- variable legend
  - actions A_i(O_{i,1}, ... O_{i,m[i]}
- Assumption 1: Structure of the Universe
  - each object of each sort occupies a state
  - objects of the same sort behave in the same way when acted on by actions
    - action is only associated with 1 state, meaning what?
  - objects of the **same sort** have the **same state space**
- ASSUMPTION 2: Consistency of Action Format
  - actions have a consistent parameter format (ie corresponding parameters are from the same sort)
- Assumptioon 3: States of a Sort
  - action A_i maps kth parameter object from state start(A_i.k) to end(A_i.k)
- ASSUMPTION 4: Continuity of Object Transitions
  - in a log, consecutive uses of object O must have the end state match the next start state
- ASSUMPTION 5: Transitions are 1-1
  - If actions match, then so does the start and end state mapping
- To handle things like chess turns, we introduce the zero object as an implicit parameter to every action
- step 3 induces variable parameterized states (ie put wrench in nth box)
  - Wait, how exactly does this work?
- results (learns representations for each)
  - tyre-world
  - freecell (action traces collected by humans)
    - needs to introduce 3 static predicates for solitaire program to recognize how the stacking works
      - just the predicate name and the action it is useful for predicting
- **process mining**: technique in business which tries to explain events or logs (sometimes concurrent logs)
- In all, pretty cool! It was nice seeing such a logical way to break down the problem. Though I'd like to see more complicated baseline problems.

### Automated Feature Engineering and Association Rule Learning Algorithms

Anchors: High-Precision Model-Agnostic Explanations

- haven't read the whole thing
- it seems to try to generate features for tabular, text, and other types of data

Faithful and Customizable Explanations of Black Box Models

- uses apriori algorithms

### NN and Symbolic AI

Schema Networks: Zero-shot Transfer with a Generative Causal Model of Intuitive Physics

- trains Atari breakout faster
- uses representation of the image using entities and attributes
  - each image is represented as a list of entities with attributes
  - each attribute set is the same across entities
  - grounded schema: binary variable assoc with particular entity-attribute at the next timestep
    - precondition: what is required to make the schema 1 (comes from current or previous timesteps)
  - ungrounded schema: grounded schema, but without exact timesteps and entities being specified (template)
    - e.g. ungrounded schema could be instantiated with entity x=1 and entity y=2 at time t=3
  - Schema network: factor graph containing all grounded instantiations of a set of ungrounded schemas over some window of time
  - factor graph: ??

Composable Planning with Attributes

- Main Idea
  - Takes state and augments with human-defined attributes
  - Compute transition table c(p1, p2) which records probability of policy getting from attributes p1 to attributes p2j in a small number of steps
  - Compute optimal policy by Considering pi's as nodes in a graph with transition table probabilities as edge weights, then using Dijkstra's algorithm
- Uses this on block stacking, Starcraft, and grid world
- Skimmed over results
- Paper does not focus on discovering these
  - but references work that might be able to?

Object-Oriented Deep Learning

- have OO layers (section 3 explains them well)
  - input to layer is a list objects with their "signatures" and their properties
    - **signatures**: learned vector that identifies the object and is invariant to the properties
    - properties: useful features (e.g. position, scale rotation, prob of being an object, pointers to parts, mass, velocity, etc)
- not 100% sure how image pixels are first interpreted
- experiment with CIFAR-10
  - results: generalizes better than ResNet wrt rotation

Learning like humans with Deep Symbolic Networks

- mainly conceptual
- didn't really understand the unsupervised learning algorithm the first time through (or what singularities are)
- only experiment is with MNIST

### Other

Model Based Reinforcement Learning for Atari (2019)

- learns Atari in 400K frames (2h)
- seems to train a "world model" which takes 4 frames and predicts the future frame

## Automatic Code Manipulation

Learning Automata and Grammars (2010)

- discusses the problem of grammar induction
- I skipped the rewriting section before the example 4.1 along with the intro
- gives simple LARS algorithm which formulates the problem as iteratively trying rules which replace a substring with another so that you can eventually transform any word in the language into the empty string (or lambda) as a sign of membership.

Synthesizing Program Input Grammars

- Awesome problem!
- **grammar-based fuzzers**: test generation based on the grammar of the language
- **grammar inference**: given examples, determine a representation for the language
  - need negative examples (otherwise report the "everything language")
- claims to be the first practical algorithm for this problem
- uses seeds and blackbox access
- formulates problem by iteratively constructing languages L_i with generalization stepsis
  - L_i is a subset of L_{i+1}
  - step is either based in repetitions or alternations
  - ordering 
  - we want the new language to not add words not in L*
    - but can only check finitely many words
      - for new repetitions, try 0 or 2 copies
      - for new alterations, try 1 or the other
      - come up with context strings
  - phase 1 adds regular language rules
  - phase 2 converts to CFG and merges non-terminal variables
  - 6.2 talks about character generalization where it can choose a character and replace it with (c + c_i)
- evaluation
  - recursively, uniformly choose a non-terminal production rule
- results
  - suboptimal from greediness
  - learns a subset of XML (XML is context-aware due to tag name uniqueness)
- **taint analysis**: ie check if user could enter "potentially malicious" input (such as SQL injection)
- **checksum computation**: for comparing large data, the sum of their "values" should match

## Unsorted

Meta-Sim: Learning to Generate Synthetic Datasets

- https://arxiv.org/abs/1904.11621
- seems to address generating data in the same distribution as real data and possibly generating data which improve downstream tasks
- good diagram: https://nv-tlabs.github.io/meta-sim/

Automatic Rigging and Animation of 3D Characters (2007)

- cool!!

## To Read

- Amie: association rule mining under incomplete evidence in ontological knowledge bases
- Embedding entities and relations for learning and inference
in knowledge bases

