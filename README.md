### hey, i'm surya

i build ML systems and game-solving engines, and i put numbers on them. computer engineering BS/MS at UC Santa Cruz.

<a href="https://suryaj13.github.io/nano-solver/tree.html"><img src="assets/tree-strip.jpg" alt="poker's game tree, drawn by nano-solver: 3.38 million decision nodes from the flop" width="100%" /></a>
<sub>poker's game tree from the flop, heads-up, two bet sizes: <b>3.38 million</b> decisions. <a href="https://suryaj13.github.io/nano-solver/tree.html">watch it branch</a></sub>

<br/>

<table>
<tr><td><b>last</b></td><td>forward deployed engineer intern at <b>Five9</b>. built the eval harness behind a <b>70% LLM cost cut</b> on 30K+ calls/day, and took a 400-case failure eval from <b>72% to 87%</b></td></tr>
<tr><td><b>research</b></td><td>FastVideo at <b>Hao AI Lab</b> (UCSD) and ML research at <b>AIEA Lab</b> (UCSC)</td></tr>
<tr><td><b>won</b></td><td>1st place and people's choice, <b>Google × Qualcomm</b> hackathon (450+ applicants)</td></tr>
<tr><td><b>reach&nbsp;me</b></td><td><a href="mailto:tosuryaj@gmail.com">tosuryaj@gmail.com</a> · <a href="https://www.linkedin.com/in/surya-jagarlamudi-549a62335">LinkedIn</a></td></tr>
</table>

## things you can open and use

every one of these runs in your browser, no account and no server.

<table>
<tr>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/max-exploit/"><img src="assets/gtoxploit.png" alt="GTOxploit landing page: one river decision graded against five opponent types" width="100%" /></a>
<h3>GTOxploit</h3>
Play 100 to 500 hands against five player types and get your strategy derived, your leaks ranked in bb/100, and every decision graded against the opponent's <b>exact</b> range (Bayes on their strategy). Then node-lock a CFR solver on anyone, you included, to find the max-exploit line.
<br/><br/>
<a href="https://suryaj13.github.io/max-exploit/"><b>live demo</b></a> · <a href="https://github.com/suryaj13/max-exploit">code</a> · <code>CFR</code> <code>node locking</code> <code>Bayesian range reading</code>
</td>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/nano-infer/"><img src="assets/nano-infer.png" alt="nano-infer: static and continuous batching racing on the same model" width="100%" /></a>
<h3>nano-infer</h3>
An LLM inference engine from scratch: paged KV cache, a continuous-batching scheduler with preemption, prefix caching, and a PyTorch runner serving a GPT I trained. <b>4,023 vs 1,792 tok/s</b> over static batching with identical outputs. The demo races both schedulers on the real model in your tab.
<br/><br/>
<a href="https://suryaj13.github.io/nano-infer/"><b>live demo</b></a> · <a href="https://github.com/suryaj13/nano-infer">code</a> · <code>PyTorch</code> <code>paged attention</code> <code>scheduling</code>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/rag-eval-engine/"><img src="assets/rag-eval-engine.png" alt="rag-eval-engine: where three retrievers rank the labelled answer" width="100%" /></a>
<h3>rag-eval-engine</h3>
RAG with the retrieval evals built first (recall@k, MRR, nDCG) and an MCP server. On 1,000 SQuAD questions BM25 hits <b>0.91 recall@5 vs 0.50</b> for dense, and no hybrid tuned on a held-out split beats it. Ask a question and see where each retriever ranks the labelled answer.
<br/><br/>
<a href="https://suryaj13.github.io/rag-eval-engine/"><b>live demo</b></a> · <a href="https://github.com/suryaj13/rag-eval-engine">code</a> · <code>BM25</code> <code>dense retrieval</code> <code>RRF</code> <code>MCP</code>
</td>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/nano-solver/"><img src="assets/nano-solver.png" alt="nano-solver" width="100%" /></a>
<h3>nano-solver</h3>
Watch a computer solve poker. A range-vs-range CFR river solver in your browser: 1,000+ hands converge to Nash equilibrium live, with EV and regret for every combo. Discounted CFR plus an O(n) blocker-exact showdown make it <b>300×+ faster</b> than vanilla CFR, and it reproduces the textbook bluffing ratio.
<br/><br/>
<a href="https://suryaj13.github.io/nano-solver/"><b>live demo</b></a> · <a href="https://github.com/suryaj13/nano-solver">code</a> · <code>DCFR</code> <code>CFR+</code> <code>best response</code>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/nano-fish/"><img src="assets/nano-fish.png" alt="nano-fish" width="100%" /></a>
<h3>nano-fish</h3>
A tiny chess engine you can watch think. Alpha-beta with move ordering, a transposition table, quiescence and null-move pruning, perft-verified. It searches <b>1,100× fewer positions</b> than minimax for the same move, and a sunburst shows what it skipped.
<br/><br/>
<a href="https://suryaj13.github.io/nano-fish/"><b>live demo</b></a> · <a href="https://github.com/suryaj13/nano-fish">code</a> · <code>alpha-beta</code> <code>Zobrist hashing</code> <code>perft</code>
</td>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/poker-hand-reviewer/"><img src="assets/poker-hand-reviewer.png" alt="poker-hand-reviewer" width="100%" /></a>
<h3>poker-hand-reviewer</h3>
A LangGraph multi-agent poker coach that doesn't trust itself: a planner, parallel street reviewers grounded in a real equity engine, and an LLM judge with bounded retries. Every failure path is tested without an API key.
<br/><br/>
<a href="https://suryaj13.github.io/poker-hand-reviewer/"><b>live demo</b></a> · <a href="https://github.com/suryaj13/poker-hand-reviewer">code</a> · <code>LangGraph</code> <code>LLM-as-judge</code> <code>equity engine</code>
</td>
</tr>
</table>

<a href="https://suryaj13.github.io/nano-solver/tree.html"><img src="assets/tree.png" alt="why poker's game tree explodes" width="100%" /></a>
<sub><b>why poker's game tree explodes</b>: 24 decisions on a heads-up river, 3.38 million from the flop, 9 trillion 3-way preflop. draw it, change the bet sizes, then solve the river and see how little of the tree real play touches. <a href="https://suryaj13.github.io/nano-solver/tree.html">open it</a></sub>

## what i want to work on next

- **Multiway poker.** Two-player zero-sum games have a clean answer: play the equilibrium and you can't lose on average. With three players that guarantee is gone, and CFR loses its theoretical footing. Yet CFR-based agents still win in practice. I want to understand why, and what "solving" a 3-way spot should even mean.
- **Learning a strategy from as few hands as possible.** GTOxploit reads ranges exactly because its bots are known strategies. Real opponents aren't. How many hands do you need before you can exploit someone safely? I want to find out how fast an opponent model can be learned, and how much to trust it.

if either of these is interesting to you, i'd love to talk: **tosuryaj@gmail.com**

<sub>mostly Python, PyTorch, C/C++ and TypeScript. also CUDA, FastAPI, LangGraph, MCP, pgvector, Neo4j, OpenCV, Docker and Kubernetes.</sub>
