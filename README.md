<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=1200&color=7EE2B8&center=true&vCenter=true&width=700&lines=hey%2C+i'm+surya+%F0%9F%91%8B;i+build+ML+systems+%2B+game-solving+engines;LLM+inference+%C2%B7+RAG+%2B+evals+%C2%B7+agents;CFR+solvers+%C2%B7+game+theory+%C2%B7+poker+AI;live+demos%2C+numbers+attached" alt="hey, i'm surya: i build ML systems and game-solving engines" />
</p>

<a href="https://suryaj13.github.io/nano-solver/tree.html"><img src="assets/tree-strip.jpg" alt="poker's game tree, drawn by nano-solver: 3.38 million decision nodes from the flop" width="100%" /></a>
<p align="center"><sub>poker's game tree from the flop, heads-up, two bet sizes: <b>3.38 million</b> decisions. <a href="https://suryaj13.github.io/nano-solver/tree.html">watch it branch →</a></sub></p>

<p align="center">
  <a href="https://www.linkedin.com/in/surya-jagarlamudi-549a62335"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:tosuryaj@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://github.com/suryaj13?tab=repositories"><img src="https://img.shields.io/badge/All_projects-161b22?style=for-the-badge&logo=github&logoColor=white" alt="Projects" /></a>
</p>

<table>
<tr>
<td width="33%" valign="top">
<b>💼 last</b><br/>
forward deployed engineer intern @ <b>Five9</b>. built the eval harness behind a <b>70% LLM cost cut</b> on 30K+ calls/day, and took a 400-case failure eval from <b>72% → 87%</b>
</td>
<td width="33%" valign="top">
<b>🔬 research</b><br/>
FastVideo @ <b>Hao AI Lab</b> (UCSD)<br/>
ML researcher @ <b>AIEA Lab</b> (UCSC)
</td>
<td width="33%" valign="top">
<b>🏆 won</b><br/>
1st place + people's choice, <b>Google × Qualcomm</b> hackathon (450+ applicants)<br/>
<b>🎓</b> computer engineering @ <b>UC Santa Cruz</b>, BS/MS · 3.87
</td>
</tr>
</table>

## ✦ featured

<table>
<tr>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/max-exploit/"><img src="assets/max-exploit.png" alt="max-exploit" width="100%" /></a>
<h3>max-exploit</h3>
<b>my cornerstone project.</b> it's where most of what i've been building meets: the CFR solver from nano-solver, exact range reading, opponent modelling and node locking.
<br/><br/>
Play 100–500 hands against five player types and get your strategy derived, your leaks ranked in bb/100, and every decision graded against the opponent's <b>exact</b> range (Bayes on their strategy). Then node-lock a CFR solver on anyone, you included, to find the max-exploit line.
<br/><br/>
<code>CFR</code> <code>node locking</code> <code>Bayesian range reading</code> <code>Web Workers</code>
<br/><br/>
<a href="https://suryaj13.github.io/max-exploit/"><b>▶ live demo</b></a> · <a href="https://github.com/suryaj13/max-exploit">code</a>
</td>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/nano-solver/"><img src="assets/nano-solver.png" alt="nano-solver" width="100%" /></a>
<h3>nano-solver</h3>
Watch a computer solve poker. A range-vs-range CFR river solver in your browser: 1,000+ hands converge to Nash equilibrium live, with EV and regret for every combo. Discounted CFR plus an O(n) blocker-exact showdown make it <b>300×+ faster</b> than vanilla CFR, and it reproduces the textbook bluffing ratio.
<br/><br/>
<code>DCFR</code> <code>CFR+</code> <code>best response</code> <code>JavaScript</code>
<br/><br/>
<a href="https://suryaj13.github.io/nano-solver/"><b>▶ live demo</b></a> · <a href="https://github.com/suryaj13/nano-solver">code</a>
</td>
</tr>
</table>

<a href="https://suryaj13.github.io/nano-solver/tree.html"><img src="assets/tree.png" alt="why poker's game tree explodes" width="100%" /></a>
<p align="center"><b>why poker's game tree explodes</b>: 24 decisions on a heads-up river · 3.38 million from the flop · 9 trillion 3-way preflop.<br/>Draw it, change the bet sizes, then solve the river and see how little of the tree real play touches. <a href="https://suryaj13.github.io/nano-solver/tree.html"><b>▶ open</b></a></p>

## ✦ more projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/nano-infer/sim.html"><img src="assets/nano-infer.png" alt="nano-infer" width="100%" /></a>
<h3>nano-infer</h3>
An LLM inference engine from scratch: paged KV cache, a continuous-batching scheduler with preemption, and a PyTorch runner serving a GPT I trained. <b>4,023 vs 1,792 tok/s</b> over static batching, with identical outputs.
<br/><br/>
<code>PyTorch</code> <code>paged attention</code> <code>scheduling</code>
<br/><br/>
<a href="https://suryaj13.github.io/nano-infer/"><b>▶ live demo</b></a> · <a href="https://github.com/suryaj13/nano-infer">code</a>
</td>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/nano-fish/"><img src="assets/nano-fish.png" alt="nano-fish" width="100%" /></a>
<h3>nano-fish</h3>
A tiny chess engine you can watch think. Alpha-beta with move ordering, a transposition table, quiescence and null-move pruning, perft-verified. It searches <b>1,100× fewer positions</b> than minimax for the same move, and a sunburst shows exactly what it skipped.
<br/><br/>
<code>alpha-beta</code> <code>Zobrist hashing</code> <code>perft</code>
<br/><br/>
<a href="https://suryaj13.github.io/nano-fish/"><b>▶ live demo</b></a> · <a href="https://github.com/suryaj13/nano-fish">code</a>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/rag-eval-engine/"><img src="assets/rag-eval-engine.png" alt="rag-eval-engine" width="100%" /></a>
<h3>rag-eval-engine</h3>
RAG with retrieval evals built in (recall@k, MRR, nDCG) and an MCP server. On 1,000 SQuAD questions BM25 hits <b>0.91 recall@5 vs 0.50</b> for dense, and hybrid fusion is tuned on a held-out dev split.
<br/><br/>
<code>BM25</code> <code>dense retrieval</code> <code>RRF</code> <code>MCP</code>
<br/><br/>
<a href="https://suryaj13.github.io/rag-eval-engine/"><b>▶ live demo</b></a> · <a href="https://github.com/suryaj13/rag-eval-engine">code</a>
</td>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/poker-hand-reviewer/"><img src="assets/poker-hand-reviewer.png" alt="poker-hand-reviewer" width="100%" /></a>
<h3>poker-hand-reviewer</h3>
A LangGraph multi-agent poker coach that doesn't trust itself: a planner, parallel street reviewers grounded in a real equity engine, and an LLM judge with bounded retries. Every failure path is tested without an API key.
<br/><br/>
<code>LangGraph</code> <code>LLM-as-judge</code> <code>equity engine</code>
<br/><br/>
<a href="https://suryaj13.github.io/poker-hand-reviewer/"><b>▶ live demo</b></a> · <a href="https://github.com/suryaj13/poker-hand-reviewer">code</a>
</td>
</tr>
</table>

## ✦ what i want to work on next

- **Multiway poker.** Two-player zero-sum games have a clean answer: play the equilibrium and you can't lose on average. With three players that guarantee is gone, and CFR loses its theoretical footing. Yet CFR-based agents still win in practice. I want to understand why, and what "solving" a 3-way spot should even mean.
- **Learning a strategy from as few hands as possible.** max-exploit reads ranges exactly because its bots are known strategies. Real opponents aren't. How many hands do you need before you can exploit someone safely? I want to find out how fast an opponent model can be learned, and how much to trust it.

If either of these is interesting to you, I'd love to talk: **tosuryaj@gmail.com**

## ✦ toolbox

<p align="center">
  <img src="https://skillicons.dev/icons?i=python,pytorch,cpp,c,ts,js,fastapi,nextjs,postgres,docker,kubernetes,gcp,linux,git&theme=dark&perline=14" alt="tools" />
</p>
<p align="center">
  <code>cuda</code> · <code>langgraph</code> · <code>mcp</code> · <code>pgvector</code> · <code>neo4j</code> · <code>opencv</code> · <code>yolov11</code> · <code>tensorrt</code>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/suryaj13/suryaj13/output/github-snake-dark.svg" />
    <img alt="contribution snake" src="https://raw.githubusercontent.com/suryaj13/suryaj13/output/github-snake.svg" />
  </picture>
</p>
