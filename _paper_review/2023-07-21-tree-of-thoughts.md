# Reference
- [Tree of thoughts paper](https://arxiv.org/pdf/2305.10601.pdf)

# Quick notes
Instantiation of ToT involves answering four questions:
1. How to decompose the input - output process into thought steps
2. How to generate potential thoughts from each state. There are 2 strategies
   1. Sample: i.i.d. thoughts from a CoT prompt - works better when the thought space is rich and i.i.d. samples lead to diversity
   2. Propose: thought sequentially using a "propose prompt" - works better when the thought space is more constrained (1 line)
3. How to (heuristically) evaluate states
   1. Value each state independently
   2. Vote across states
4. What search algorithm to use (BFS, DFS)