# agentic-memory
resources related to agentic memory

### Pre-requisites
1. Transformer
2. Attention Mechanism
3. Tokenization and context limits

### Fastest Path to learning
Fastest path to learning is by jumping right into codebases of agents that work and learning how they implement their agent harness and memory architectures.

I got started through reading hermes codebase because i had to write a blog on the same, but during the process I ended up learning all the basics of agentic memory:
1. Episodic, Working and Ephemeral memory
2. Context Compression and their strategy
3. Self Learning Mechanisms 
4. Retrival and Context Injection

You can read the blog here: https://samyak1729.github.io/hermes-blog/

### Foundational Papers
1. Cognitive & Architectural Precursors
- Episodic Memory (Tulving, 1972)
- Global Workspace Theory (Baars, 1988 / 2019)

2. Early LLM Agent Frameworks
- ReAct: Synergizing Reasoning and Acting in Language Models (Yao et al., 2022)
- Generative Agents: Interactive Simulacra of Human Behavior (Park et al., 2023)
- MemGPT: Towards LLMs as Operating Systems (Packer et al., 2023)

3. RAG as Memory Infrastructure
- Retrieval-Augmented Generation (Lewis et al., 2020 — Meta AI)
- HippoRAG: Neurobiologically Inspired Long-Term Memory for LLMs (2024)

4. Structured & Graph-Based Memory
- MemoryBank (2023)
- From Local to Global: A Graph RAG Approach (2024 — Microsoft)

5. Agentic Memory Systems (2024–2025)
- A-MEM: Agentic Memory for LLM Agents (Xu et al., 2025)
- Mem0: Building Production-Ready AI Agents with Scalable Long-Term Memory (2025)
- AIOS: LLM Agent Operating System (2024)
- MemOS: Memory Operating System (2025)

6. Surveys & Taxonomies (Meta-Papers)
- Memory in the Age of AI Agents: A Survey (Hu et al., Dec 2025)
- Rethinking Memory Mechanisms of Foundation Agents in the Second Half: A Survey (2026)


### Additional Papers
1. Continual Learning / LoRA Fine-tuning (Layer 1 — Behavioral Weights)
- LoRA: Low-Rank Adaptation of Large Language Models (Hu et al., 2021)
- Progressive Neural Networks (Rusu et al., 2016 — DeepMind)
- ORCA / LLaMA Adapter / QLoRA (2023)

2. Hybrid Memory Routing (Layer 2 — Knowledge DB)
- Cognitive Architectures for Language Agents — CoALA (Sumers et al., 2023)
- HippoRAG (2024)
- Retrieval meets Long Context LLMs (Xu et al., 2023)

3. Behavioral Fingerprinting & Personalization
- Hello Again! LLM-Powered Personalized Agent for Long-Term Dialogue (2024)
- Towards Lifelong Dialogue Agents via Timeline-based Memory Management (2024)
- IMHO: Fine-tuning LLMs for Individual Communication Style (2024)

4. SLM as Orchestrator / On-Device Intelligence
- Small Language Models (SLM) Survey (2024)
- LLM in a Flash: Efficient LLM Inference with Limited Memory (Apple, 2023)
- AIOS: LLM Agent Operating System (Mei et al., 2024)

5. Evaluation & Benchmarks You'll Need
- LoCoMo: Long-Context Conversational Memory Benchmark (2024)
- LOCOMO + Mem0 evaluation framework
