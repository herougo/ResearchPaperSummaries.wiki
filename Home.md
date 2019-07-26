[NLP](https://github.com/herougo/ResearchPaperSummaries/wiki/NLP)
[NLP-KB-Building](https://github.com/herougo/ResearchPaperSummaries/wiki/NLP-KB-Building)
[Computer-Vision](https://github.com/herougo/ResearchPaperSummaries/wiki/Computer-Vision)
[Logic](https://github.com/herougo/ResearchPaperSummaries/wiki/Logic)
[Inverse-Computer-Graphics](https://github.com/herougo/ResearchPaperSummaries/wiki/Inverse-Computer-Graphics)
[Discovering-State-Space-of-POMDPs](https://github.com/herougo/ResearchPaperSummaries/wiki/Discovering-State-Space-of-POMDPs)
[Automated-Feature-Engineering-and-Association-Rule-Learning-Algorithms](https://github.com/herougo/ResearchPaperSummaries/wiki/Automated-Feature-Engineering-and-Association-Rule-Learning-Algorithms)
[NN-and-Symbolic-AI](https://github.com/herougo/ResearchPaperSummaries/wiki/NN-and-Symbolic-AI)
[Automatic-Code-Manipulation](https://github.com/herougo/ResearchPaperSummaries/wiki/Automatic-Code-Manipulation)
[Unsorted](https://github.com/herougo/ResearchPaperSummaries/wiki/Unsorted)

### NLP



### NLP KB Building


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



### Logic



### Inverse Computer Graphics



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



### NN and Symbolic AI


### Other

## Automatic Code Manipulation



## Unsorted



## To Read

- Amie: association rule mining under incomplete evidence in ontological knowledge bases
- Embedding entities and relations for learning and inference
in knowledge bases

