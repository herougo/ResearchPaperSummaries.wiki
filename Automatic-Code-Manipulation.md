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