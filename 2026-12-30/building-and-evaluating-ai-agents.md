# Building & Evaluating AI Agents — Interview & R&D Prep Notes

**Sources:**
- [Building Effective Agents — Anthropic Engineering](https://www.anthropic.com/research/building-effective-agents)
- [Demystifying Evals for AI Agents — Anthropic Engineering](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)

---

## 1. Key Takeaways

### A. Workflows vs. Autonomous Agents
- **Start Simple:** Don't jump straight to fully autonomous multi-agent loops if a deterministic **workflow** solves the problem.
- **Common Workflow Patterns:**
  - *Prompt Chaining:* Sequential steps with programmatic checks between stages.
  - *Routing:* Classify an input and send it to a specialized downstream prompt/tool.
  - *Parallelization:* Run independent subtasks concurrently (sectioning or voting).
  - *Orchestrator-Workers:* A central model dynamically breaks down a task and delegates to specialized worker calls.
  - *Evaluator-Optimizer:* One model generates output, another critiques it in a loop until quality criteria pass.
- **When to Use True Agents:** Only when the number of steps and tool paths cannot be hardcoded upfront (e.g., open-ended debugging, research, or complex environment interaction).

### B. Designing Agent Evals (Why Agent Testing Is Harder)
- **Standard Vocabulary:**
  - **Task:** A single test case with defined inputs and success criteria.
  - **Trial:** One stochastic run of a task (since agents are non-deterministic).
  - **Transcript:** The full trace of prompts, tool calls, and responses.
  - **Outcome:** The final verifiable state of the environment (e.g., database row, file diff, passing test suite)—more reliable than judging surface text alone.
- **The Grader Toolbox (Combine All Three):**
  1. *Code-based graders:* Deterministic scripts, unit tests, regex, or state assertions (fast, cheap, objective).
  2. *Model-based graders:* LLM-as-a-judge with clear rubrics for open-ended quality.
  3. *Human graders:* Calibration and edge-case audits.
- **Capability vs. Regression Evals:**
  - *Capability evals* start hard (low pass rate) to measure new frontiers.
  - *Regression evals* should stay near 100% to catch breakages before shipping.
- **Reliability Metrics (`pass@k` vs. `pass^k`):**
  - `pass@k`: Probability of **at least one** success in $k$ trials (measures *peak capability*).
  - `pass^k`: Probability that **all $k$ trials** succeed (measures *production consistency*).

---

## 2. Interview Preparation: Questions & Answers (Q&A)

**Q1: When would you choose a deterministic workflow over an autonomous AI agent?**
> **Answer:** Whenever the task structure is predictable. Workflows give lower latency, lower cost, easier debugging, and higher reliability. You should only introduce an autonomous agent loop when the problem requires dynamic planning, open-ended tool use, or reacting to unpredictable environment feedback—and even then, keep the toolset and context management as minimal and clear as possible.

**Q2: How do you evaluate a non-deterministic AI agent reliably?**
> **Answer:** First, evaluate **final environment outcomes** (e.g., did the tests pass, was the right DB state reached?) rather than only grading the final text response. Second, run **multiple trials per task** and track both `pass@k` (can it solve it?) and `pass^k` (does it solve it consistently?). Third, layer **code-based assertions** for objective checks with **rubric-based LLM judges** for subjective quality, calibrated against human review.

**Q3: What is the difference between a capability eval and a regression eval?**
> **Answer:** A capability eval tests what the system *can* do on hard, unsolved tasks to guide R&D hill-climbing. A regression eval tests core behaviors that *must* already work (~100% pass rate) so prompt, model, or tool changes don't silently break production.

**Q4: What matters most when designing tools for an AI agent (e.g., MCP tools or function calling)?**
> **Answer:** Tool ergonomics for the model: clear naming, unambiguous schemas, helpful error messages that tell the agent how to recover, and returning concise, high-signal outputs so you don't pollute the context window.

---

## 3. Specific Takeaways for You as an R&D Engineer

1. **Evals Are the Real Moat in AI R&D:**
   - Anyone can wire up an LLM API in an afternoon; real R&D differentiation is building **fast, automated, outcome-based evaluation suites** that let you iterate on prompts, models, or architectures with confidence.
2. **Always Separate "Can It Work?" (`pass@k`) from "Is It Ship-Ready?" (`pass^k`):**
   - Dropping `pass@k` vs. `pass^k` in an R&D interview immediately signals that you understand the gap between a cool research demo and a reliable production system.
3. **Keep Complexity Earned:**
   - Frame your architecture choices around *earned complexity*: start with a single call or simple workflow, measure with evals, and only add multi-agent orchestration when data proves the simpler approach hits a ceiling.

