# Inside the Mind of a DeepSeek Engineer — Interview & R&D Prep Notes

**Source:** [Inside the Mind of a DeepSeek Engineer (Fred Gao / Inside China Substack)](https://www.fredgao.com/p/inside-the-mind-of-a-deepseek-engineer?utm_source=tldrai)  
**Published:** December 28, 2026  
**Original Author:** Liu Shengyu (刘胜与) — Machine Learning Systems (MLSys) & Kernel Engineer at DeepSeek (joined April 2025; Peking University Turing Class graduate; former captain of PKU Weiming Supercomputing Team)  
**Context:** English translation and analysis of Liu's viral reflections—including his September 2026 essay *"I Had to Bury My Talent in Yesterday"* (*《我不得不把才华埋葬在昨天》*) and his year-end reflection.

---

## 1. Key Takeaways from the Article

### A. Elite Kernel Engineering & Hardware Efficiency
- **Core Work:** Liu wrote the primary **Multi-Query Attention (MQA) kernel** for **DeepSeek V4.1-Flash** and worked on core attention kernels across both **NVIDIA (CUDA)** and **Huawei Ascend (CANN)** platforms.
- **Extreme Utilization:** He pushed **tensor unit utilization past 98%** on an Attention kernel for Huawei platforms—an extraordinary level of hardware efficiency that typically requires deep knowledge of memory hierarchies, pipelining, and vendor-specific instruction sets.
- **Bypassing the CUDA Moat:** Supporting both NVIDIA and Huawei Ascend chips illustrates a major systems engineering challenge: matching or beating vendor-provided libraries on non-CUDA hardware ecosystems.

### B. The Paradox of Teaching AI to Replace Yourself
- **The Feedback Loop:** Better kernels $\rightarrow$ faster model training and inference $\rightarrow$ faster AI capability growth $\rightarrow$ AI agents capable of writing and optimizing GPU/NPU kernels themselves.
- **Timeline:** Liu estimated that within **6 to 12 months**, AI agents could match or surpass top human engineers at writing complex hardware-level kernels.
- **Nature of the Anxiety:** His concern is not about losing a paycheck—it is **existential grief for a specialized craft** (the hands-on thrill of beating official hardware benchmarks).

### C. Craftsmanship & Agency ("Self-Revolution")
- **Intrinsic Motivation:** Liu compares kernel optimization to playing a video game or breaking a personal athletic record—driven by the immediate feedback loop of squeezing more performance out of silicon.
- **Philosophy on Disruption:**
  > *"Better to stage a revolution against myself than to let someone across the Pacific bury me... If I must be overthrown, I'd like to be the one who overthrows me."*

### D. Open-Weight AI vs. Closed Monopolies
- **Skepticism of "Slowdown" Rhetoric:** Liu pushes back against Western lab calls for a "slowdown consensus," viewing them as protecting incumbent monopolies rather than pure safety.
- **Why Open Weights Matter:** He warns that concentrated, closed-source AGI could lead to a *Cyberpunk 2077*-style dystopia of extreme power imbalance, and sees DeepSeek's open-weight ethos as a counterweight to democratize AI.

---

## 2. Interview Preparation: Questions & Answers (Q&A)

### Technical & Systems / MLSys Questions

**Q1: Why does kernel optimization (like pushing tensor unit utilization >98%) matter so much for LLMs?**
> **Answer:** LLM training and inference are heavily bottlenecked by memory bandwidth and compute utilization, especially in Attention layers. A kernel dictates how matrix multiplications and memory transfers are scheduled on GPU/NPU tensor cores. Pushing tensor unit utilization from, say, 70% to >98% directly cuts training time, reduces inference latency, and lowers compute cost per token—effectively multiplying hardware capacity without buying more chips.

**Q2: What makes supporting alternative AI hardware (like Huawei Ascend) harder than NVIDIA GPUs?**
> **Answer:** Hardware is only half the battle; NVIDIA's real moat is **CUDA** and its mature ecosystem of libraries (cuBLAS, cuDNN, FlashAttention, Triton). Porting or writing high-performance kernels for non-NVIDIA accelerators (like Huawei's CANN stack) requires working around less mature compilers, different memory hierarchies, and fewer off-the-shelf primitives—meaning engineers must hand-tune low-level kernels to avoid massive performance drops.

**Q3: How is AI changing low-level systems engineering (like kernel writing)?**
> **Answer:** Historically, kernel optimization required rare human intuition about hardware architecture. Today, LLM-based coding agents combined with automated search/profiling loops can generate, benchmark, and iteratively tune kernels. As Liu noted, human kernel engineers are actively building the models that automate kernel generation—shifting the human role from manual instruction scheduling to designing the search space, verification harnesses, and hardware-software co-design.

**Q4: Why are Attention kernels (like MQA/GQA/MLA) a primary focus in models like DeepSeek V4.1-Flash?**
> **Answer:** Attention scales quadratically with sequence length (or becomes memory-bandwidth bound during autoregressive decoding due to KV-cache reads). Variants like Multi-Query Attention (MQA) or Multi-head Latent Attention (MLA) reduce KV-cache footprint, and custom fused kernels (similar to FlashAttention) keep intermediate values in fast on-chip SRAM instead of slow HBM, dramatically boosting throughput.

---

### Industry & Strategy Questions

**Q5: What is the core argument for open-weight models vs. closed frontier labs?**
> **Answer:** Closed labs often argue that restricting weights prevents misuse and enables safer pacing. The counter-argument (highlighted by Liu and DeepSeek's strategy) is that closed-source concentration creates monopolistic gatekeeping over intelligence, widens geopolitical and economic inequality, and slows down transparent scientific verification. Open weights distribute capability, foster ecosystem innovation (e.g., running models on diverse hardware), and act as a check against single-company monopolies.

**Q6: How do compute constraints shape R&D strategy?**
> **Answer:** When you cannot simply throw unlimited frontier GPUs at a problem, you are forced into **constraint-driven innovation**—optimizing every layer of the stack: model architecture (e.g., MoE, MLA), mixed-precision training, communication-computation overlap, and >98% kernel utilization. Software efficiency becomes a substitute for raw hardware scale.

---

### Behavioral & Mindset Questions

**Q7: How do you feel about AI potentially automating parts of your own engineering role?**
> **Answer:** Like Liu's "self-revolution" mindset, I treat AI as leverage rather than a threat. If tools can automate implementation or tuning I used to do manually, my job is to move up the abstraction layer—defining better problem formulations, building rigorous evaluation/benchmarking harnesses, and validating edge cases. I'd rather be the engineer adopting and building the next-generation workflow than defending an obsolete manual one.

**Q8: What motivates you in deep, grueling R&D work when progress is hard to measure?**
> **Answer:** A tight feedback loop and ownership of measurable metrics. In R&D—whether it's shaving milliseconds off a kernel or improving a model's accuracy—treating optimization like breaking a personal record turns tedious debugging into a rewarding craft.

---

## 3. Specific Takeaways for You as an R&D Engineer

1. **Move Up the Value Chain (From Implementation $\rightarrow$ Architecture & Evals):**
   - When AI can write boilerplate—and increasingly even specialized kernels—your highest-leverage R&D skills are:
     - **Problem framing & decomposition** (knowing *what* needs to be built and *why*).
     - **Designing verification & benchmarking harnesses** (automated correctness + performance profiling so AI or teams can iterate safely).
     - **Cross-stack intuition** (understanding how algorithm choices impact hardware, memory, latency, and cost).

2. **Embrace Constraint-Driven Engineering:**
   - In interviews, emphasize how you optimize within real-world constraints (latency budgets, memory limits, hardware availability, cost). Reaching >98% utilization on non-standard hardware is a textbook example of **systems-level R&D** beating brute force.

3. **Keep Your "Craft" Alive Through Curiosity, Not Attachment:**
   - Be proud of deep technical mastery, but don't tie your identity to a single tool or layer of the stack. The best R&D engineers master the fundamentals (compute, memory, data, statistics) so they can adapt as tools evolve.

4. **Great Talking Points to Drop in Your Interview:**
   - *"Efficiency is a first-class R&D feature—whether at the algorithm level or hardware-utilization level."*
   - *"As AI automates more implementation, rigorous evaluation, profiling, and system architecture become the real bottlenecks."*
   - *"Constraints often produce the best engineering—when you can't brute-force with scale, you innovate in software and co-design."*

