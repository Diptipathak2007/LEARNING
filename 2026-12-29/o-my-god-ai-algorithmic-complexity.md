# O(my god) — AI & Algorithmic Complexity Interview Prep Notes

**Source:** [O(my god) — LessWrong](https://www.lesswrong.com/posts/GfghcWRpJjxdaPGkK/o-my-god?utm_source=tldrai)  
**Author:** `djbinder` (cross-posted from `defensesindepth.bio`)  
**Published:** December 26, 2026

---

## 1. Key Takeaways from the Article

### A. The "Big O Speedrun" & Historical Baseline
- **The Benchmark:** The author uses the **MIT Algorithm Wiki** (created by Sherry and Thompson in 2021, cataloging **237 foundational computer science problems** from sorting to matrix multiplication) as a baseline to measure how fast theoretical computer science is progressing.
- **2015–2026 Tracking:** Using AI (specifically Claude) to audit and extend records through late 2026, the post documents an unprecedented surge in public improvements to **worst-case running times**—with a sharp concentration of breakthroughs in late 2026.

### B. AI-Driven Acceleration in Math, Algorithms & Security
- **Broader Wave:** Models from OpenAI (ChatGPT) and Anthropic (Claude) are accelerating not just code generation, but formal mathematical and algorithmic discovery—including progress on major conjectures, algebraic circuit lower bounds, and discovering vulnerabilities in standard cryptography.
- **Bypassing Traditional Bottlenecks:** Many recent algorithmic improvements are appearing directly on public benchmarks/leaderboards rather than waiting for slow academic peer-review cycles.

### C. Upper Bounds vs. "Galactic" Algorithms
- **Asymptotic Tightening:** AI and human-AI collaborations are aggressively tightening Big-O upper bounds on classic problems.
- **The "Galactic Algorithm" Caveat:** Many of these new theoretical improvements are **galactic algorithms**—algorithms whose asymptotic speedup only beats existing methods at absurdly huge input sizes (larger than any dataset or memory that exists in practice), making them theoretically impressive but practically unusable.

### D. Lower Bounds Breakthroughs
- Alongside upper bounds, the post highlights advances in proving **algebraic circuit lower bounds** for fundamental operations like **matrix multiplication** and the **Discrete Fourier Transform (DFT)**—showing AI is contributing to *impossibility/hardness proofs*, not just faster constructions.

---

## 2. Interview Preparation: Questions & Answers (Q&A)

### Algorithms, Complexity & Systems Questions

**Q1: What is a "galactic algorithm," and why should an R&D engineer care about the distinction?**
> **Answer:** A galactic algorithm is one that has a better asymptotic Big-O time complexity than competing algorithms, but its hidden constant factors or crossover threshold $n_0$ are so enormous that it is slower for all realistic input sizes. For an R&D engineer, this distinction is critical: asymptotic complexity guides scalability, but real-world performance depends on constant factors, cache locality, memory bandwidth, and hardware utilization (e.g., $O(n^2)$ or $O(n^{2.8})$ with great hardware locality often crushes a complex $O(n^{2.37})$ algorithm in practice).

**Q2: What is the difference between an algorithmic upper bound and a lower bound?**
> **Answer:**
> - **Upper bound ($O$):** Proves a problem can be solved *at least as fast as* $f(n)$ by exhibiting a specific algorithm that achieves that runtime.
> - **Lower bound ($\Omega$):** Proves that *no* algorithm (in a given computation model, like algebraic circuits) can solve the problem faster than $g(n)$.  
> Proving lower bounds—like for matrix multiplication or DFT—is notoriously harder because you must reason over the entire space of all possible valid algorithms, not just analyze one construction.

**Q3: Why do matrix multiplication and DFT lower bounds matter in practice?**
> **Answer:** Matrix multiplication (GEMM) and the Discrete Fourier Transform (FFT/DFT) are the computational backbone of modern AI, signal processing, and scientific computing. Understanding their fundamental complexity limits tells R&D teams where algorithmic breakthroughs are still possible versus where optimization mus
t shift to hardware, approximation, sparsity, or quantization.

---

### AI in R&D & Research Questions

**Q4: How can AI models discover new algorithms or mathematical proofs if they are trained on existing human knowledge?**
> **Answer:** Modern reasoning models don't just regurgitate training data—when paired with **search, formal verification tools, automated test harnesses, and evolutionary/iterative refinement loops**, they can explore huge combinatorial spaces of algorithm designs or proof steps. The verification environment acts as an objective oracle (checking correctness and measuring operation counts), allowing the AI to discover non-obvious constructions humans missed.

**Q5: What are the risks of algorithmic breakthroughs bypassing traditional peer review?**
> **Answer:** Rapid leaderboard-style publishing accelerates discovery, which is great for velocity, but it increases the risk of subtle bugs, hidden edge cases, or unverified assumptions slipping through. In R&D, this makes **automated formal verification, reproducible benchmarks, and adversarial testing** essential before adopting any newly discovered algorithm or cryptographic result.

**Q6: How does this relate to cryptography and security in R&D?**
> **Answer:** As noted in the post, AI-assisted mathematical discovery is also finding vulnerabilities in standard cryptographic assumptions. For R&D engineers, this means treating cryptographic primitives and security protocols as living dependencies—designing for crypto-agility and staying proactive about formal auditing.

---

## 3. Specific Takeaways for You as an R&D Engineer

1. **Always Bridge Theory and Hardware Reality:**
   - Pairs wonderfully with the DeepSeek article you just read! Together, they form a complete R&D worldview:
     - *Theoretical side (`O(my god)`):* AI can find tighter Big-O bounds, even galactic ones.
     - *Systems side (`DeepSeek`):* Real impact comes from hardware-aware algorithms (cache/SRAM efficiency, tensor unit utilization, communication overlap).
   - **Interview flex:** *"I evaluate algorithms on both asymptotic scaling and real-world hardware crossover points—making sure we don't adopt a 'galactic' optimization that hurts actual latency or maintainability."*

2. **Build Verification-First AI Workflows:**
   - AI is becoming an extraordinary **hypothesis and algorithm generator**. Your leverage as an R&D engineer is building the **verifiers, property-based tests, and benchmarks** that separate genuine breakthroughs from plausible-looking hallucinations or edge-case failures.

3. **Don't Assume "Solved" Problems Are Static:**
   - Classic problems (sorting, matrix multiplication, attention, scheduling) are actively seeing new discoveries via AI-guided search. Keep an experimental mindset: benchmark assumptions periodically rather than treating textbook baselines as permanent ceilings.

4. **Concise Talking Points for Your Interview:**
   - *"Big-O tells you the asymptote, but profiling and crossover analysis tell you what ships."*
   - *"When using AI for R&D exploration, the bottleneck shifts from generating candidate solutions to building rock-solid verification and benchmarking harnesses."*

