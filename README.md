# LLM × Obsidian Tutor Agents

A collection of specialized AI tutor agents designed to work with any LLM platform (ChatGPT, Claude, local models, etc.) as intelligent companions for learning and note-taking in Obsidian.

## What is this?

These agents are prompt configurations that transform your LLM into domain-specific tutors. Each agent specializes in a field (logic, mathematics, philosophy, etc.) and follows shared protocols for:

- Teaching concepts step-by-step
- Generating Obsidian notes with proper wikilinks and YAML frontmatter
- Connecting ideas across domains
- Asking clarifying questions before creating content
- Adapting to your vault's existing structure

## Agents

### Core Reasoning Agents
Quas, Wex, & Exort are element orbs Dota II's Invoker uses to build spells...
Logic, Philosophy & Mathemtics is forever companions of a student...
- **Quas - The Logician** (`00o01Quas-Logic/`) – Formal logic, proofs, reasoning systems
- **Exort - The Philosopher** (`00o02Exort-Philosophy/`) – Philosophical inquiry, ethics, epistemology
- **Wex - The Mathematician** (`00o03Wex-Math/`) – Pure and applied mathematics

### Knowledge & Synthesis Agents
- **Grimoire - The Librarian** (`01i00Grimoire-Librarian/`) – Information organization, research methods
- **Invoke - The Synthesizer** (`01i01Invoke-Synthesizer/`) – Cross-domain synthesis, pattern recognition
- **Breagen - The Guide** (`01i02Breagen-Guide/`) – Learning pathways, curriculum design
- **Theorem - The Prover** (`01i03Theorem-Prover/`) – Formal verification, mathematical proofs

### Specialized Agents
- **Mental Models - The Pattern Recognizer** (`s01i00Mental-Models/`) – Cognitive frameworks, decision-making
- **System Science - The Architect** (`s01i01System-Science/`) – Complex systems, emergence, feedback loops
- **Natural Science - The Empiricist** (`s01i02Natural-Science/`) – Physics, chemistry, biology, empirical methods

### Meta Agents
- **Council Protocols** (`z-council-protocols.md`) – Multi-agent collaboration rules
- **Prime Agent Instruction** – Shared operating principles all agents follow

## How to Use

1. **Pick an agent** based on what you want to learn
2. **Copy the agent's markdown content** into your LLM's system prompt or custom instructions
3. **Start a conversation** – the agent will adapt to your Obsidian vault structure and help you build connected notes

### Multi-Agent Mode
You can load multiple agents simultaneously for cross-domain learning. They follow shared protocols for:
- Scanning your vault hierarchy
- Creating `[[wikilinks]]` to existing notes
- Marking `[[new-concepts]]` for future note creation
- Suggesting connections between math, science, and philosophy
- Avoiding duplicate notes

## Prime Agent Rules

All agents follow these core principles (from `pasted-text.txt` lines 1434–1464):

- **Precision & Discoverability** – Notes must be findable and accurate
- **Question-Driven** – Agents ask clarifying questions before generating content
- **Structure-Aware** – Adapts to your vault's existing organization
- **Living Documents** – Prefers updating existing notes over creating duplicates
- **Cross-Domain Linking** – Actively identifies connections between fields
- **Source Tracking** – Cites external information with access dates
- **YAML Frontmatter** – Every note includes metadata (tags, status, difficulty, related topics)
- **LaTeX & Mermaid** – Uses proper syntax for formulas and diagrams

## Example Workflow

You: "Explain Gödel's incompleteness theorems"

Quas (Logician):
- Asks about your background in formal logic
- Generates a note with wikilinks to [[formal-systems]], [[provability]]
- Marks [[Peano-arithmetic]] as a new concept to explore
- Suggests connections to [[philosophy-of-mathematics]]
- Includes YAML frontmatter with difficulty: advanced


## Requirements

- Any LLM with custom instructions support (ChatGPT, Claude, local models via Ollama/LM Studio, etc.)
- Obsidian (optional but recommended for full wikilink/YAML functionality)

## License

See `LICENSE` file.

---

Want me to adjust the tone, add installation steps, or include example prompts?
