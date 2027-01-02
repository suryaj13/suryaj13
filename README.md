<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&pause=1200&color=7EE2B8&center=true&vCenter=true&width=700&lines=hey%2C+i'm+surya+%F0%9F%91%8B;i+build+ML+systems+%2B+game-solving+engines;LLM+inference+%C2%B7+RAG+%2B+evals+%C2%B7+agents;CFR+solvers+%C2%B7+game+theory+%C2%B7+poker+AI;live+demos%2C+numbers+attached" alt="hey, i'm surya: i build ML systems and game-solving engines" />
</p>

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
<b>🎓</b> computer engineering @ <b>UC Santa Cruz</b>, BS/MS · 3.53
</td>
</tr>
</table>

## ✦ featured

<p align="center">
  <a href="https://suryaj13.github.io/max-exploit/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="assets/exploit-wizard-logo-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="assets/exploit-wizard-logo-light.svg" />
      <img src="assets/exploit-wizard-logo-light.svg" alt="Exploit Wizard" width="280" />
    </picture>
  </a>
</p>

<p align="center">
  <b>my cornerstone project:</b> a free poker trainer and solver that runs in your browser, on your own CPU.<br/>
  <a href="https://suryaj13.github.io/max-exploit/"><b>▶ live demo</b></a> · <a href="https://github.com/suryaj13/max-exploit">code</a>
</p>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/max-exploit/"><img src="assets/exploit-wizard-play.png" alt="Exploit Wizard: a nine-handed table with every decision graded" width="100%" /></a>
<b>play and get graded.</b> Sit at a table of 2 to 9 seats at any stack depth. Every decision is graded against the opponent's <b>exact</b> range (Bayes on their strategy), and your leaks are ranked in bb/100 by seat, stack and pot type.
</td>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/max-exploit/"><img src="assets/exploit-wizard-solver.png" alt="Exploit Wizard: the Solver tab on a river spot" width="100%" /></a>
<b>solve and exploit.</b> Flops, turns and rivers solve in the tab. Then node-lock any opponent, you included, and flip between GTO and the max-exploit line. Flops and turns run on the open-source <a href="https://github.com/b-inary/postflop-solver">postflop-solver</a> engine compiled to WebAssembly.
</td>
</tr>
</table>

<p align="center">
  <code>CFR</code> <code>node locking</code> <code>Bayesian range reading</code> <code>WebAssembly</code> <code>Web Workers</code>
</p>

<table>
<tr>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/nano-solver/"><img src="assets/nano-solver.png" alt="nano-solver" width="100%" /></a>
<h3>nano-solver</h3>
Watch a computer solve poker. A range-vs-range CFR river solver in your browser: 1,000+ hands converge to Nash equilibrium live, with EV and regret for every combo. Discounted CFR plus an O(n) blocker-exact showdown make it <b>300×+ faster</b> than vanilla CFR, and it reproduces the textbook bluffing ratio.
<br/><br/>
<code>DCFR</code> <code>CFR+</code> <code>best response</code> <code>JavaScript</code>
<br/><br/>
<a href="https://suryaj13.github.io/nano-solver/"><b>▶ live demo</b></a> · <a href="https://github.com/suryaj13/nano-solver">code</a>
</td>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/nano-solver/tree.html"><img src="assets/tree.png" alt="why poker's game tree explodes" width="100%" /></a>
<h3>why poker's game tree explodes</h3>
24 decisions on a heads-up river · 3.38 million from the flop · 9 trillion 3-way preflop. Draw it, change the bet sizes, then solve the river and see how little of the tree real play touches.
<br/><br/>
<code>game trees</code> <code>visualisation</code>
<br/><br/>
<a href="https://suryaj13.github.io/nano-solver/tree.html"><b>▶ open</b></a>
</td>
</tr>
</table>

## ✦ building now

<table>
<tr>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/sidegame-solver/#ask"><img src="assets/sidegame-solver.png" alt="sidegame-solver: hit or stand, answered for the exact cards you can see" width="100%" /></a>
<h3>sidegame-solver</h3>
A solver for the side games my home game actually plays: PLO4 bomb pots and a PLO / blackjack split pot, 2 to 6 players. The C++ solver is compiled to WebAssembly and runs in your tab on every core. Stored spots answer from a 90-entry reference library; a flop that isn't stored gets solved and checked in the page (<b>23 s vs 19.8 s native</b> on the same 2 cores). It goes into Exploit Wizard once it's good enough.
<br/><br/>
<code>MCCFR</code> <code>multiway</code> <code>C++</code> <code>WebAssembly threads</code>
<br/><br/>
<a href="https://suryaj13.github.io/sidegame-solver/"><b>▶ live demo</b></a> · <a href="https://github.com/suryaj13/sidegame-solver">code</a>
</td>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/cardquant/"><img src="assets/cardquant.png" alt="cardquant: real One Piece cards with their pictures, graded A to F" width="100%" /></a>
<h3>cardquant</h3>
Is this card's price real, and is it worth holding? About <b>3,800 real</b> One Piece, Magic and Pokémon singles and sealed products, with pictures, repriced every day. Each gets a clean price that a handful of sales can't move, a score out of 100 built from <b>33 components</b> you can inspect, and a pump score. It follows <b>22 YouTube channels</b> and backtests what they name against each game's market, and it grades your own collection in the browser.
<br/><br/>
<code>pandas</code> <code>walk-forward backtest</code> <code>sentiment</code> <code>FastAPI</code>
<br/><br/>
<a href="https://suryaj13.github.io/cardquant/"><b>▶ live demo</b></a> · <a href="https://github.com/suryaj13/cardquant">code</a>
</td>
</tr>
</table>

## ✦ more projects

<table>
<tr>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/nano-infer/sim.html"><img src="assets/nano-infer.png" alt="nano-infer" width="100%" /></a>
<h3>nano-infer</h3>
An LLM inference engine from scratch: paged KV cache, a continuous-batching scheduler with preemption, and a PyTorch runner serving a GPT I trained. <b>4,023 vs 1,792 tok/s</b> over static batching, with identical outputs. The demo races both schedulers on the real model in your tab.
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
RAG with retrieval evals built in (recall@k, MRR, nDCG) and an MCP server. On 1,000 SQuAD questions BM25 hits <b>0.91 recall@5 vs 0.50</b> for dense, and hybrid fusion is tuned on a held-out dev split. Ask a question and see where each retriever ranks the labelled answer.
<br/><br/>
<code>BM25</code> <code>dense retrieval</code> <code>RRF</code> <code>MCP</code>
<br/><br/>
<a href="https://suryaj13.github.io/rag-eval-engine/"><b>▶ live demo</b></a> · <a href="https://github.com/suryaj13/rag-eval-engine">code</a>
</td>
<td width="50%" valign="top">
<a href="https://suryaj13.github.io/poker-hand-reviewer/"><img src="assets/poker-hand-reviewer.png" alt="poker-hand-reviewer" width="100%" /></a>
<h3>poker-hand-reviewer</h3>
A LangGraph multi-agent poker coach that doesn't trust itself: a planner, parallel street reviewers grounded in a real equity engine, and an LLM judge with bounded retries. Every failure path is tested without an API key. Ships with a 200-spot bluff-catching benchmark graded against Exploit Wizard's exact ranges, and runs on any provider, free ones included.
<br/><br/>
<code>LangGraph</code> <code>LLM-as-judge</code> <code>equity engine</code>
<br/><br/>
<a href="https://suryaj13.github.io/poker-hand-reviewer/"><b>▶ live demo</b></a> · <a href="https://github.com/suryaj13/poker-hand-reviewer">code</a>
</td>
</tr>
</table>

## ✦ what i want to work on next

- **Multiway poker.** Two-player zero-sum games have a clean answer: play the equilibrium and you can't lose on average. With three players that guarantee is gone, and CFR loses its theoretical footing. Yet CFR-based agents still win in practice. I want to understand why, and what "solving" a 3-way spot should even mean.
- **Learning a strategy from as few hands as possible.** Exploit Wizard reads ranges exactly because its bots are known strategies. Real opponents aren't. How many hands do you need before you can exploit someone safely? I want to find out how fast an opponent model can be learned, and how much to trust it.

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
