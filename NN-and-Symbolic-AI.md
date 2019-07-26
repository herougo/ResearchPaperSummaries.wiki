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
