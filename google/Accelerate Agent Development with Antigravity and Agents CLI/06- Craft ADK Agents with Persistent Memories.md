<link rel="stylesheet" href="./tabs.css">

# Craft ADK Agents with Persistent Memories

Large Language Models (LLMs) are inherently stateless, meaning their awareness is confined to the limited "context window" of a single API call. This makes building intelligent AI agents difficult. They require continuous access to operating instructions, factual data, and immediate conversational context to function effectively.

**So what’s the solution?**

Stateful and personal AI - starting with context engineering. To create stateful agents that remember, learn, and personalize interactions, developers must build this context for every single conversational turn. This process—context engineering—evolves beyond static prompt engineering by dynamically assembling a state-aware prompt using user data, conversation history, and external knowledge.

Throughout this course, you’ll explore the critical role of context engineering to empower you to create powerful, personalized, and persistent AI experiences. You’ll also dive into the two core components that make this possible:

1. **Sessions:** The immediate container for the entire conversation, holding the chronological history of the dialog and the agent's turn-by-turn working memory.
2. **Memory:** The mechanism for long term persistence, which captures and consolidated key information across multiple sessions to provide a continuous and personalized experience for the user.

In this course, you’ll learn how to:

* Explain the critical role of context engineering in building stateful agents.
* Distinguish between sessions and memory and explain how they collaborate to enable personalized and persistent AI experiences.
* Design and implement architectural strategies for managing context, conversation history, and long-term knowledge in production-grade agents.

## Introduction to persistence in agents

Building intelligent AI agents requires moving beyond static system instructions. Large Language Models (LLMs) process each interaction independently. To make them truly stateful, you must provide a carefully curated package of history, facts, and immediate conversational context.

In this chapter, you'll explore context engineering—the process of dynamically assembling this information to create a state-aware prompt. You'll examine the continuous lifecycle of context management. You'll also discover how to balance the need for rich Al memory against the practical constraints of API costs, quality, and latency. Finally, you’ll explore the underlying Agent Runtime infrastructure that makes data persistence possible in a production environment.

### Define context engineering

Large Language Models (LLMs) are inherently stateless. Outside of their training data, their reasoning and awareness are confined to the information provided within the "context window" of a single API call. This presents a fundamental problem: AI agents must be equipped with operating instructions, factual data, and immediate conversational information to understand their current task.

To build intelligent agents that can remember, learn, and personalize interactions, you must construct this context for every single turn of a conversation. This dynamic assembly and management of information is known as context engineering.

#### Compare prompt and context engineering

Context engineering represents a necessary evolution from traditional prompt engineering. To understand the difference, consider how they handle information:

1. **Prompt Engineering:** Focuses on crafting optimal, often static, system instructions.
2. **Context Engineering:** Addresses the entire payload, dynamically constructing a state-aware prompt based on the user, conversion history, and external data.

**Ultimately, context engineering involves strategically selecting, summarizing, and injecting different types of information to maximize relevance while minimizing noise**. Because external systems—such as RAG databases, session stores, and memory managers—hold much of this context, your agent framework must constantly orchestrate these systems to retrieve and assemble the final prompt.

**The goal of context engineering is to ensure the model has no more and no less than the most relevant information to complete its task**.

#### Analyze the anatomy of context

To achieve this "perfect recipe," it's helpful to understand exactly what ingredients go into the context window. context engineering governs the assembly of a complex payload that can include a variety of components, which can be broken down into three categories:

**Context to guide reasoning**

This category defines the agent’s fundamental reasoning patterns and available actions, dictating its behavior: 
* **System instructions:** High-level directives defining the agent's persona, capabilities, and constraints. 
* **Tool definitions:** Schemas for APIs or functions the agent can use to interact with the outside world. 
* **Few-shot examples:** Curated examples that guide the model's reasoning process via in-context learning. 

**Evidential and factual data**

This is the substantive data the agent reasons over, including pre-existing knowledge and dynamically retrieved information for the specific task; it serves as the 'evidence' for the agent's response: 

* **Long-term memory:** Persisted knowledge about the user or topic, gathered across multiple sessions. 
External knowledge: Information retrieved from databases or documents, often using  Retrieval-Augmented Generation (RAG). 
* **Tool outputs:** The data or results returned by a tool. 
Sub-agent outputs: The conclusions or results returned by specialized agents that have been delegated a specific subtask.
* **Artifacts:** Non-textual data (e.g., files, images) associated with the user or session. 

**Working context**

This final category grounds the agent in the current interaction, defining the immediate task: 

* **Conversation history:** The turn-by-turn record of the current interaction. 
* **State or scratchpad:** Temporary, in-progress information or calculations the agent uses  for its immediate reasoning process. 
* **User's prompt:** The immediate query to be addressed. 

#### Why not just include everything in the context window?

One of the biggest challenges in building a context-aware agent is dealing with an ever-growing conversation history. Although modern models can handle massive transcripts, sending the entire history every time creates two significant drawbacks:

| | |
| :-- | :-- |
| **1. Increased cost and latency** <br/>Processing a massive context window takes more time and costs more money. |  **2. "Context rot"** <br/>As the prompt gets longer, the model's ability to pay attention to the most critical information diminishes. |

Context engineering directly addresses this by dynamically compressing the history. By using techniques like summarizing older messages, or pruning irrelevant details, you preserve vital information while managing the overall token count.

#### Examine the context management lifecycle

To build the right context and keep the conversation history manageable, an agent follows a structured cycle during every single turn of a conversation:

![Context Management Lifecycle](images/context_management_lifecycle.png)

1. **Fetch context:** The agent begins by retrieving context—such as user memories, RAG documents, and recent conversation events. For dynamic context retrieval, the agent will use the user query and other metadata to identify what information to retrieve.
2. **Prepare context:** The agent framework dynamically constructs the full prompt for the LLM call. Although individual API calls may be asynchronous, preparing the context is a  blocking, "hot-path" process. The agent cannot proceed until the context is ready. 
3. **Invoke LLM and tools:** The agent iteratively calls the LLM and any necessary tools until a final response for the user is generated. Tool and model output is appended to the context.
4. **Upload context:** New information gathered during the turn is uploaded to persistent  storage. This is often a "background" process, allowing the agent to complete execution while memory consolidation or other post-processing occurs asynchronously. 

#### Work with persistence in ADK

In this course, you’ll focus on Agent Development Kit (ADK) in Gemini platform, the framework designed to empower developers to quickly build, manage, evaluate and deploy AI-powered agents. At the center of the content management lifecycle in ADK there are three fundamental components:

1. **Session:** manages the turn-by-turn state of a _single_ conversation.
2. **Memory:** provides mechanism for long-term persistence, capturing and consolidating key information across multiple sessions.
3. **Skills:** enables agents to load domain expertise on demand.

Skills superpower an agent with capabilities that can be loaded on demand. These skills can evolve and change, and the agent can develop new skills as it learns. The session serves as the temporary scratchpad for a single conversation, while the agent's memory is the meticulously organized filing cabinet, allowing it to recall key information during future interactions.

#### Work with persistence in Gemini platform

Gemini platform is a unified platform to build, deploy, govern, and optimize enterprise-grade AI agents and model-based solutions. ADK natively integrates with Gemini platform, but you can build agents without using ADK, and still benefit from Gemini platform solutions. Regarding persistence, Gemini platform includes:

1. **Session on Gemini Platform:** a managed service designed to store, query and manage history of interactions between a user and agents.
2. **Memory Bank on Gemini Platform:** a managed service that dynamically generates, persists, and provides long-term memories based on conversations between the user and your agent.
3. **Skills Registry on Gemini Platform:** a secure, private, and low-latency repository for managing agent skills.



#### Summary

Because LLMs are inherently stateless, they start completely fresh with every API call. To build intelligent, continuous experiences, you can rely on context engineering—dynamically assembling system instructions, factual data, and conversation history into an optimized prompt for every turn to prevent context rot.

### Evaluate the cost implications of agent context

As you design agents that use sessions and memory to store data across the context management lifecycle, you must also address a practical constraint: the cost of holding onto all that information.

In a simplistic architecture, a session is an immutable log of the conversation between the user and agent. However, as the conversation scales, the conversation’s token usage increases. Modern LLMs can handle long contexts, but limitations exist, especially for latency-sensitive applications:

![Context Window Limits](images/llm_context_limitations.png)

1. **Context Window Limits:** Every LLM has a maximum amount of text (context window) it can process at once. If the conversation history exceeds this limit, the API call will fail. 
2. **API Costs:** Most LLM providers charge based on the number of tokens you send and receive. Shorter histories mean fewer tokens and lower costs per turn.
3. **Latency:** Sending more text to the model takes longer to process, resulting in a slower response time for the user. Compaction keeps the agent feeling quick and responsive. 
4. **Quality:** As the number of tokens increases, performance can get worse due to additional noise in the context and autoregressive errors. 

#### Balance cost, speed, and quality

To visualize this balancing act between cost, speed, and quality, consider a familiar scenario. 

**Illustration of suitcase**
| | |
| :-- | :-- |
| ![Suitcase](images/suitcase.png)| Managing a long conversation with an agent can be compared to a savvy traveler packing a suitcase for a long trip. The suitcase represents the agent’s limited context window, and the clothes and items are the pieces of information from the conversation. If you simply try to stuff everything in, the suitcase becomes too heavy and disorganized, making it difficult to find what you need quickly—like how an overloaded context window increases processing costs and slows down response times. <br/><br/> However, if you pack too little, you risk leaving behind essential items like a passport or a warm coat, compromising the entire trip—like how an agent could lose critical context, leading to irrelevant or incorrect answers. Both the traveler and the agent operate under a similar constraint: success hinges not on how much you can carry, but on carrying only what you need. 

To ensure the agent carries only what it needs, developers rely on three primary strategies:

1. **Apply progressive disclosure**

    This architectural pattern allows agents to load context precisely when it is needed, rather than cramming thousands of tokens into a monolithic system prompt. For example, at the beginning of the conversation, the agent is given only the rules and data it needs for Step 1. Once Step 1 is successfully completed, the system (or a supervisor agent) "discloses" the instructions and data for Step 2.

2. **Implement memory compaction**

    One approach is to use compaction strategies to shrink long conversation histories, condensing dialogue to fit within the model's context window, reducing API costs and latency. As a conversation gets longer, the history sent to the model with each turn can become too large. Compaction strategies solve this by intelligently trimming the history while trying to preserve the most important context.

3. **Use contextual memory**

    A different approach is to use memory contextually. Instead of passing all the conversational history at the start of the conversation with an agent, you can look up specific information at query time. To do so, you can use tools that access external data stores. You can form these from previous conversations with users or from external data sources.

    Although it’s not conversational memory, the agent can have access to external knowledge retrieved. Your organization might have databases, wikis, or shared drives with specific information to make available to the user. You might want to disclose such information on-demand when a customer has a relevant query, rather than loading all that information in the initial context.


#### Summary

Although giving your AI agent infinite memory might seem ideal, it quickly leads to high API costs, slow responses, and degraded reasoning. To build efficient agents, you must optimize your context window—using compaction to trim active conversation histories, and relying on contextual retrieval to fetch external data only when it is strictly necessary.

### Add Skills to Agents

#### Define Agent Skills

Agent Skills are a lightweight, open format for extending AI agent capabilities with specialized knowledge and workflows.

At its core, **a skill is a folder containing a `SKILL.md` file**. This file includes metadata (name and description, at minimum) and instructions that tell an agent how to perform a specific task. Skills can also bundle scripts, reference materials, templates, and other resources.

```bash
my-skill/
├── SKILL.md      # Required: metadata + instructions
├── scripts/      # Optional: executable code (folder)
├── references/   # Optional: documentation (folder)
├── assets/       # Optional: templates, resources (folder)
└── ...           # Any additional files or directories
```

#### Evaluate the benefits of Agent Skills

Agents are increasingly capable, but often don’t have the context they need to do real work reliably. Skills solve this by packaging procedural knowledge and context that is specific to the company, team, and user into portable, version-controlled folders that agents load on demand. This gives agents the following:

1. **Domain Expertise**

    Specialized knowledge, such as legal review process, data analysis pipelines, and presentation formatting captured as reuseable instructions and resources.

2. **Repeatable Workfows**

    Multi-step tasks turned into consistent, auditable procedures.

3. **Cross-product reuse**

    Skill built once and used across any skills compatible Agent.

#### Implement Agent Skills

Agent Development Kit (ADK)'s [SkillToolset](https://google.github.io/adk-docs/skills/) enables agents to load domain expertise on demand. The SkillToolset achieves this through progressive disclosure. This architectural pattern allows agents to load context precisely when it is needed, rather than cramming thousands of tokens into a monolithic system prompt. Each pattern builds on the previous one, culminating in an agent architecture capable of dynamically expanding its own capabilities.

![ADK Agent Using Skilltoolset](images/adk_agent_using_skilltoolset.png)

* **Inline Skill:** An inline checklist - a basic, hardcoded skill implementation.
* **File-based skill:** Loading external instructions and resources.
* **External skill:** The external import. Utilizing community-driven skill repositories.
* **Meta skill:** The skill factory. A self-extending pattern where the agent writes new skills on demand.

#### Analyze the problem with monolithic prompts

Most AI agents get their domain knowledge directly from the system prompt. Developers often concatenate compliance rules, style guides, API references, and troubleshooting procedures into one massive instruction string.

This works fine when an agent only has two or three capabilities. However, when you scale up to ten or more tasks, concatenating all of those instructions into the system prompt costs thousands of tokens on every LLM call. This happens regardless of whether the user's specific query actually requires that knowledge.

The [Agent Skills specification](https://agentskills.io/specification) solves this through progressive disclosure. It breaks knowledge loading into three distinct levels: L1 metadata, L2 instructions, and L3 Resources.

![Progressive Disclosure Approach](images/progressive_disclosure_approach.png)

1. **L1 Metadata (~100 tokens per skill)**

    This includes just the skill name and description. It is loaded at startup for all skills and acts as a menu the agent scans to decide what is relevant.

2. **L2 Instructions (<5,000 tokens)**

    This is the full skill body. It is loaded via the API only when the agent explicitly activates a specific skill.

3. **L3 Resources (as needed)**

    These are external reference files like style guides or API specs. They are loaded only when the skill's instructions require them.

By using this architecture, an agent with 10 skills starts each call with roughly 1,000 tokens of L1 metadata instead of 10,000 tokens in a monolithic prompt. This translates to roughly a 90% reduction in baseline context usage.

ADK implements this through the `SkillToolset` class, which auto-generates three tools: 

* `list_skills` (L1)
* `load_skill` (L2)
* `load_skill_resource` (L3)

#### Implement progressive disclosure

To implement progressive disclosure in your agent, the SkillToolset supports four distinct patterns. These patterns range from simple, static rules to advanced, self-extending architectures. As you move from the first pattern to the fourth, your agent gains increasing autonomy over its own knowledge base.

**Pattern 1: Inline skills (the sticky note)**

The simplest pattern: a Python object with name, description, and instructions, defined directly in your agent code. This is best for small, stable rules that rarely change.

```python
# ADK Pseudocode: Pattern 1: Inline Skill
from google.adk.skills import models

seo_skill = models.Skill(
    frontmatter=models.Frontmatter(
        name="seo-checklist",
        description="SEO optimization checklist for blog posts. Covers title tags, meta descriptions, heading structure, and readability.",
    ),
    instructions=(
        "When optimizing a blog post for SEO, check each item:\n"
        "1. Title: 50-60 chars, primary keyword near the start\n"
        "2. Meta description: 150-160 chars, includes a call-to-action\n"
        "3. Headings: H2/H3 hierarchy, keywords in 2-3 headings\n"
        "4. First paragraph: Primary keyword in first 100 words\n"
        "5. Images: Alt text with keywords, compressed, descriptive names\n"
        "Review the content against each item and suggest improvements."
    ),
)
```

The `frontmatter` fields become L1 metadata, which the LLM sees in every call. The `instructions` become L2, loaded only when the agent decides this skill is relevant. When asked "Review my blog post for SEO," the agent loads this skill and applies each item systematically.

**Pattern 2: File-based skills (the reference binder)**

Inline skills work well for simple checklists. But if your skill needs reference documents (a style guide, an API spec), you need a directory.

A file-based skill lives in its own directory with a `SKILL.md` file and optional subdirectories for references, assets, and scripts. The `SKILL.md` starts with YAML frontmatter, followed by Markdown instructions.

```bash
skills/blog-writer/ 
├── SKILL.md       # L2: Instructions 
└── references/ 
      └── style-guide.md # L3: Loaded on demand
```

This design splits knowledge across two layers. The `SKILL.md` instructions (L2) tell the agent what steps to follow. The `references/style-guide.md` file (L3) provides the detailed domain knowledge for each step. The agent loads the reference only when its instructions dictate it via the `load_skill_resource` tool.

```python
# ADK Pseudocode: Pattern 2: File-Based Skill
from google.adk.skills import load_skill_from_dir

blog_writer_skill = load_skill_from_dir(
    pathlib.Path(__file__).parent / "skills" / "blog-writer"
)
```

File-based skills make knowledge reusable. Any agent that follows the [agentskills.io spec](https://agentskills.io/specification) can load the same directory. But in this scenario, you still write the `SKILL.md` yourself.

**Pattern 3: External skills (the import)**

External skills work exactly like file-based skills. The only difference is where the directory came from. Instead of writing your own `SKILL.md`, you download one from a community repository like [awesome-claude-skills](https://github.com/ComposioHQ/awesome-claude-skills) and load it with the same `load_skill_from_dir` call.

```python
# ADK Pseudocode: Pattern 3: External Skill (same API, different source)
from google.adk.skills import load_skill_from_dir

content_researcher_skill = load_skill_from_dir( 
    pathlib.Path(__file__).parent / "skills" / "content-research-writer" 
)
```

The code is identical to Pattern 2. The `agentskills.io` spec defines a universal directory format, so `load_skill_from_dir` doesn't care whether you wrote the `SKILL.md` or downloaded it. Google publishes official ADK development skills as part of Agents CLI, installable with `uvx google-agents-cli` setup.

**Pattern 4: The skill factory (meta skills)**

The first three patterns cover skills that already exist: ones you write, or ones you find. Pattern 4 closes the loop. In this pattern, the agent writes its own skills.

A meta skill is a skill whose purpose is to generate new `SKILL.md` files. An agent equipped with a meta skill becomes self-extending. It can expand its own capabilities without human intervention by writing and loading new skill definitions at runtime.

The skill creator is an inline skill whose instructions explain how to write valid `SKILL.md` files. The key is the resources field. It embeds the `agentskills.io` spec specification itself and a working example as L3 references. When asked to create a new skill, the agent reads these references and generates a spec-compliant `SKILL.md`.

```python
# ADK Pseudocode: Pattern 4: Meta Skill (The Skill Factory)
from google.adk.skills import models

skill_creator = models.Skill(
    frontmatter=models.Frontmatter(
        name="skill-creator",
        description=(
            "Creates new ADK-compatible skill definitions from requirements."
            " Generates complete SKILL.md files following the Agent Skills"
            " specification at agentskills.io."
        ),
    ),
    instructions=(
        "When asked to create a new skill, generate a complete SKILL.md file.\n\n"
        "Read `references/skill-spec.md` for the format specification.\n"
        "Read `references/example-skill.md` for a working example.\n\n"
        "Follow these rules:\n"
        "1. Name must be kebab-case, max 64 characters\n"
        "2. Description must be under 1024 characters\n"
        "3. Instructions should be clear, step-by-step\n"
        "4. Reference files in references/ for detailed domain knowledge\n"
        "5. Keep SKILL.md under 500 lines, put details in references/\n"
        "6. Output the complete file content the user can save directly\n"
    ),
    resources=models.Resources(
        references={
            "skill-spec.md": "# Agent Skills Specification (agentskills.io)...",
            "example-skill.md": "# Example: Code Review Skill...",
        }
    ),
)
```

The resources field is where the `models.Resources` class becomes essential. The references embed the `agentskills.io` spec as `skill-spec.md` and a working code-review skill as `example-skill.md`. When the agent calls `load_skill_resource("skill-creator", "references/skill-spec.md")`, it gets the full specification that governs how valid skills are structured.

**Best practice for generated skills:** Although auto-generating skills is a powerful workflow, it’s recommended using a human-in-the-loop to review the final SKILL.md. As a standard practice for any skill you build, you should test its effectiveness. You can easily do this by building robust evaluations with ADK to ensure that your skill works exactly as intended before deployment.

#### Use the skill factory

**Ask the agent:** _"I need a new skill for reviewing Python code for security vulnerabilities."_

The agent loads the skill creator, reads the spec and example via `load_skill_resource`, and generates a complete Python security review skill with valid kebab-case naming, structured instructions covering input validation, authentication, and cryptography, and a severity-based reporting format.

![ADK Web Developer Showing Instructions](images/adk_web_developer_showing_instructions.png)


The generated skill follows the same `agentskills.io` spec, so it works not just in ADK but in any compatible agent: [Gemini CLI](https://github.com/google-gemini/gemini-cli), [Claude Code](https://docs.anthropic.com/en/docs/claude-code), [Cursor](https://www.cursor.com/), and [40+ other products](https://agentskills.io/clients) that have adopted the format.

#### Assemble the skill toolset

![Progressive Disclosure Workflow](images/progressive_disclosure_approach.png)


With all four skills defined, packaging them into a `SkillToolset` and handing it to the agent takes a few lines:

```python
# ADK Pseudocode: Assemble the Skill Factory

skill_toolset = SkillToolset(
    skills=[seo_skill, blog_writer_skill, content_researcher_skill, skill_creator]
)

root_agent = Agent(
    model="gemini-2.5-flash",
    name="blog_skills_agent",
    description="A blog-writing agent powered by reusable skills.",
    instruction=(
        "You are a blog-writing assistant with specialized skills.\n"
        "Load relevant skills to get detailed instructions.\n"
        "Use load_skill_resource to access reference materials.\n"
        "Follow each skill's step-by-step instructions.\n"
        "Always explain which skill you're using and why."
    ),
    tools=[skill_toolset],
)
```

The first three skills in the list handle SEO, writing, and research. The fourth, `skill_creator`, is the factory. Ask this agent _"Create a skill for writing technical blog introductions"_ and it generates a new `SKILL.md` on the spot:

```yaml
# Generated by skill-creator
---
name: blog-intro-writer
description: Writes compelling technical blog introductions. Hooks the reader
  with a problem statement, establishes relevance, and previews what they will learn.
---

When writing a blog introduction, follow this structure:
1. Open with a specific problem the reader recognizes
2. State why it matters now (new release, scaling pain, common mistake)
3. Preview what the post covers in one sentence
4. Keep it under 100 words
```

The agent used the `seo-checklist` and `blog-writer` skills for existing tasks. When it needed a capability it didn't have, it wrote one. That new skill follows the same agentskills.io spec, so you can save it to `skills/blog-intro-writer/SKILL.md` and load it with `load_skill_from_dir` in your next session.

#### Review best practices

As you begin transitioning from monolithic prompts to a dynamic skill architecture, keep these best practices in mind to ensure your agent remains performant, maintainable, and secure:

1. **Descriptions are your API Docs**

    The `description` field is what the LLM sees at L1 to decide whether to load a skill. "SEO optimization checklist for blog posts" tells the agent exactly when to activate. "A helpful skill" does not.

2. **Start with inline, graduate to file**

    Don't over-engineer. If your skill fits in 10 lines of instructions, keep it inline. Move to a file-based skill when you need reference documents or want to reuse across agents.

3. **Review Generated skills as dependencies**

    A meta skill's output becomes your agent's behavior. Treat generated SKILL.md files like a code review. Read before you deploy.

#### Manage Agent Runtime Skill Registry

Once you have designed your agent's skills and meta-skills, you need a robust environment to manage them. Skill Registry serves as a secure, private, and low-latency repository for managing agent skills. Each skill is a self-contained package, including structural instructions, executable code, and documentation, designed to extend an agent's capabilities.

By centralizing these skills, Skill Registry empowers agents to dynamically discover and load the most relevant capabilities based on user intent, thereby optimizing performance and ensuring a secure execution environment. Skill Registry introduces two top-level, standard API entities to manage lifecycle and versioning:

* **Skill:** A mutable top-level entity containing metadata (such as display name, creation and update timestamps, and labels), the default revision, and the skill's content.
* **Skill revision:** An immutable snapshot of a specific skill version. It includes a name, a description, and an immutable reference to the parent skill resource.

You can perform a variety of actions in Skills Registry such as create, get, list, retrieve, and delete skills. Here are two of examples:

**Create a skill**

To create a new skill, use the `CreateSkill` method. This operation is a long-running operation.

```python
import agentplatform

client = agentplatform.Client(project="PROJECT_ID", location="LOCATION")

skill = client.skills.create(
    skill_id="SKILL_ID",
    display_name="DISPLAY_NAME",
    description="DESCRIPTION",
    config={
        # Local directory path (automatically compressed) or pre-zipped file path (.zip)
        "local_path": "SKILL_PATH",
    },
)
print(skill.name)
```

**Retrieve skills**

Use the `RetrieveSkills` method to find skills using semantic search. For example, you can search for skills by describing the task you want to accomplish, such as `find skills to manage cloud resources`.

```python
import agentplatform

client = agentplatform.Client(project="PROJECT_ID", location="LOCATION")

response = client.skills.retrieve(
    query="QUERY",
    config={"top_k": TOP_K},
)
for retrieved_skill in response.retrieved_skills:
    print(retrieved_skill.skill_name, retrieved_skill.description)
```

#### Summary

To effectively scale agent capabilities without overloading monolithic system prompts, you must implement progressive disclosure. The ADK SkillToolset achieves this by breaking knowledge loading into three distinct levels: L1 metadata, L2 instructions, and L3 resources, ensuring context is consumed only when specifically required. By mastering the transition from inline and file-based skills to dynamic meta-skills, and managing the entire lifecycle through the Agent Runtime Skill Registry, you build a self-extending architecture that is modular, performant, and ready for production deployment.

### Manage Data Persistence in Gemini Platform

To achieve true statefulness in production, your agents rely on the Gemini platform infrastructure to maintain continuity across interactions. This is accomplished through three core components that manage history, long-term facts, and reusable capabilities:


Click each tab to reveal content

<div class="md-tabs">
  <input type="radio" name="gemini-plat-capab" id="tab-gemini-plat-capab-1" checked>
  <label for="tab-gemini-plat-capab-1">Agent Plaform Sessions</label>
  <input type="radio" name="gemini-plat-capab" id="tab-gemini-plat-capab-2">
  <label for="tab-gemini-plat-capab-2">Agent Platform Memory Bank</label>
  <input type="radio" name="gemini-plat-capab" id="tab-gemini-plat-capab-3">
  <label for="tab-gemini-plat-capab-3">Skill Registry on Gemini Platform</label>
  <div class="tab-panel">  
    <p>Agent Platform Sessions maintains the history of interactions between a user and agents. Sessions provide definitive sources for long-term memory and conversation context.<br/>You have several options to use Agent Platform Sessions:
    <ul>
    <li><b>Agent Development Kit:</b> Once you deploy your Agent Development Kit (ADK) agent to Gemini platform, session management is handled automatically.</li>
    <li><b>API calls:</b> You can make direct API calls to sessions on Gemini platform if you don't want to use ADK.</li></ul></p>
  </div>
  <div class="tab-panel">
    <p>Memory Bank on Gemini platform lets you dynamically generate long-term memories based on conversations between the user and your agent. These memories are personalized information that persists across multiple sessions, enabling your agent to adapt and personalize responses for context and continuity.<br/>Memory Bank includes the following features:
    <ul>
    <li><b>Memory generation:</b> Create, refine, and manage memories using a large language model (LLM).</li>
    <li><b>Managed storage and retrieval:</b> Benefit from a fully managed, persistent, and accessible memory store.</li></ul></p>
  </div>
  <div class="tab-panel">
    <p>Skill Registry serves as a secure, private, and low-latency repository for managing agent skills. Each skill is a self-contained package, including structural instructions, executable code, and documentation, designed to extend an agent's capabilities.<br/><br/>By centralizing these skills, Skill Registry empowers agents to dynamically discover and load the most relevant capabilities based on user intent, thereby optimizing performance and ensuring a secure execution environment.</p>
  </div>
</div>

#### Generate memories from stored sessions

Memory Bank on Gemini platform can be used natively with Sessions to generate memories from stored sessions using the following process:

![Process to Generate Memories](images/how_to_generate_memory.png)

1. **Retrieve Memories:** As the user interacts, the agent retrieves saved memories. It can use simple retrieval for all memories, or similarity search for relevant ones, and insert them into the active prompt.
2. **CreateSession:** Create a new session at the start of a conversation to scope the agent's history, storing messages as `SessionEvents`. A user ID is required so extracted memories can be mapped to the user.
3. **ListEvents:** As the user interacts with the agent, the agent retrieves the active conversation history from the session.
4. **AppendEvent:** As the user interacts, events (user messages, agent responses, and tool actions) are uploaded to the session. This persists the history and creates a record used to generate memories.
5. **Generate Memories, Extract merge:** At a specified interval (e.g., end of a turn), the agent triggers memory generation. Facts are automatically extracted from the conversation history, making them available for current and future sessions.
6. **CreateMemory:** The agent writes memories directly to the Memory Bank. Use this "memory-as-a-tool" approach when you want the agent to have more control over exactly what facts are extracted and saved.

#### Run ADK agents in Agent Runtime

By now, you should be familiar with the concepts of sessions and memory, along with the strategies needed to optimize them. Now, it is time to explore Agent Runtime—the infrastructure where this data actually lives and how it is managed in a production environment.

At its core, Agent Runtime is a set of services that enables developers to deploy, manage, and scale AI agents in production. By managing the complex infrastructure required to scale agents in production, it allows you to focus on creating applications.

To support your development cycle, Agent Runtime offers the following services that you can use individually or in combination:

<div class="md-tabs">
  <input type="radio" name="agent-runtime-services" id="tab-agent-runtime-svc-1" checked>
  <label for="tab-agent-runtime-services-1">Managed Deployment and Scaling</label>
  <input type="radio" name="agent-runtime-services" id="tab-agent-runtime-svc-2">
  <label for="tab-agent-runtime-services-2">Custom Container Images</label>
  <input type="radio" name="agent-runtime-services" id="tab-agent-runtime-svc-3">
  <label for="tab-agent-runtime-services-3">Integrated Resources Allocation</label>
  <div class="tab-panel">  
    <p>Deploy and scale agents with a managed runtime and end-to-end management capabilities.</p>
  </div>
  <div class="tab-panel">
    <p>Customize the agent's container image with build-time installation scripts for system dependencies.</p>
  </div>
  <div class="tab-panel">
    <p>Leverage storage and compute resources associated with the Agent Runtime</p>
  </div>
</div>

#### Examine the agent deployment workflow

Here is the standard workflow for building an agent on Agent Runtime: 

1. Set up your Google project and install the latest version of the Agent Platform SDK for Python.
2. Develop an agent that can be deployed on Agent Runtime.
3. Deploy the agent on the Agent Runtime managed runtime.
4. Query the agent by sending an API request.
5. Manage and delete agents that you have deployed to Agent Runtime.

#### Manage agent state

As shown in the architecture diagram, data persistence within this runtime environment relies heavily on 3 platform features: Memory Bank, Sessions, Skills Registry.

![Agent Platform Architectuure](images/agent_platform_arch.png)


#### Summary

To scale stateful agents in a production environment, you rely on Agent Runtime to manage the underlying infrastructure. By leveraging Sessions to track immediate conversation history and Memory Bank to extract and store long-term facts, you create a continuous loop that allows your agent to learn, adapt, and personalize responses across multiple interactions.

## Maintain the history of agent interactions with sessions

Building stateful AI agents requires effectively managing information across multiple interactions. Because production environments are inherently stateless, you must persistently store conversation data and reconstruct the necessary context for every turn.

In this chapter, you’ll explore the fundamentals of session management, which serves as the definitive container for active chat threads. You’ll examine how to structure events—the chronological sequence of interactions—and how to utilize session state as a dynamic scratchpad for tracking user preferences and task progress. You’ll also discover how different architectural patterns for multi-agent systems dictate communication, and learn how to leverage dedicated services to handle the lifecycle of these sessions, from creation to persistent storage and cleanup.

### Define Sessions

A foundational element of context engineering is the session. The session encapsulates the immediate dialogue history and working memory for a single, continuous conversation. Each session is a self-contained record that is tied to a specific user. 


The session allows the agent to maintain context and provide coherent responses within the bounds of a single conversation. A user can have multiple sessions, but each one functions as a distinct, disconnected log of a specific interaction.

Every session contains two key components: the chronological history (events), and the agent's working memory (state).

|||
|:--|:--|
|**Events**<br/><small>These are building blocks of the conversation. Common types of events include user input (a message from the user), agent responses, tool calls (the agent's decision to use an external tool or API), or tool outputs (the data returned from the tool call, which the agent uses to continue reasoning)</small> | **State**<br/><small>Beyond chat history, a session often includes a state - a structured "working memory" or scratchpad. This holds temporary structured data relevant to the current conversation, like what items are in a shopping cart</small> |

#### Structure events for the API

To illustrate how this translates into code, the structure of the events is analogous to the list of content objects passed to the Gemini API. This means they share a similar format: each item represents one turn—or one event—in the conversation.

Specifically, an event is broken down into:

* **Role:** Defines who is speaking ("user" or "model").
* **Parts:** Defines the actual content of the message (text, images, tool calls, etc.).

Here is an example of how a conversation with multiple turns is formatted using these components:

```python
contents = [ 
 { 
   "role": "user", 
   "parts": [ {"text": "What is the capital of France?"} ] 
 }, { 
   "role": "model", 
   "parts": [ {"text": "The capital of France is Paris."} ] 
 } 
] 
response = client.models.generate_content( 
 model="gemini-2.5-flash", 
 contents=contents 
)
```

To make a conversation with multiple turns work, the full contents list must be sent every single time. This happens because a production agent's execution environment is typically stateless, meaning it retains no information after a request is completed. Consequently, its conversation history must be saved to persistent storage to maintain a continuous user experience.

While in-memory  storage is suitable for development, production applications should leverage robust databases to reliably store and manage sessions. For example, you can store conversation history in managed solutions like Sessions on Gemini platform.
Divider

#### Summary

A session acts as the definitive container for a single conversation, comprising the chronological event history and the agent's working memory (state). Because production environments are inherently stateless, you must persistently store this session data and pass the full conversation history to the model with every turn to maintain a continuous user experience.

### Design sessions for multi-agent systems

In a multi-agent system, multiple agents collaborate. Each agent focuses on a smaller, specialized task. For these agents to work together effectively, they must share information.  

The system's architecture defines the communication patterns the agents use to share information. A central component of this architecture is how the system handles session history—the persistent log of all interactions.

![Architectural Patterns for Multi-agent Systems](images/multi_agent_systems.svg)

#### Differentiate session history and context

Before exploring the architectural patterns for managing this history, it's crucial to distinguish it from the context sent to an LLM.

|||
|:--|:--|
| **Session history**<br/><small>Think of this as the permanent, unabridged transcript of the entire conversation.</small> | **Context**<br/><small>This is the carefully crafted information payload sent to the LLM for a single turn.</small> |

An agent might construct this context by selecting only a relevant excerpt from the history or by adding special formatting, like a guiding preamble, to steer the model's response. Remember that this section focuses on what information is passed across agents, not necessarily what context is sent to the LLM.

#### Evaluate approaches to session history

Agent frameworks handle session history for multi-agent systems using one of two primary approaches. The choice between these two patterns depends on the nature of the task and the desired collaboration style between your agents.

1. Shared unified history

    In this model, all agents in the system read from and write all events to the same, single conversation history. Every agent's message, tool call, and observation is appended to one central log in chronological order.

    |||
    |:--|:--|
    |**Best For**<br><small>Tightly coupled collaborative tasks requiring a single source of truth, such as a multi-step problem solving process where one agent's output is the direct input for the next</small>| **Processing the log** <br/><small>Even with a shared history, a sub-agent might process the log before passing it to the LLM. For instance, it could filter for a subset of relevant events or add labels to identify which agent generated each event</small>|

If you use the Agent Development Kit's (ADK) LLM-driven delegation to hand off to sub-agents, all of the intermediary events of the sub-agent are written to the same session as the root agent:

Here is an example of what this looks like in practice:

```python
from google.adk.agents import LlmAgent 

# The sub-agent has access to Session and writes events to it. 
sub_agent_1 = LlmAgent(...) 

# Optionally, the sub-agent can save the final response text (or structured  output) to the specified state key.  
sub_agent_2 = LlmAgent( 
 ..., 
 output_key="..." 
) 

# Parent agent. 
root_agent = LlmAgent( 
 ..., 
 sub_agents=[sub_agent_1, sub_agent_2] 
)
```

2. Separate individual histories

    In the separate, individual histories model, each agent maintains its own private conversation history and functions like a black box to other agents. All internal processes—such as intermediary thoughts, tool use, and reasoning steps—are kept within the agent's private log and are not visible to others.

    |||
    |:--|:--|
    |**Communication**<br><small>Occurs only through explicit messages, where an agent shares its final output, not its process</small>| **Implementation** <br/><small>The interaction is typically implemented either using agent as tools (where one agent invokes another as though it were a standard tool, passing inputs and receiving a final, self-contained output) or the Agent-to-Agent (A2A) Protocol (where agents use a structured protocol for direct communication)</small>|

#### Summary

When designing a multi-agent system, your session architecture dictates how your agents collaborate. Choose a shared history for tightly coupled tasks where agents need full visibility into the chronological conversation log, or opt for separate histories when agents should act as independent "black boxes" that communicate only through final outputs.

### Examine the session object

When a user starts interacting with your agent, the `SessionService` creates a `Session` object (`google.adk.sessions.Session`). This object acts as the container holding everything related to that one specific chat thread.

To understand how this container is structured, here are its key properties:

<div class="md-tabs">
  <input type="radio" name="session-service-props" id="tab-session-service-props-1" checked>
  <label for="tab-session-service-props-1">Identification (id, appName, userId)</label>
  <input type="radio" name="session-service-props" id="tab-session-service-props-2">
  <label for="tab-session-service-props-2">History (events)</label>
  <input type="radio" name="session-service-props" id="tab-session-service-props-3">
  <label for="tab-session-service-props-3">Session state (state)</label>
  <input type="radio" name="session-service-props"
  id="tab-session-service-prop-4">
  <label for="tab-session-service-prop-4">Activity tracking (lastUpdateTime)</label>  
  <div class="tab-panel">  
    <p>Unique labels for the conversation.<br/>
    <ul>
    <li><code>id:</code> A unique identifier for this specific conversation thread, essential for retrieving it later. A <code>SessionService</code> object can handle multiple session(s). This field identifies which particular session object we are referring to. For example, <code>"test_id_modification"</code>.</li>
    <li><code>app_name:</code> Identifies which agent application this conversation belongs to. For example, <code>"id_modifier_workflow"</code>.</li>
    <li><code>userId:</code> Links the conversation to a particular user.</li></ul></p>
  </div>
  <div class="tab-panel">
    <p>A chronological sequence of all interactions (Event objects – user messages, agent responses, tool actions) that have occurred within this specific thread).</p>
  </div>
  <div class="tab-panel">
    <p>A place to store temporary data relevant only to this specific, ongoing conversation. This acts as a scratchpad for the agent during the interaction.</p>
  </div>
  <div class="tab-panel">
    <p>A timestamp indicating the last time an event occurred in this conversation thread.</p>
  </div>
</div>

#### Review a practical example

Here is how you can examine these session properties in practice using Python: 

```python
from google.adk.sessions import InMemorySessionService, Session

# Create a simple session to examine its properties
temp_service = InMemorySessionService()
example_session = await temp_service.create_session(
    app_name="my_app",
    user_id="example_user",
    state={"initial_key": "initial_value"} # State can be initialized
)

print(f"--- Examining Session Properties ---")
print(f"ID (`id`):                {example_session.id}")
print(f"Application Name (`app_name`): {example_session.app_name}")
print(f"User ID (`user_id`):         {example_session.user_id}")
print(f"State (`state`):           {example_session.state}") # Note: Only shows initial state here
print(f"Events (`events`):         {example_session.events}") # Initially empty
print(f"Last Update (`last_update_time`): {example_session.last_update_time:.2f}")

print(f"---------------------------------")

# Clean up (optional for this example)
await temp_service.delete_session(app_name=example_session.app_name,
                    user_id=example_session.user_id, session_id=example_session.id)

	print("The final status of temp_service - ", temp_service)
```

#### Sessions and state explained
Here's an explanations of short-term agent memory, the difference between events and state, and multi-agent collaboration:

If inline vide is not visible, [watch on YouTube from here](https://www.youtube.com/embed/vfVcDUCucSs)

<iframe width="560" height="315" 
  src="https://www.youtube.com/embed/vfVcDUCucSs" 
  title="How to add short-term memory to your AI agent (Sessions & State Explained)" 
  frameborder="0" 
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
  referrerpolicy="strict-origin-when-cross-origin" 
  allowfullscreen>
</iframe>

#### Summary

The session object is the definitive programmatic container for an active chat thread. By storing unique identifiers, the chronological event history, the agent's scratchpad state, and activity timestamps, this object holds all the necessary data to maintain continuity and context for a specific user's conversation.

### Explore state and the session's scratchpad

Within each session (your conversation thread), the state attribute acts like the agent's dedicated scratchpad for that specific interaction. While session.events holds the full history, session.state is where the agent stores and updates dynamic details needed during the conversation.

#### Define session.state

Conceptually, `session.state` is a collection (dictionary or Map) holding key-value pairs. It is designed for information the agent needs to recall or track to make the current conversation effective. Common use cases include:

* **Personalizing interactions:** Remember user preferences mentioned earlier (e.g., `'user_preference_theme': 'dark'`).
* **Tracking task progress:** Keep tabs on steps in a multi-turn process (e.g., `'booking_step': 'confirm_payment'`).
* **Accumulating information:** Build lists or summaries (e.g., `'shopping_cart_items': ['book', 'pen']`).
* **Making informed decisions:** Store flags or values influencing the next response (e.g., `'user_is_authenticated': True`).

#### Use state in agent instructions

When working with `LlmAgent` instances, you can directly inject session state values into the agent's instruction string using a simple templating syntax. This allows you to create dynamic and context-aware instructions without relying solely on natural language directives.

To inject a value from the session state, enclose the key of the desired state variable within curly braces: `{key}`. The framework will automatically replace this placeholder with the corresponding value from `session.state` before passing the instruction to the LLM.

Here is an example of injecting a `{topic}` state variable into an instruction:

```python
from google.adk.agents import LlmAgent
story_generator = LlmAgent(
    name="StoryGenerator",
    model="gemini-flash-latest",
    instruction="""Write a short story about a cat, focusing on the theme: {topic}."""
)
```

#### Update state

State should always be updated as part of adding an Event to the session history using `session_service.append_event()`. This ensures changes are tracked, persistence works correctly, and updates are thread-safe.

There are three primary ways to update your state depending on the complexity of your needs:

1. **The easy way (output_key)**

    This is the simplest method for saving an agent's final text response directly into the state.

    When defining your `LlmAgent`, simply specify the output_key:

    ```python
    # Define agent with output_key
    greeting_agent = LlmAgent(
      name="Greeter",
      model="gemini-flash-latest", # Use a valid model
      instruction="Generate a short, friendly greeting.",
      output_key="last_greeting" # Save response to state['last_greeting']
    )
    ```

2. **The standard way (`EventActions.state_delta`)**

For more complex scenarios (updating multiple keys, non-string values, specific scopes like `user:` or `app:`, or updates not tied directly to the agent's final text), you manually construct the `state_delta` within `EventActions`.

Here is an example of manually constructing a `state_delta` for these types of complex updates:

```python
from google.adk.sessions import InMemorySessionService, Session
from google.adk.events import Event, EventActions
from google.genai.types import Part, Content
import time

# --- Setup ---
session_service = InMemorySessionService()
app_name, user_id, session_id = "state_app_manual", "user2", "session2"
session = await session_service.create_session(
    app_name=app_name,
    user_id=user_id,
    session_id=session_id,
    state={"user:login_count": 0, "task_status": "idle"}
)
print(f"Initial state: {session.state}")

# --- Define State Changes ---
current_time = time.time()
state_changes = {
    "task_status": "active",              

    # Update session state
    "user:login_count": session.state.get("user:login_count", 0) + 1, 

    # Update user state
    "user:last_login_ts": current_time,   # Add user state
    "temp:validation_needed": True        # Add temporary state (will be discarded)
}

# --- Create Event with Actions ---
actions_with_update = EventActions(state_delta=state_changes)
# This event might represent an internal system action, not just an agent response
system_event = Event(
    invocation_id="inv_login_update",
    author="system", # Or 'agent', 'tool' etc.
    actions=actions_with_update,
    timestamp=current_time
    # content might be None or represent the action taken
)

# --- Append the Event (This updates the state) ---
await session_service.append_event(session, system_event)
print("`append_event` called with explicit state delta.")

# --- Check Updated State ---
updated_session = await session_service.get_session(app_name=app_name,
    user_id=user_id,
    session_id=session_id)
print(f"State after event: {updated_session.state}")
# Expected: {'user:login_count': 1, 'task_status': 'active', 'user:last_login_ts': <timestamp>}
# Note: 'temp:validation_needed' is NOT present.
```

**3. Via `CallbackContext` or `ToolContext`**

Modifying state within agent callbacks (e.g., `on_before_agent_call`, `on_after_agent_call`) or tool functions is best done using the state attribute of the `CallbackContext` or `ToolContext` provided to your function.

Here is an example of how this is applied in a callback or tool function:

```python
callback_context.state['my_key'] = my_value
tool_context.state['my_key'] = my_value
from google.adk.agents import CallbackContext # or ToolContext
def my_callback_or_tool_function(
      context: CallbackContext, # Or ToolContext
      # ... other parameters ...
    ):

    # Update existing state
    count = context.state.get("user_action_count", 0)
    context.state["user_action_count"] = count + 1

    # Add new state
    context.state["temp:last_operation_status"] = "success"
```

#### Summary

While events act as your permanent transcript, state acts as your agent's quick-access scratchpad. By updating this state alongside events, you can efficiently track progress, store user preferences, and dynamically inject variables into agent instructions without forcing the model to reread the entire conversation history.

### Manage sessions with a SessionService

You don't typically create or manage `Session` objects directly. Instead, you use a `SessionService`. This service acts as the central manager responsible for the entire lifecycle of your conversation sessions.

Its core responsibilities include:

1. **Starting new conversations:** creating a fresh `Session` object when a user begins an interaction. 
2. **Resuming existing conversations:** retrieving a specific `Session` (using its ID) so agent can continue where it left off.
3. **Saving progress:** appending new interactions (`Event` objects) to a Session's history. This is also the mechanism through which a session state gets updated.
4. **Listing conversations:** Finding the active session threads for a particular user and application.
5. **Cleaning up:** Deleting `Session` objects and their associated data when conversations are finished or no longer needed.

#### Explore SessionService implementations

The Agent Development Kit provides three primary `SessionService` implementations depending on your environment and persistence needs:

1. `InMemorySessionService`
    * **How it works** Stores all session data directly in the application's memory. 
    * **Persistence** _None_. All conversation data is lost if the application restarts.
    * **Requires** Nothing extra!
    * **Best for** Quick development, local testing, examples, and scenarios where long-term persistence isn't required.

#### Practical example 

Here’s an example of how you can initialize an in-memory service:

```python
from google.adk.sessions import InMemorySessionService

session_service = InMemorySessionService()
```

2. `VertexAiSessionService`

    * **How it works** Uses Google Cloud Agent Platform infrastructure via API calls for session management. 
    * **Persistence** _Yes_. Data is managed reliably and scalably via Agent Runtime.
    * **Requires** A Google Cloud project (`pip install vertexai`), a Google Cloud storage bucket, and an Agent Runtime resource name/ID.
    * **Best for** Scalable production applications deployed on Google Cloud, especially when integrating with other Agent Platform features.
    
    To view your sessions in the Gemini platform UI, navigate to Agent Runtime, and then to Sessions:

    ![Agent Platform UI showing Sessions Tab](images/view_sessions_in_gemini_platform.png)

3. `DatabaseSessionService`

    * **How it works** Connects to a relational database (e.g., PostgreSQL, MySQL, SQLite) to store session data persistently in tables. 
    * **Persistence** _Yes_. Data survives application restarts.
    * **Requires** A configured database.
    * **Best for** Applications needing reliable, persistent storage that you manage yourself.

Here’s an example of how you can initialize a database service:

```python
from google.adk.sessions import DatabaseSessionService
db_url = "sqlite+aiosqlite:///./my_agent_data.db"

session_service = DatabaseSessionService(db_url=db_url)
```

Once configured, you can view the sessions table in your database:

![Terminal Output showing PostgreSQL database sessions](images/view_database_sessions.png)

#### Examine the session lifecycle

Here is a simplified flow of how `Session` and `SessionService` work together during a conversation turn:

![How Session And SessionService work together](images/how_session_and_sessionservice_work_together.jpg)

1. **Start or resume** Your application uses the `SessionService` to either `create_session` (for a new chat) or uses an existing session ID.
2. **Context provided** The Runner gets the appropriate `Session` object from the appropriate service method, providing the agent with access to the corresponding session's state and events.
3. **Agent processing** The user prompts the agent with a query. The agent analyzes the query and potentially the session state and events history to determine the response.
4. **Response and state update** The agent generates a response (and potentially flags data to be updated in the state). The Runner packages this as an `Event`.
5. **Save interaction** The Runner calls `sessionService.append_event(session, event)` with the session and the new event as the arguments. The service adds the `Event` to the history and updates the session's state in storage based on information within the event. The session's `last_update_time` also gets updated.
6. **Ready for next** The agent's response goes to the user. The updated `Session` is now stored by the `SessionService`, ready for the next turn (which restarts the cycle at step 1, usually with the continuation of the conversation in the current session).
7. **End conversation** When the conversation is over, your application calls `sessionService.delete_session(...)` to clean up the stored session data if it is no longer required.

This cycle highlights how the `SessionService` ensures conversational continuity by managing the history and state associated with each `Session` object.

#### Persistence and user preference stores
Here is an overview of how to enable persistent chat sessions and integrate a user preference store for long-term personalization:

If inline vide is not visible, [watch on YouTube from here](https://www.youtube.com/watch?v=HDqzJJhZsxw)

<iframe width="560" height="315" 
  src="https://www.youtube.com/watch?v=HDqzJJhZsxw" 
  title="How to add persistent memory to your AI agent" 
  frameborder="0" 
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" 
  referrerpolicy="strict-origin-when-cross-origin" 
  allowfullscreen>
</iframe>

#### Summary

While the Session object holds the data, the SessionService is the engine that drives it. By managing the creation, retrieval, and persistent storage of sessions, this service ensures that your agents can maintain continuous, stateful conversations across multiple turns and even application restarts.

##  Build long-term persistence with memories

While session history allows an agent to hold a continuous conversation, true intelligence requires a deeper level of personalization. A robust memory system transforms a standard chatbot into a highly capable agent by actively curating, storing, and retrieving specific facts about the user over time. By moving beyond raw chat logs, memory systems compact context, enable autonomous self-improvement, and ultimately make the agent an expert on the specific user it serves.

In this chapter, you’ll explore the memory lifecycle—the sophisticated pipeline that autonomously transforms conversational noise into structured, persistent insights. You'll examine the anatomy of agent memory, comparing declarative knowledge with procedural playbooks, and learn how to implement storage architectures that balance semantic relevance with retrieval performance. Finally, you'll discover how to orchestrate memory generation and retrieval, ensuring your agent maintains a coherent, evolving understanding of the user while managing computational costs and latency.


### Define memory

Memory and sessions share a deeply symbiotic relationship: Sessions are the primary data source for generating memories, and memories are a key strategy for managing the size of a session. **A memory is a snapshot of extracted, meaningful information from a conversation or data source**. It’s a condensed representation that preserves important context, making it useful for future interactions. Generally, memories are persisted across sessions to provide a continuous and personalized experience.

As a specialized, decoupled service, a “memory manager” provides the foundation for multi-agent interoperability. Memory managers frequently use framework-agnostic data structures, like simple strings and dictionaries. This allows agents built on different frameworks to connect to a single memory store, enabling the creation of a shared knowledge base that any connected agent can utilize.

#### Identify memory system capabilities

Storing and retrieving memories is crucial for building sophisticated and intelligent agents. A robust memory system transforms a basic chatbot into a truly intelligent agent by unlocking several key capabilities:

1. **Personalization** The most common use case is to remember user preferences, facts, and past interactions to tailor future responses. For example, remembering a user's favorite sports team or their preferred seat on an airplane creates a more helpful and  personal experience.

2. **Context window management** As conversations become longer, the full history can exceed an LLM's context window. Memory systems can compact this history by creating summaries or extracting key facts, preserving context without sending thousands of tokens in every turn. This reduces both cost and latency. 

3. **Data mining and insight** By analyzing stored memories across many users (in an aggregated, privacy-preserving way), you can extract insights from the large volume of data. For example, a retail chatbot might identify that many users are asking about the return policy for a specific product, flagging a potential issue.

4. **Agent self-improvement and adaptation** The agent learns from previous runs by creating procedural memories about its own performance—recording which strategies, tools, or reasoning paths led to successful outcomes. This enables the agent to build a playbook of effective solutions, allowing it to adapt and improve its problem-solving over time.

#### Examine the collaborative memory stack

Creating, storing, and utilizing memory in an AI system is a collaborative process. Each component in the stack—from the end-user to the developer's code—has a distinct role to play. 

Here is a diagram illustrating the flow of information between sessions, memory, and external knowledge:

![Flow of information between sessions, memory, and external knowledge](images/flow_of_info.jpg)

1. **The user:** Provides the raw source data for memories. For example, there might be an external authentication that allows us to identify the user.
2. **The agent (developer logic - conversation start):** Configures how to decide what and when to remember,  orchestrating calls to the memory manager. In simple architectures, the developer can implement the logic such that memory is *always* retrieved and *always* triggered-to-be generated.
3. **The agent (developer logic - conversation utterance):** In more advanced architectures, the developer may implement memory-as-a tool, where the agent (via LLM) decides when memory should be retrieved or generated.
4. **The agent framework (e.g., ADK, LangGraph):** Provides the structure and tools for memory interaction, defines how the developer's logic can access conversation history and interact with the memory manager, but it doesn't manage the long-term storage itself. It also defines how to stuff retrieved memories into the context window.
5. **The session storage (e.g., Agent Platform Sessions):** Stores the turn-by-turn conversation of the session. The raw dialogue will be ingested into the memory manager in order to generate memories.
6. **The memory manager (e.g., Agent Platform Memory Bank):** Handles the storage, retrieval, and compaction of memories. The mechanisms to store and retrieve memories depend on what provider is used. This is the specialized service or component that takes the potential memory identified by the agent and handles its entire lifecycle.
7. **External knowledge database:** Handles external information that the agent has access to. This information might include website FAQs, internal relevant documents, skills, or databases.

This division of responsibilities lets developers focus on the agent's unique logic. They do not have to build complex underlying infrastructure for memory persistence and management. It is important to recognize that a memory manager is an active system, not just a passive vector database. While it uses similarity search for retrieval, its core value lies in its ability to intelligently extract, consolidate, and curate memories over time. Managed memory services, like Memory Bank on Gemini platform, handle this entire lifecycle of memory generation and storage for you.

#### Compare memory and RAG

The ability to intelligently fetch relevant context is why memory is frequently compared to another key architectural pattern: Retrieval-Augmented Generation (RAG). However, they are built on different architectural principles, as RAG handles static, external data while memory curates dynamic, user-specific context.

They fulfill two distinct and complementary roles:

* **RAG** makes the agent an expert on facts.
* **Memory** makes the agent an expert on the user.

Ultimately, a truly intelligent agent needs both. RAG provides it with expert knowledge of the world, while memory provides it with an expert understanding of the user it's serving.

#### Choose the right memory service

In addition to Memory Bank, the Python ADK ships three `MemoryService` implementations. Use the following comparison to decide which is the best fit for your agent.

1. `InMemoryMemoryService`
    * **Persistence:** None (data is lost on restart)
    * **Primary use case:** Prototyping, local development, and simple testing.
    * **Memory extraction:** Stores full conversation
    * **Search capability:** Basic keyword matching.
    * **Setup complexity:** None. It's the default.
    * **Dependencies:** None
    * **When to use it:** When you want to search across multiple sessions’ chat histories for prototyping.

2. **VertexAiMemoryBankService**
    * **Persistence:** Yes (Managed by Gemini platform)
    * **Primary use case:** Building meaningful, evolving memories from user conversations.
    * **Memory extraction:** Extracts meaningful information from conversations and consolidates it with existing memories (powered by LLM).
    * **Search capability:** Advanced semantic search.
    * **Setup complexity:** Low. Requires an Agent Runtime instance on Gemini platform.
    * **Dependencies:** Google Cloud Project, Gemini platform API
    * **When to use it:** When you want your agent to remember and learn from past interactions.

3. **VertexAiRagMemoryService**
* **Persistence:** Yes (stored in Knowledge Engine)
* **Primary use case:** Vector-search retrieval over the full conversation corpus, or alongside other RAG-indexed content.
* **Memory extraction:** Stores full conversation, indexed by Knowledge Engine.
* **Search capability:** Vector similarity search over Knowledge Engine.
* **Setup complexity:** Medium. Requires Knowledge Engine.
* **Dependencies:** Google Cloud Project, Knowledge Engine, the Agent Platform SDK (optional install).
* **When to use it:** When you already have RAG infrastructure or want to retrieve over raw conversation transcripts.

#### Summary

Memory transforms basic chatbots into intelligent agents through personalization and context management. It relies on a collaborative stack of components to handle the entire memory lifecycle. Ultimately, while RAG makes an agent an expert on worldly facts, dynamic memory makes it an expert on the user.

### Analyze the anatomy of agent memory

A robust memory system is what transforms a basic chatbot into a truly intelligent agent. Achieving that requires dissecting the anatomy of memory down to its core components to see exactly how context is structured, categorized, and stored over time.

#### Categorize types of memory 

An agent's memory can be categorized by how the information is stored and how it was captured. These different types of memory work together to create a rich, contextual  understanding of a user and their needs. Across all types of memories, the rule stands that  memories are descriptive, not predictive. A “memory” is an atomic piece of context that is returned by the memory manager and used by the agent as context. 

While the exact schema can vary, a single memory generally consists of two main components:

Click each tab to reveal content

<div class="md-tabs">
  <input type="radio" name="memory-types" id="tab-memory-types-1" checked>
  <label for="tab-memory-types-1">Content</label>
  <input type="radio" name="memory-types" id="tab-memory-types-2">
  <label for="tab-memory-types-2">Metadata</label>
  <input type="radio" name="memory-types" id="tab-memory-types-3">  
  <div class="tab-panel">  
    <p>The substance of the memory that was extracted from the source data (i.e. the  raw dialogue of the session). Crucially, the content is designed to be framework-agnostic,  using simple data structures that any agent can easily ingest.<br/>The content can either be  structured or unstructured data:<br/>
    <ul>
    <li><b>Structured memories:</b> Include information typically  stored in universal formats like a dictionary or JSON. Its schema is typically defined by the  developer, not a specific framework. For example, <code>{“seat_preference”: “Window”}</code>.</li>  
    <li><b>Unstructured memories:</b> Natural language descriptions that capture the essence of a  longer interaction, event, or topic. For example, <code>“The user prefers a window seat.”</code></li></ul></p>
  </div>
  <div class="tab-panel">
    <p>Metadata provides context about the memory, typically stored as a simple string. This can include a unique identifier for the memory, identifiers for the “owner” of the memory, and  labels describing the content or data source of the memory.</p>
  </div>
</div>

#### Categorize types of information 

Beyond their basic structure, memories can be classified by the fundamental type of knowledge they represent.

|||
|:--|:--|
|**Semantic Memory**|Semantic memory is the Agent's structured repository of structured facts, concepts, and world knowledge. It is completely detacted from personal experience, specific timelines, or individual users. This is the bedrock of the agent's personal intelligence and domain expertise|
|**Episodic memory ("What happened?")**|Episodic memory is the agent's record of specific experiences, past interactions, and unique user events. Unlike semantic memory, episodic memory is deeply tied to a specific timeline and context. It allows the agent to recall _"history"_ of its relationship with a user or task|
|**Procedural memory ("How to do it")**| Procedural memory is the agent's knowledge of skills, workflows, and operational execution. Instead of storing facts, it stores the precise sequence of actions required to accomplish a goal. It dictates _how_ the agent interacts with its environment and utilizes tools|

#### Compare organization patterns for semantic memory

Once a memory is created, the next question is how to organize it. Memory managers typically employ one or more of the following patterns to organize memories: Structured user profile, collections, and "rolling summary". 

These patterns define how individual memories relate to each other and to the user:

<div class="md-tabs">
  <input type="radio" name="sem-mem-org" id="tab-sem-mem-org-1" checked>
  <label for="tab-sem-mem-org-1">Structure User Profile</label>
  <input type="radio" name="sem-mem-org" id="tab-sem-mem-org-2">
  <label for="tab-sem-mem-org-2">Collections</label>
  <input type="radio" name="sem-mem-org" id="tab-sem-mem-org-3">
  <label for="tab-sem-mem-org-3">Rolling Summary</label>  
  <div class="tab-panel">  
    <p>
    <ul>
    <li><b>Number of memories per user:</b> Multiple core facts about a user, like a contact card that is continuously updated with new, stable information.</li>
    <li><b>Content:</b> It's designed for quick lookups of essential, factual information like names, preferences, and account details.</li>
    <li><b>Best for:</b> Optimized for low-latency retrieval within a succinct, consistent format.
    Processing time: At generation-time (on saving memories), it extracts the facts and consolidates them into the defined structure, using an LLM to judge if fields need updating.</li>
  </ul></p>
  </div>
  <div class="tab-panel">  
    <p>
    <ul>
    <li><b>Number of memories per user:</b> Multiple self-contained, natural language memories for a single user.</li>
    <li><b>Content:</b> Each memory is a distinct event, summary, or observation, although there may be multiple memories in the collection for a single high-level topic.</li>
    <li><b>Best for:</b> Storing and searching through a larger, less structured pool of information related to specific goals or topics.</li>
    <li><b>Processing time:</b> At retrieval-time (on querying memories).</li>
  </ul></p>
  </div>
  <div class="tab-panel">  
    <p>
    <ul>
    <li><b>Number of memories per user:</b> Single, evolving memory that represents a natural-language summary of the entire user-agent relationship.</li>
    <li><b>Content:</b> All information about all user conversations is summarized and stored in natural language.</li>
    <li><b>Best for:</b> Compacting long sessions, preserving vital information while managing the overall token count.</li>
    <li><b>Processing time:</b> Both at retrieval and generation time.</li>
  </ul></p>
  </div>
</div>

You trigger the generation of memories by providing a conversation history (events) to the `GenerateMemories` or `IngestEvents` methods. For both structured and natural language memories, Memory Bank uses LLMs to extract meaningful information from the data sources and consolidate it with existing memories.

The difference comes at the time when they extract memories from your content. IngestEvents only tries to do this when a configurable triggering criteria is met, and GenerateMemories processes the content immediately.

Let’s explore a few examples of how you would implement these patterns:

**Implement structured user profile**

Memory Bank profiles aligns with the Gemini platform schema which is based on the OpenAPI schema:

```python
from pydantic import BaseModel, Field
from typing import Literal

class UserProfile(BaseModel):
    name: str = Field(
      description="Name of the user.")
    technical_stack: str = Field(
      description="Comma-separated list tools or languages used by the user.")
    primary_goal: str = Field(
      description="The main objective the user is pursuing.")
    expertise_level: str = Field(
      description="Current skill level (e.g., Junior, Senior).")
    job_status: Literal['unemployed', 'part_time', 'full_time', 'student'] = Field(
      description="The job status of the individual")
```
Upload the schemas to Memory Bank where each schema is identified by a unique ID:

```python
schema_config = {
  "id": "user-profile",
  "memory_schema": UserProfile.model_json_schema()
}

agent_engine = client.agent_engines.create(
    config={
        "context_spec": {
            "memory_bank_config": {
                "structured_memory_configs": [
                    {
                        "schema_configs": [schema_config]
                    }
                ]
            }
        }
    }
)
```

Once generated, you can retrieve the consolidated profile for a specific scope using the RetrieveProfiles method. This returns the most up-to-date data mapped to your schema:

```python
result = client.agent_engines.memories.retrieve_profiles(
  name=agent_engine.api_resource.name,
  scope={"user_id": "123"},
)

# Accessing the data
for profile in result.profiles.values():
  print(profile)
  # Output: {'technical_stack': 'ADK, Python', 'job_status': 'student', ...}
```

**Implement collections**

Use `IngestEvents` with `direct_contents_source` in a direct payload:

```python
client.agent_engines.memories.ingest_events(
    name=agent_engine.api_resource.name,
    stream_id="my-custom-stream",
    direct_contents_source={
        "events": [
            {
                "content": {
                    "role": "user",
                    "parts": [{"text": "My favorite color is blue."}]
                },
                "event_id": "event-1" # Optional, used for deduplication.
            }
        ]
    },
    generation_trigger_config={
        "generation_rule": {
            "event_count": 10
        }
    },
    scope={"user_id": "123"}
)
```

Then, use `RetrieveMemories`, which (by default) only retrieves collections of unstructured memories:

```python
results = client.agent_engines.memories.retrieve(
    name=agent_engine.api_resource.name,
    scope={"user_id": "123"}
)
```

#### Review storage architectures

Once you have determined how to organize your memories, you need to decide where they will live. The storage architecture is a critical decision that determines how quickly and intelligently an agent can retrieve memories. The choice of architecture defines whether the agent excels at finding conceptually similar ideas, understanding structured relationships, or both.

Memory Bank abstracts away this decision, providing the ability to store entities directly as well as their embeddings to provide semantic similarity search in addition to exact keyword search.


#### Determine creation mechanisms

You can also classify memories by how they are created. When building an agent, you must consider both how the information is derived and where the extraction logic itself is located.

<div class="md-tabs">
  <input type="radio" name="creation-mechanisms" id="tab-creation-mechanisms-1" checked>
  <label for="tab-creation-mechanisms-1">By method of derivation</label>
  <input type="radio" name="creation-mechanisms" id="tab-creation-mechanisms-2">
  <label for="tab-creation-mechanisms-2">By location of extraction logic</label>
  <div class="tab-panel">
    <p>
    <ul>
    <li><b>Explicit memories:</b> Created when the user gives a direct command to your agent to remember something (e.g., <i>"Remember my anniversary is October 26th"</i>).</li>
    <li><b>Implicit memories:</b> Created when your agent infers and extracts information from the conversation without a direct command (e.g., <i>"My anniversary is next week. Can you help me find a gift for my partner?"</i>).</li>
    </ul>
    </p>
  </div>
  <div class="tab-panel">
    <p>
    <ul>
    <li><b>Internal memory:</b> Memory management that is built directly into the agent framework you are using. It is convenient for getting started but often lacks advanced features. While you can use external storage, the mechanism for generating the memories remains internal to your agent.</li>
    <li><b>External memory:</b> Uses a separate, specialized service dedicated exclusively to memory management (e.g., Memory Bank on Gemini platform, Memo, Zep). Your agent framework makes API calls to this external service to store, retrieve, and process memories. This approach provides you with sophisticated features like semantic search, entity extraction, and automatic summarization by offloading the complex tasks to a purpose-built tool.</li>
    </ul>
    </p>
  </div>
</div>

#### Define memory scope

Memory scope defines the entity used to aggregate and retrieve information, impacting how context is shared. There are three primary scopes:

1. **User-level Scope:** tied to a specific user ID to provide a continuous, personalized experience across all sessions.
2. **Session-level Scope:** used for compacting long conversations into concise facts isolated to a single session.
3. **Application-level Scope:** provides shared global context accessible by all users, such as system-wide knowledge or procedural instructions.

#### Define multimodal memory

"Multimodal memory" is a crucial concept that describes how your agent handles non-textual information, like images, videos, and audio. The key is to distinguish between the data the memory is derived from (its source) and the data the memory is stored as (its content).

<div class="md-tabs">
  <input type="radio" name="multimodal-mem-types" id="tab-multimodal-mem-types-1" checked>
  <label for="tab-multimodal-mem-types-1">By method of derivation</label>
  <input type="radio" name="multimodal-mem-types" id="tab-multimodal-mem-types-2">
  <label for="tab-multimodal-mem-types-2">By location of extraction logic</label>
  <div class="tab-panel">
    <p>
    This is the most common implementation. Your agent can process various data types—text, images, audio—but the memory it creates is a textual insight derived from that source. For example, if your agent processes a user's voice memo, it doesn't store the audio file itself; instead, it transcribes the audio and creates a textual memory like, <i>"User expressed frustration about the recent shipping delay."</i>
    </p>
  </div>
  <div class="tab-panel">
    <p>
    This is a more advanced approach where the memory itself contains non-textual media. The agent doesn't just describe the content; it stores the content directly. For example, a user can upload an image and say <i>"Remember this design for our logo."</i> The agent creates a memory that directly contains the image file, linked to the user's request.
    </p>
  </div>
</div>

Here is an example of providing a multimodal input stream to the agent:

```python

with open(file_name, "rb") as f:
    inline_data = f.read()

events =  [
  {
    "content": {
      "role": "user",
      "parts": [
        {"text": "This is my dog"},
        {
          "inline_data": {
            "mime_type": "image/jpeg",
            "data": inline_data
          }
        },
        {
          "file_data": {
            "file_uri": "gs://cloud-samples-data/generative-ai/image/dog.jpg",
            "mime_type": "image/jpeg"
          }
        },
      ]
    }
  }
]
```

#### Summary

Building an effective memory system requires strategic decisions around how information is organized, stored, and scoped. Agents classify knowledge into semantic, episodic, or procedural types, which can be organized as structured user profiles, collections, or rolling summaries. You can generate these memories either explicitly or implicitly, managing them through internal framework tools or robust external services like Memory Bank on Gemini platform. Ultimately, mastering these foundational mechanics, including how to distinguish between multimodal sources and multimodal content, ensures your agent can access the right context for the right user at exactly the right time.

### Set up Memory Bank on Gemini platform

To use Memory Bank on Gemini platform, you must first create and configure a Memory Bank instance. This instance manages your memories and can be easily integrated with your agents across various runtimes.

Setting up your Memory Bank involves three distinct tasks:

1. Create a Memory Bank
2. Manage access permissions
3. Configure the rules for your Memory Bank

#### 1. Create a Memory Bank

In the creation you pass in the configuration the rules for your Memory Bank:

```python
import vertexai

client = vertexai.Client(
  project="PROJECT_ID",
  location="LOCATION"
)

memory_bank = client.agent_engines.create(
 config={"context_spec": {"memory_bank_config": memory_bank_config}}
)

# Optionally, print out the resource name. You will need the 
# resource name if you want to interact with your Memory Bank instance later on.
print(memory_bank.api_resource.name)

memory_bank_id = agent_engine.api_resource.name.split("/")[-1] 
```

#### 2. Manage access permissions

The default service agent for Agent Runtime already has all required permissions.

A custom service account needs specific permissions to retrieve and generate memories:

* `aiplatform.memories.generate`: Allows the agent to extract and save new insights.
* `aiplatform.memories.retrieve`: Allows the agent to search and read existing memories.

For more information, see [Set up the identity and permissions for your agent](https://docs.cloud.google.com/gemini-enterprise-agent-platform/build/runtime/setup#identity-and-permissions).

#### 3. Configure the rules for your Memory Bank

You can customize exactly how your Memory Bank extracts, manages, and retains information by passing a configuration object. Note that these settings are optional.

```python
memory_bank_config = {
  "generation_config": {
    "model": "projects/{PROJECT}/locations/{LOCATION}/publishers/google/models/gemini-2.5-flash"
  },
  "similarity_search_config": {
    "embedding_model": "projects/{PROJECT}/locations/{LOCATION}/publishers/google/models/text-embedding-005"
  },
  "ttl_config": {
    "memory_revision_default_ttl": f"{365 * 24 * 60 * 60}s"
  },
  "customization_configs": [
    {
      "memory_topics": [
        {"managed_memory_topic": "USER_PERSONAL_INFO"},
        {"managed_memory_topic": "USER_PREFERENCES"},
        {"managed_memory_topic": "KEY_CONVERSATION_DETAILS"},
        {"managed_memory_topic": "EXPLICIT_INSTRUCTIONS"}
      ],
      "consolidation_config": {
        "revisions_per_candidate_count": 1
      },
      "generate_memories_examples": [],
      "enable_third_person_memories": False
    }
  ],
  "disable_memory_revisions": False
}
```

To tailor the Memory Bank to your specific application requirements, you can adjust several key configuration blocks:

**Customization configuration**

```json
 "customization_configs": [
    {
      "memory_topics": [
        {"managed_memory_topic": "USER_PERSONAL_INFO"},
        {"managed_memory_topic": "USER_PREFERENCES"},
        {"managed_memory_topic": "KEY_CONVERSATION_DETAILS"},
        {"managed_memory_topic": "EXPLICIT_INSTRUCTIONS"}
      ],
      "consolidation_config": {
        "revisions_per_candidate_count": 1
      },
      "generate_memories_examples": [],
      "enable_third_person_memories": False
    }
  ],
```

Configures how memories are extracted from source data and consolidated with existing memories.

* **Configuring memory topics:** Define the type of information that Memory Bank should consider meaningful to persist. Only information that fits one of these memory topics will be persisted by Memory Bank. You can use custom topics or predefined topics such as User information (`USER_PERSONAL_INFO`), User preferences (`USER_PREFERENCES`), Key conversation events and task outcomes (`KEY_CONVERSATION_DETAILS`), and Explicit remember / forget instructions (`EXPLICIT_INSTRUCTIONS`).
* **Providing few-shot examples:** Demonstrate expected behavior for memory extraction to Memory Bank. For example, you can provide a sample input conversation and the memories that are expected to be extracted from that conversation. We recommend always using few-shots with custom topics so that Memory Bank can learn the intended behavior. Few-shots are optional when using managed topics since Memory Bank defines examples for each topic.
* **Configuring the memory perspective:** Configure whether memories should be generated in the first person (default) or third person.
* **Configuring consolidation:** Configure how many memory revisions Memory Bank considers when consolidating each memory candidate. Memory Bank evaluates whether to `ADD` new memories, `UPDATE` existing memories with additional context, or `DELETE` obsolete memories. By default, Memory Bank only compares new information to the most recent snapshot of a candidate memory (a _"memory revision"_). To increase the depth of this analysis, configure the `revisions_per_candidate_count` parameter.

For more information, see [Natural language memory customization configuration](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank/setup#customization-config).

**Similarity search configuration**

```json
"similarity_search_config": {
      "embedding_model": "projects/{PROJECT}/locations/{LOCATION}/publishers/google/models/text-embedding-005"
  },
```

Specifies which embedding model Memory Bank uses for similarity search. Similarity search is used for identifying which memories should be candidates for consolidation and for similarity search-based memory retrieval. 

For more information, see [Similarity search configuration](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank/setup#similarity-search-config).

**Generation configuration**

```json
"consolidation_config": {
  "revisions_per_candidate_count": 1
},
```

Controls which LLM is used for generating memories, including extracting memories and consolidating new memories with existing memories. 

For more information, see [Generation configuration](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank/setup#generation-config).

**TTL configuration**

```json
"ttl_config": {
    "memory_revision_default_ttl": f"{365 * 24 * 60 * 60}s"
},
```

Controls how Memory Bank should dynamically set memories' expiration time. After their expiration time elapses, memories won't be available for retrieval and will be deleted. If the configuration is not provided, expiration time won't be dynamically set for created or updated memories, so memories won't expire unless their expiration time is manually set.

For more information, see [Time to live (TTL) configuration](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank/setup#ttl-config).

#### Summary

Setting up Memory Bank on Gemini platform requires creating the instance, configuring access permissions, and defining operational rules. You can tailor the system to your application by adjusting generation models, similarity search embeddings, and TTL configurations. Finally, customizing memory topics and consolidation settings ensures your agent only extracts and retains highly relevant information over time.

### Define memory generation

Memory generation autonomously transforms raw conversational data into structured, meaningful insights. Think of this process as an LLM-driven ETL (Extract, Transform, Load) pipeline designed specifically to extract and condense memories.

Unlike traditional databases or Retrieval-Augmented Generation (RAG) engines that require developers to manually program database operations, a memory manager uses a Large Language Model (LLM) to intelligently decide when to add, update, or merge memories. This automation abstracts away the complexity of managing database contents, chaining together LLM calls, and deploying background services for data processing.

#### Analyze the architectural flow of memory generation

To understand how memory generation processes your data, review the structural flow of the pipeline below. The diagram below illustrates a high-level algorithm of memory generation, which extracts memories from new data sources and consolidates them with existing memories. While the specific algorithms vary by platform (e.g., Memory Bank on Gemini platform, Mem0, Zep), the high-level process of memory generation generally follows four stages: 

![4=stage memory generation pipeline](images/architectural_flow_of_mem_gen.jpg)

1. **Ingestion** The process begins when the client provides a source of raw data, typically a conversation history, to the memory manager.
2. **Extraction and filtering** The memory manager uses an LLM to extract meaningful content from the source data. The key is that this LLM doesn't extract everything; it only captures information that fits a predefined topic definition. If the ingested data contains no information that matches these topics, no memory is created.
3. **Consolidation** This sophisticated stage performs conflict resolution and deduplication, using an LLM to "self-edit" new info against existing memories. The manager maintains coherence by deciding to merge new insights into existing memories, delete invalidated records, or create entries for novel topics.
4. **Storage** Finally, the new or updated memory is persisted to a durable storage layer (such as a vector database or knowledge graph) so it can be retrieved in future interactions.

#### Trigger Memory Generation

A managed memory manager, like Memory Bank on Gemini platform, fully automates this pipeline. It provides a single, coherent system for turning conversational noise into structured knowledge, allowing you to focus on agent logic rather than building and maintaining the underlying data infrastructure yourself.

For example, triggering memory generation with Memory Bank only requires a simple API call:

```python
from google.cloud import vertexai 
client = vertexai.Client(project=..., location=...) 
client.agent_engines.memories.generate( 
  name="projects/.../locations/...reasoningEngines/...", 
  scope={"user_id": "123"}, 
  direct_contents_source={ 
    "events": [...] 
  }, 
  config={ 

    # Run memory generation in the background. 
    "wait_for_completion": False 
  } 
)
```

Although memory managers automate extraction and consolidation, the agent must decide when to attempt generation. This is a critical architectural choice that balances data freshness against computational cost and latency. The agent's logic typically manages this decision using several triggering strategies.

Memory generation can be initiated based on various events:

* **Session Completion:** triggered generation at the end of a multi-turn session.
* **Turn cadence:** running the process after a specific number of turns.
* **Real-time:** generating memories after every single turn.
* **Explicit command:** activating the process upon a direct user command.

The choice of trigger involves a direct tradeoff between cost and fidelity. Frequent generation ensures that memories are highly detailed and fresh. However, this incurs the highest LLM and database costs, and it can introduce latency. Infrequent generation is far more cost-effective but risks creating lower-fidelity memories. The LLM must summarize a much larger block of conversation at once. Ensure that the memory manager does not process the same events multiple times to avoid unnecessary costs.

#### Implement memory as a tool

A more sophisticated approach is to let the agent decide when to create a memory. In this pattern, memory generation is exposed as a tool. The tool definition must define what types of information are considered meaningful. The agent analyzes the conversation and autonomously decides to call this tool when it identifies meaningful information. This shifts the responsibility for identifying meaningful information to the agent.

For example, you can package your memory generation code into a Tool. You send the session to Memory Bank, which extracts and consolidates memories from the conversation history:

```python
from google.adk.agents import LlmAgent 

from google.adk.memory import VertexAiMemoryBankService 

from google.adk.runners import Runner 

from google.adk.tools import ToolContext 

def generate_memories(tool_context: ToolContext): 

 """Triggers memory generation to remember the session.""" 

 # Option 1: Extract memories from the complete conversation history using the  # ADK memory service. 
 tool_context._invocation_context.memory_service.add_session_to_memory(  session) 

 # Option 2: Extract memories from the last conversation turn. 
 client.agent_engines.memories.generate( 
 name="projects/.../locations/...reasoningEngines/...",  
 direct_contents_source={ 
 "events": [ 
 {"content": tool_context._invocation_context.user_content}  ] 
 }, 
 scope={ 
 "user_id": tool_context._invocation_context.user_id, 
 "app_name": tool_context._invocation_context.app_name 
 }, 

 # Generate memories in the background 
 config={"wait_for_completion": False} 
 ) 
 return {"status": "success"} 
agent = LlmAgent( 
 ..., 
 tools=[generate

 """Triggers memory generation to remember information. 
 Args: 
 query: Meaningful information that should be persisted about the user.  """ 
 client.agent_engines.memories.generate( 
 name="projects/.../locations/...reasoningEngines/...", 

 # The meaningful information is already extracted from the conversation, so we  # just want to consolidate it with existing memories for the same user.   

direct_memories_source={ 

 "direct_memories": [{"fact": query}] 
 }, 
 scope={ 
 "user_id": tool_context._invocation_context.user_id, 
 "app_name": tool_context._invocation_context.app_name 
 }, 
 config={"wait_for_completion": False} 
 ) 
 return {"status": "success"} 
agent = LlmAgent( 
 ..., 
 tools=[extract_memories] 
)
```

In this example, the agent is responsible for extracting memories, not Memory Bank.

#### Manage memories with ADK memory service and Memory Bank

[`VertexAiMemoryBankService`](https://github.com/google/adk-python/blob/main/src/google/adk/memory/vertex_ai_memory_bank_service.py) is an ADK wrapper around Memory Bank that is defined by ADK's [`BaseMemoryService`](https://github.com/google/adk-python/blob/main/src/google/adk/memory/base_memory_service.py). You can define callbacks and tools that interact with the memory service to read and write memories. The `VertexAiMemoryBankService` interface includes:

* `memory_service.add_session_to_memory`

Triggers a [`GenerateMemories`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank/generate-memories) request to Memory Bank using all of the events in the provided `adk.Session` as the source content. You can orchestrate calls to this method using `callback_context.add_session_to_memory` in your callbacks.

```python
from google.adk.agents.callback_context import CallbackContext

async def add_session_to_memory_callback(callback_context: CallbackContext):
    await callback_context.add_session_to_memory()
    return None
```

* `memory_service.search_memory`

Triggers a [`RetrieveMemories`](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank/fetch-memories#scope-based) request to Memory Bank to fetch relevant memories for the current `user_id` and `app_name`. You can orchestrate calls to this method using built-in memory tools (`LoadMemoryTool` or `PreloadMemoryTool`) or a custom tool that invokes `tool_context.search_memory`.

#### Compare background and blocking operations

Memory generation is an expensive operation that requires LLM calls and database writes. For agents in production, you should almost always handle memory generation asynchronously as a background process.

You trigger generation by providing a conversation history to the `GenerateMemories` or `IngestEvents` methods. You can trigger memory generation using one of the following methods:

* **`GenerateMemories`**

    Ingests data and triggers memory generation immediately. Use this method to generate memories at a specific point in time, such as at the end of a session.

    This example configures a `MERGE` strategy and triggers a generate event immediately:

    ```python
    import datetime

    client.agent_engines.memories.generate(
        ...,
        config={
            "metadata": {
                "my_string_key": {"string_value": "my_string_value"},
                "my_double_key": {"double_value": 123.456},
                "my_boolean_key": {"bool_value": True},
                "my_timestamp_key": {
                    "timestamp_value": datetime.datetime(
                        2027, 1, 1, 12, 30, 00, tzinfo=datetime.timezone.utc
                    )
                }
            },
            "metadata_merge_strategy": "MERGE"
        },
    )
    ```

* **`IngestEvents`**

    Streams data continuously and processes it when triggering criteria are met. Use this method for continuous event streams to automatically handle buffering.

    This example uses a custom stream and triggers generation when 10 unique events accumulate:

    ```python
    client.agent_engines.memories.ingest_events(
        name=agent_engine.api_resource.name,
        stream_id="my-custom-stream",
        direct_contents_source={
            "events": [
                {
                    "content": {
                        "role": "user",
                        "parts": [{"text": "My favorite color is blue."}]
                    },
                    "event_id": "event-1" # Optional, used for deduplication.
                }
            ]
        },
        generation_trigger_config={
            "generation_rule": {
                "event_count": 10
            }
        },
        scope={"user_id": "123"}
    )
    ```

If no trigger conditions are met, all pending events in a stream automatically flush 24 hours after the first event is ingested. This ensures that the Memory Bank processes all sessions, including abandoned ones.

The `generation_trigger_config` determines when the collected events are flushed and processed. You can use the following trigger conditions:

* **Event count (`event_count`):** Generation triggers once the number of unique events accumulated reaches the limit.
* **Inactive time (`idle_duration`):** Generation triggers when the stream has not received new events after a specified duration in seconds (must be a multiple of 60).
* **Fixed interval (`fixed_interval`):** Generation executes on a fixed rhythm, polling for delta events after a specified duration in seconds (must be a multiple of 60).
* **Force flush (`force_flush`):** Flushes all pending events immediately.PI uses the event_id to deduplicate data automatically. By providing a unique ID, only new events are added to the buffer.

#### Summary

Structuring an autonomous memory system requires a clear understanding of the data pipeline that translates raw interactions into persistent knowledge. Rather than manually scripting database operations, you rely on an LLM-driven architecture to ingest data, filter inputs against predefined topics, and intelligently decide whether to merge, update, or delete existing records. Ultimately, utilizing background asynchronous execution ensures this curation loop runs seamlessly without impacting user experience, keeping your agent’s knowledge base coherent and ready for the next interaction. 

### Define memory consolidation

Memory consolidation is the critical process that curates an agent's knowledge base. It transforms isolated facts into a unified understanding. This LLM-driven curation prevents the memory store from becoming a chaotic database.

#### Address challenges with consolidation

Without consolidation, an agent's memory would become a noisy, contradictory, and unreliable log of every piece of information ever captured. Consolidation addresses four fundamental problems inherent in conversational data:

1. **Information Duplication:** Users often express the same fact in multiple ways across different conversations. `"I need a flight to NYC"` vs `"I am planning a trip to New York"` - same extraction creates redundant memories. 
2. **Conflicting Information:** A user's state changes over time. Without consolidation, the agent's memory retains contradictory facts.
3. **Information Evolution:** A simple fact can become more nuanced over time. An initial memory about marketing interest can evolve into leading a specific Q4 project.
4. **Memory Relevance Decay:** Not all memories remain useful forever. Agents must proactively prune old, stale, or low confidence memories. You can instruct an LLM to defer to newer information or use automatic deletion via a time-to-live (TTL) configuration.

#### Examine the consolidation workflow

The consolidation process is an LLM-driven workflow. It compares newly extracted insights against the user's existing memories.

**Perform retrieval and candidate selection**

First, the system retrieves existing memories that are similar to the new insights. These existing memories become candidates for consolidation. If new information contradicts an existing memory, the system might delete it. If new information augments a memory, the system updates it.

**Execute LLM-driven analysis**

Next, the LLM analyzes both the existing memories and the new information together. Its core task is to identify which specific database operations to perform. You determine how the LLM merges metadata by configuring the `metadata_merge_strategy`:

* `MERGE` **(Default)**: Combines new and existing metadata. If a key already exists, the new value overwrites the old one.
* `OVERWRITE`: Replaces the metadata of updated memories entirely.
* `REQUIRE_EXACT_MATCH`: Restricts consolidation exclusively to memories that share identical metadata. Non-matching memories are ineligible for updates.

Here is an example where you configure a MERGE strategy using the Python client:

```python
import datetime
client.agent_engines.memories.generate(
    ...,
    config={
        "metadata": {
            "my_string_key": {"string_value": "my_string_value"},
            "my_double_key": {"double_value": 123.456},
            "my_boolean_key": {"bool_value": True},
            "my_timestamp_key": {
                "timestamp_value": datetime.datetime(
                    2027, 1, 1, 12, 30, 00, tzinfo=datetime.timezone.utc
                )
            }
        },
        "metadata_merge_strategy": "MERGE"
    },
)
```

**Execute transaction**

Finally, the memory manager translates the LLM's decision into a transaction that updates the memory store.

By default, memory generation extracts data for all configured memory topics. For a specific GenerateMemories request, you can restrict extraction to a subset of topics. To configure allowed topics, use the allowed_topics field.

```python
client.agent_engines.memories.generate(
    ...,
    config={
        "allowed_topics": [
            {"managed_memory_topic": "USER_PERSONAL_INFO"},
            {"custom_memory_topic_label": "business_feedback"}
        ]
    },
)
```

#### Summary

Memory consolidation turns isolated conversational facts into a unified knowledge base by actively resolving duplicates, conflicts, and data decay. By tracking memory provenance alongside these updates, you ensure your agent always relies on trustworthy, well-curated information during inference.

### Define memory provenance

> [!Note]
> **Provenance** means where something comes from and the full record of who owned, made, or moved it over time.

The classic axiom _"garbage in, garbage out"_ is highly critical for LLMs. The outcome is often _"confident garbage out"_. For an agent to make reliable decisions, it must critically evaluate the quality of its memories. This trustworthiness comes directly from a memory's provenance—a detailed record of its origin and history.

Memory consolidation merges information from multiple sources into a single, evolving memory. This process creates a strict need to track lineage. As shown in the below diagram, a single memory can blend multiple sources, and one source can populate multiple memories:

![Diagram illustrating memory provenance, showing how multiple requests map to memory revisions and demonstrate the lineage of consolidated memories.](images/memory-provenance.png)

To assess trustworthiness, the agent tracks key details like origin (source type) and age (freshness). These details dictate the source's weight during consolidation. They also dictate how much the agent relies on that memory during inference.

Source type is a primary factor in determining trust. Data sources fall into three main categories:

1. **Bootstrapped data:** information pre-loaded from internal systems, like CRM data. This high-trust data addresses the cold-start problem. It initializes momories for users that agent has never interacted with.
2. **User input:** information provided directly or indirectly by the user. Explicit data, like a form, is high-trust. Implicit data extracted from a conversation is generally less trustworthy.
3. **Tool output:** Data returned from an external tool call. Generating memories from tool outputs is generally discouraged. These memories tend to be brittle and stale. This source type is better suited to short-term caching.

In Memory Bank every memory resource has one or more associated child memory revision resources:

**Memory resources**

`Memory` resources always reflect the current, consolidated state of the information. A single memory can reflect derived data from multiple requests and data sources.

```python
Memory(
    create_time=datetime.datetime(...),
    fact='This is my current memory content after consolidation',
    name='projects/.../locations/.../reasoningEngines/../memories/...',
    scope={
      'my_scope_key': 'my_scope_value'
    },
    topics=[
      MemoryTopicId(
        managed_memory_topic=<ManagedTopicEnum.USER_PERSONAL_INFO: 'USER_PERSONAL_INFO'>
      ),
    ],
    update_time=datetime.datetime(...)
)
```

**MemoryRevisions resources**

`MemoryRevisions` resources represent the historical states of the parent memory. Each revision is a snapshot of the memory at a mutation event. If a memory was mutated using `GenerateMemories`, the revision also includes the information that was extracted from the data source (`extracted_memories`) before it was consolidated with the memory's existing content.

```python
MemoryRevision(
    create_time=datetime.datetime(...),
    expire_time=datetime.datetime(...),
    extracted_memories=[
      IntermediateExtractedMemory(
        fact='This information was extracted from my data source'
      ),
    ],
    fact='This is my current memory content after consolidation',
    name='projects/.../locations/.../reasoningEngines/.../memories/.../revisions/...'
)
```

---

#### Provide source data

There are multiple ways to provide source data for memory generation in the ADK:

**Provide events directly in the payload**

Use this to generate memories from raw events. The system extracts meaningful information and consolidates it. This is ideal if you use a custom session storage solution instead of Sessions on Gemini platform. The `SCOPE` dictionary defines the memory boundary (e.g., `{"session_id": "MY_SESSION"}`). The system only consolidates memories that share the exact same scope.

```python
events =  [
  {
    "content": {
      "role": "user",
      "parts": [
        {"text": "I work with LLM agents!"}
      ]
    }
  }
]

client.agent_engines.memories.generate(
    name=agent_engine.api_resource.name,
    direct_contents_source={
      "events": EVENTS
    },
    # For example, `scope={"user_id": "123"}`.
    scope=SCOPE,
    config={
        "wait_for_completion": True
    }
)
```

**Provide events using Sessions on Gemini platform**

Memory Bank extracts and uses the session's user ID for scoping by default. For example, if the session's user ID is `"123"`, the scope becomes `{"user_id": "123"}`. You can also provide a scope directly, which overrides using the session's user_id as the scope.

```python
client.agent_engines.memories.generate(
  name=agent_engine.api_resource.name,
  vertex_session_source={

# For example, projects/.../locations/.../reasoningEngines/.../sessions/...
      "session": "SESSION_NAME"
  },

  # Optional when using Sessions. Defaults to {"user_id": session.user_id}.
  scope=SCOPE,
  config={
      "wait_for_completion": True
  }
)
```

**Provide pre-extracted facts**

You can supply direct source memories to consolidate them with existing memories within the same scope. This is useful when a custom agent or human-in-the-loop handles extraction. You still leverage Memory Bank's consolidation to prevent duplicate or contradictory memories. 

```python
client.agent_engines.memories.generate(
    name=agent_engine.api_resource.name,
    direct_memories_source={"direct_memories": [{"fact": "FACT"}]},
    scope=SCOPE
)
```

---

#### Manage memory lineage during consolidation

Managing multi-source memory introduces key operational challenges. It requires active knowledge curation.

<div class="md-tabs">
  <input type="radio" name="multi-source-memory" id="tab-multi-source-memory-1" checked>
  <label for="tab-multi-source-memory-1">Primary Operational Challenge</label>
  <input type="radio" name="multi-source-memory" id="tab-multi-source-memory-2">
  <label for="tab-multi-source-memory-2">Evolving confidence and memory pruning</label>
  <div class="tab-panel">
    <p>
    <ul>
    <li><b>Conflict resolution:</b> The system resolves contradictory data sources using a hierarchy of trust based on memory provenance. Common strategies include prioritizing trusted sources, favoring recent data, or seeking multi-source corroboration.</li>
    <li><b>Deleting derived data:</b> When a data source is revoked, removing all touched memories can be overly aggressive. A more precise method is to regenerate affected memories using only the remaining valid sources.</li>
    </ul>
    </p>
  </div>
  <div class="tab-panel">
    <p>
    Confidence in a memory increases with corroboration. However, efficiency requires active pruning based on three factors:
    <ul>
    <li><b>Time-based decay:</b> Older memories lose relevance compared to recent ones.</li>
    <li><b>Low confidence:</b> The system removes uncorroborated memories built on weak inferences.</li>
    <li><b>Irrelevance:</b> The system discards trivial memories that no longer align with the user's current goals.</li>
    </ul>
    </p>
  </div>
</div>

---

#### Customize consolidation

During [consolidation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank/generate-memories), Memory Bank determines how to integrate newly acquired information into your existing memory set. Memory Bank evaluates whether to `ADD` new memories, `UPDATE` existing memories with additional context, or `DELETE` obsolete memories.

To ensure high-quality, corroborated memories, Memory Bank can optionally analyze a memory's history to distinguish long-term trends from one-time outliers.

By default, Memory Bank only compares new information to the most recent snapshot of a candidate memory (a ["memory revision"](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank/revisions)). To increase the depth of this analysis, configure the revisions_per_candidate_count parameter. This parameter defines how many previous revisions of each "candidate memory" (the specific record being evaluated for an update) Memory Bank considers during consolidation.

```python
customization_config = {
  "consolidation_customization": {
    "revisions_per_candidate_count": 10
  }
}
```

Increasing revisions_per_candidate_count results in more consistent and corroborated memories by accounting for the repetition of ingested information. However, a higher count increases token consumption during the consolidation process.

---

#### Evaluate memory lineage during inference

In addition to curating the corpus, you must consider a memory's trustworthiness at inference time. An agent's confidence in a memory should not be static. It must evolve based on new information and the passage of time. Confidence increases through corroboration, such as when multiple trusted sources provide consistent information.

Conversely, confidence decays over time as older memories become stale. It also drops when contradictory information is introduced. Eventually, the system can forget by archiving or deleting low-confidence memories.

This dynamic confidence score is critical during inference. Memories and their confidence scores are rarely shown directly to the user. Instead, you inject them into the system prompt. This enables the LLM to assess information reliability and make more nuanced decisions.

---

#### Summary

To ensure reliable agent performance, you must manage memory provenance, which provides a detailed record of a memory's origin and lineage. By evaluating source trustworthiness, such as high-trust bootstrapped data or less reliable tool output, and applying proactive pruning based on decay or low confidence, you transform your memory store into a curated understanding of the user. You can further optimize this process by configuring consolidation parameters to balance the need for consistent, corroborated information against token consumption, ensuring the agent makes decisions based on highly relevant and trustworthy facts.

### Define memory retrieval

With a mechanism for memory generation in place, shift your focus to retrieval. An intelligent retrieval strategy is essential for an agent's performance. It encompasses decisions about what to retrieve and when to retrieve it.

You can view, search, and manage saved memories directly in the Gemini platform UI:

![Screenshot of the Agent Platform Memories dashboard, displaying memory performance metrics and a list of stored memory entries for the agent](images/memory-on-gemini-platform.png)


#### Fetch generated memories

<div class="md-tabs">
  <input type="radio" name="fetch-generated-memory" id="tab-fetch-generated-memory-1" checked>
  <label for="tab-fetch-generated-memory-1">Get Memory</label>
  <input type="radio" name="fetch-generated-memory" id="tab-fetch-generated-memory-2">
  <label for="tab-fetch-generated-memory-2">List Memories</label>
  <input type="radio" name="fetch-generated-memory" id="tab-fetch-generated-memory-3">
  <label for="tab-fetch-generated-memory-3">Retrieve Memories</label>
  <input type="radio" name="fetch-generated-memory" id="tab-fetch-generated-memory-4">
  <label for="tab-fetch-generated-memory-4">Profile Retrieval</label>
  <div class="tab-panel">

Get the full content of a single memory using the Agent Platform SDK. For example:

```python
memory = client.agent_engines.memories.get(name="MEMORY_NAME")
```

For more information, see [Get Memory](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank/fetch-memories#get-memory).

  </div>
  <div class="tab-panel">

List all memories using the Agent Platform SDK or Google Cloud console. For example:

```python
pager = client.agent_engines.memories.list(
    name=agent_engine.api_resource.name
)
for page in pager:
    print(page)
```

For more information, see [List memories](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank/fetch-memories#list-memories).

  </div>
  <div class="tab-panel">

Retrieve memories using scope-based memory retrieval. This is the preferred method. You can use similarity search or fetch all memories within the scope. For example, you can specify a scope of `{“user_id”: “123”}` to isolate that user’s memories. You retrieve memories with the same scope together; note that only memories with the same scope are consolidated together. 

Here's an example:

```python
results = client.agent_engines.memories.retrieve(
  ...,
  config={
    # Each element of `filter_groups` is combined using OR logic.
    "filter_groups": [
      {
        # Each element of `filters` is combined using AND logic.
        "filters": [
          {
            "key": "my_string_key",
            "value": {"string_value": "my_value"}
          },
          {
            "key": "my_double_key",
            "value": {"double_value": 1.23}
          }
        ]
      }
    ]
  }
)
```

For more information, see [Retrieve memories](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank/fetch-memories#scope-based).

  </div>
  <div class="tab-panel">

Retrieve the consolidated profile for a specific scope using the RetrieveProfiles method. This returns the most up-to-date data mapped to your schema.

```python
result = client.agent_engines.memories.retrieve_profiles(
  name=agent_engine.api_resource.name,
  scope={"user_id": "123"},
)

# Accessing the data
for profile in result.profiles.values():
  print(profile)
  # Output: {'technical_stack': 'ADK, Python', 'job_status': 'student', ...}
```

  </div>
</div>

---

#### Evaluate memory retrieval strategies

The retrieval strategy depends heavily on how you organize memories. For a structured user profile, retrieval is a straightforward lookup. For a collection of memories, retrieval is a complex search problem.

The goal is to discover the most pertinent information from unstructured or semi-structured data. Providing irrelevant memories confuses the model and degrades its response. The core challenge is balancing memory usefulness with a strict latency budget .

Advanced memory systems score potential memories across three dimensions:

* **Relevance (Semantic similarity):** How conceptually related is this memory to the current conversation?
* **Recency (Time-based):** How recently was this memory created?
* **Importance (Significance):** How critical is this memory overall? You can define importance during generation.

Relying solely on vector-based relevance is a common pitfall. The most effective strategy combines scores from all three dimensions. 

Here is an example of retrieving memories based on semantic similarity:

```python
results = client.agent_engines.memories.retrieve(
    name=agent_engine.api_resource.name,
    scope=SCOPE,
    similarity_search_params={
        "search_query": "QUERY",
        # Optional. Defaults to 3.
        "top_k": 3
    }
)

# RetrieveMemories returns a pager. You can use `list` to retrieve all memories.
list(results)
```

This returns the following output:

```python
[
    RetrieveMemoriesResponseRetrievedMemory(
      memory=Memory(
        name="projects/.../locations/.../reasoningEngines/.../memories/...",
        ...
        fact="This is a fact."
      },
      distance=0.5
    ),
    RetrieveMemoriesResponseRetrievedMemory(
      memory=Memory(
        name="projects/.../locations/.../reasoningEngines/.../memories/...",
        ...
        fact="This is another fact."
      },
      distance=0.7
    ),
]
```

#### Implement advanced retrieval techniques

When accuracy is critical, you can refine retrieval using query rewriting, reranking, or specialized retrievers. However, these techniques add computational costs and significant latency.

* **Query rewriting:** an LLM rewrites ambiguous input into a precise query or expands it to capture multiple facets. This improves search results but adds an extra LLM call.
* **Reranking:** an initial similarity search fetches a broad set of candidate memories. An LLM them re-evaluates and re-ranks this set to produce the final list.
* **Specialized retrievers:** You can train a specialized retriever using fine-tuning. This requires labeling data and significantly increases costs.

If you use these complex algorithms, a caching layer is an effective mitigation. Caching temporarily stores expensive retrieval results. This bypasses high latency costs for subsequent identical requests. Ultimately, the best retrieval starts with a high-quality, curated memory corpus.

---

#### Determine retrieval timing

The final architectural decision is when to retrieve memories. You can choose between two primary retrieval approaches.

**Proactive retrieval**

Memories automatically load at the start of every turn. This ensures context is always available but introduces unnecessary latency for turns that do not require memory access. You can cache these static memories to mitigate the performance cost.

Here is an example of proactive retrieval using the built-in PreloadMemoryTool or a custom callback:

```python
# Option 1: Use the built-in PreloadMemoryTool which retrieves memories with  similarity search every turn. 
agent = LlmAgent( 
  ..., 
  tools=[adk.tools.preload_memory_tool.PreloadMemoryTool()] 
)  

# Option 2: Use a custom callback to have more control over how memories  are retrieved. 
def retrieve_memories_callback(callback_context, llm_request): 
  user_id = callback_context._invocation_context.user_id 
  app_name = callback_context._invocation_context.app_name 
  response = client.agent_engines.memories.retrieve( 
    name="projects/.../locations/...reasoningEngines/...",  
    scope={ 
      "user_id": user_id, 
      "app_name": app_name 
    } 
  ) 
  memories = [f"* {memory.memory.fact}" for memory in list(response)]     
  if not memories: 

    # No memories to add to System Instructions. 
    return 

  # Append formatted memories to the System Instructions 
  llm_request.config.system_instruction += "\nHere is information that  
you have  about the user:\n" 
  llm_request.config.system_instruction += "\n".join(memories) 
  agent = LlmAgent( 
    ..., 
    before_model_callback=retrieve_memories_callback, 
  )
```

**Reactive retrieval (Memory as a tool)**

The agent receives a tool to query its memory. It decides for itself when to retrieve context. This is more efficient but requires an additional LLM call, which increases latency and cost .

The agent may not know if relevant information exists. However, you can mitigate this by describing the available memory types in the custom tool's description (if you’re using a custom tool). This allows the agent to make an informed decision on when to query.

Here is an example of reactive retrieval using a built-in or custom tool:

```python
# Option 1: Use the built-in LoadMemory. 
agent = LlmAgent( 
  ..., 
  tools=[adk.tools.load_memory_tool.LoadMemoryTool()], 
) 

# Option 2: Use a Custom tool where you can describe what type of information  # might be available. 
def load_memory(query: str, tool_context: ToolContext): 
  """Retrieves memories for the user. 
  The following types of information may be stored for the user:  *  
  User preferences, like the user's favorite foods. 
  ...  
  """ 

  # Retrieve memories using similarity search. 
  response = tool_context.search_memory(query) 
  return response.memories 
 
agent = LlmAgent( 
  ..., 
  tools=[load_memory], 
)
```

---

#### Summary

Memory retrieval is critical to an agent's overall performance. An effective strategy balances memory usefulness against a strict latency budget. Advanced systems score memories across relevance, recency, and importance to find the best fit. You must also choose your retrieval timing carefully. Proactive retrieval guarantees context availability, while reactive retrieval empowers the agent to query memory autonomously. Ultimately, starting with a high-quality memory corpus ensures that retrieved context is always helpful. 

### Perform inference with memories 

Once relevant memories have been retrieved, the final step is placing them into the model's context window. This critical process influences the LLM's reasoning, affects operational costs, and determines answer quality.

You primarily present memories by appending them to system instructions or injecting them into conversation history. In practice, a hybrid strategy is often the most effective approach:

* Use the system prompt for stable, global memories that should always be present, like a user profile. 
* Use dialogue injection or memory-as-a-tool for transient, episodic memories relevant only to the immediate context. 

This balances persistent context with flexible, in-the-moment information retrieval.

#### Append memories to system instructions

A simple option is to append memories to the system instructions. This keeps the conversation history clean. It frames memories as foundational context for the entire interaction.

Here is an example using Jinja to dynamically add memories to your system instructions:

```python
from jinja2 import Template 
template = Template(""" 
{{ system_instructions }}} 
<MEMORIES> 
Here is some information about the user: 
{% for retrieved_memory in data %}* {{ retrieved_memory.memory.fact }} {% endfor %}</MEMORIES> 
""") 
prompt = template.render( 
 system_instructions=system_instructions, 
 data=retrieved_memories 
)
```

This approach gives memories high authority and cleanly separates context from dialogue. It is ideal for stable, global information. However, there is a risk of over-influence, where the agent might try to inappropriately relate every topic back to its core instructions.

This architectural pattern also introduces several technical constraints:

* **Dynamic Construction:** tha agent framework must support building the system prompt dynamically before each LLM call. This is not always readily supported.
* **Tool incompatibility:** The system prompt must be finalized before the LLM can call a retrieval tool. This makes it incompatible with the memory-as-a-tool pattern.
* **Multimodal limitations:** Most LLMs accept only text for System instructions. This makes it challenging to embed images or audio directly into the prompt.

#### Inject memories into the conversation history

In this approach, you inject retrieved memories directly into the turn-by-turn dialogue. You can place memories before the full conversation history or right before the latest user query. This method can be noisy, increase token costs, and confuse the model with irrelevant memories. 

The primary risk is dialogue injection, where the model mistakenly treats a memory as spoken conversation.

You must carefully manage the perspective of the injected memories. For example, user-level memories should be written in the first-person point of view.

A special case is retrieving memories via tool calls. The tool output includes memories directly in the conversation. Here is an example of retrieving memories as a tool:

```python
def load_memory(query: str, tool_context: ToolContext): 
 """Loads memories into the conversation history...""" 
 response = tool_context.search_memory(query) 
 return response.memories 

agent = LlmAgent( 
 ..., 
 tools=[load_memory], 
)
```

#### Compare procedural memory and fine-tuning

An agent's capacity to self-evolve its logic invites a comparison to fine-tuning methods like reinforcement learning from human feedback (RLHF). While both aim to improve agent behavior, their mechanisms differ fundamentally.

Fine-tuning is a slow, offline training process that alters model weights. In contrast, procedural memory provides fast, online adaptation. It dynamically injects the correct playbook into the prompt. This guides the agent via in-context learning without requiring any fine-tuning.

---

#### Summary

Placing retrieved memories into the model's context window directly influences reasoning and answer quality. A hybrid approach works best for this. You should append stable, global memories to system instructions and inject transient, short-term memories into the conversation history. Ultimately, this procedural memory provides fast, real-time adaptation without the need for slow, offline fine-tuning.

##  Production considerations for sessions and memory

As agents evolve from simple assistants into personalized partners, the memories they store become highly sensitive assets. Securing this information is not just a technical requirement; it is a fundamental pillar of building trust and ensuring the long-term viability of your AI applications. This module explores the essential intersection of memory utility and security, moving beyond basic storage to implement robust, enterprise-grade privacy protections.


In this chapter, you'll learn to bridge the gap between intelligent memory management and rigorous infrastructure security. You'll discover how to enforce strict data isolation through access control lists, implement PII redaction and data sanitization, and utilize granular Identity and Access Management (IAM) controls to ensure that data remains protected, compliant, and accessible only to the appropriate users.

### Consider the production requirements for sessions

When moving an agent to production, its session management must evolve from a simple log into a robust, enterprise-grade service. The key considerations for this transition fall into three critical areas: Security and privacy, data integrity, and performance. A managed store like Sessions on Gemini platform is specifically designed to handle these production-level requirements.

![The three key areas for production agent sessions Security and privacy, Data integrity and lifecycle management, and Performance and scalability](images/three-key-areas-for-production-agent-sessions.png)


<div class="md-tabs">
  <input type="radio" name="three-key-areas-for-prod-agents" id="tab-three-key-areas-for-prod-agents-1" checked>
  <label for="tab-three-key-areas-for-prod-agents-1">Security and Privacy</label>
  <input type="radio" name="three-key-areas-for-prod-agents" id="tab-three-key-areas-for-prod-agents-2">
  <label for="tab-three-key-areas-for-prod-agents-2">Data Integrity and Lifecycle Management</label>
  <input type="radio" name="three-key-areas-for-prod-agents" id="tab-three-key-areas-for-prod-agents-3">
  <label for="tab-three-key-areas-for-prod-agents-3">Performance and Scalability</label>
  <div class="tab-panel">
  <p>
  Protecting the sensitive information contained within a session is a non-negotiable requirement, making strict isolation your most critical security principle. Because a session is owned by a single user, the system must enforce isolation (typically via ACLs) to ensure one user can never access another's data. Every single request to the session store must be authenticated and authorized against that owner.<br/><br/>
  Additionally, a best practice for handling personally identifiable information (PII) is to redact it before the session data is ever written to storage. This fundamental security measure drastically reduces the "blast radius" of a potential data breach. You can use tools like Model Armor to prevent sensitive data persistence to simplify compliance with privacy regulations like GDPR and CCPA. This helps build long-term user trust.
  </p>
  </div>
  <div class="tab-panel">
  <p>
  A production system requires clear rules for how session data is stored and maintained over time. Because sessions shouldn't live forever, you can implement a time-to-live (TTL) policy to automatically delete inactive sessions. This helps manage storage costs while reducing data management overhead. To do this effectively, you need a clear data retention policy defining exactly how long sessions should be kept before archiving or deletion.<br/><br/>
  Furthermore, the system must guarantee that operations are appended to the session history in a deterministic order. Maintaining the correct chronological sequence of events is fundamental to the integrity of the conversation log.
  </p>
  </div>
  <div class="tab-panel">
  <p>
  Because session data sits on the "hot path" of every user interaction, performance naturally becomes a primary concern. Reading and writing the session history must be extremely fast to guarantee a responsive user experience.<br/><br/>
  Because agent runtimes are typically stateless, the system retrieves the entire session history from a central database at the start of every turn. This incurs network transfer latency. To mitigate this latency, you must reduce the size of the transferred data.<br/><br/>
  A key optimization here is filtering or compacting the session history before sending it to the agent. For example, you can remove old, irrelevant function call outputs that are no longer needed for the current state of the conversation.
  </p>
  </div>
</div>

---

#### Summary

To safely manage production sessions, you must isolate user data and redact sensitive PII before storage. You also need time-to-live (TTL) policies to clear inactive sessions and must maintain a strict, chronological log of all events. Finally, to ensure high performance for stateless agents, filter and compact the session history to reduce network latency. 

###   Manage long context conversations

In a simple architecture, a session is an immutable log of the user-agent conversation. However, as the conversation scales, token usage increases. Modern LLMs can handle long contexts, but limitations exist-especially for latency-sensitive applications:

* **Context window limits:** every LLM has a maximum amount of text (context window) it can process at once. If the conversation history exceeds this limit, the API call will fail.
* **API Costs:** most LLM providers charge based on the number of tokens you send and receive. Shorter histories means fewer tokens and lower costs per turn.
* **Latency:** Sending more text to the model takes longer to process, resulting in slower response time for the user. Compaction keeps the agent feeling quick and responsive.
* **Quality:** As the number of tokens increase, the performance can get wors due to additional noise in the context and autoregressive errors.

#### Explore compaction strategies

Compaction strategies shrink long conversation histories, condensing dialogue to fit within the model's context window, reducing API costs and latency. As a conversation gets longer, the history sent to the model with each turn can become too large. Compaction strategies solve this by intelligently trimming the history while trying to preserve the most important context.

So, how is it determined what content to throw out of a session without losing valuable information? 

Strategies range from simple truncation to sophisticated compaction:

<div class="md-tabs">
  <input type="radio" name="compaction-strategies" id="tab-compaction-strategies-1" checked>
  <label for="tab-compaction-strategies-1">Keep the last N turns</label>
  <input type="radio" name="compaction-strategies" id="tab-compaction-strategies-2">
  <label for="tab-compaction-strategies-2">Token Based Truncation</label>
  <input type="radio" name="compaction-strategies" id="tab-compaction-strategies-3">
  <label for="tab-compaction-strategies-3">Recursive Summarization</label>
  <div class="tab-panel">
  <p>
  This is the simplest strategy. The agent only keeps the most recent N turns of the conversation (a "sliding window") and discards everything older.
  </p>
  </div>
  <div class="tab-panel">
  <p>
  Before sending the history to the model, the agent counts the tokens in the messages, starting with the most recent and working backward. It includes as many messages as possible without exceeding a predefined token limit (e.g., 4000 tokens). Everything older is simply cut off.
  </p>
  </div>
  <div class="tab-panel">
  <p>
  Older parts of the conversation are replaced by an AI-generated summary. As the conversation grows, the agent periodically uses another LLM call to summarize the oldest messages. This summary is then used as a condensed form of the history, often prefixed to the more recent, verbatim messages.
  </p>
  </div>
</div>

---

For example, keeping the last N turns with ADK involves using a built-in plug-in for an ADK app to limit the context sent to the model. This does not modify the historical events stored in session storage:

```python
from google.adk.apps import App 
from google.adk.plugins.context_filter_plugin import ContextFilterPlugin 
app = App( 
 name='hello_world_app', 
 root_agent=agent, 
 plugins=[ 

# Keep the last 10 turns and the most recent user query. 
 ContextFilterPlugin(num_invocations_to_keep=10), 
 ], 
)
```

#### Analyze compaction triggers and persistence

Sophisticated compaction strategies aim to reduce cost and latency. Therefore, it is critical to perform expensive operations (like recursive summarization) asynchronously in the background and persist the results."In the background" ensures the client is not kept waiting, and "persistence" ensures that expensive computations are not excessively repeated. Frequently, the agent's memory manager is responsible for both generating and persisting these recursive summaries.

The agent must also keep a record of which events are included in the compacted summary; this prevents the original, more verbose events from being needlessly sent to the LLM. Additionally, the agent must decide when compaction is necessary. The trigger mechanism generally falls into a few distinct categories:

**Count-based triggers**

The conversation is compacted once the conversation exceeds a certain predefined threshold. This approach is often "good enough" for managing context length.

**Time-based triggers**

Compaction is triggered not by the size of the conversation, but by a lack of activity. If a user stops interacting for a set period (e.g., 15 or 30 minutes), the system can run a compaction job in the background.

**Event-based triggers**

The agent decides to trigger compaction when it detects that a specific task, sub-goal, or topic of conversation has concluded.

For example, ADK's `EventsCompactionConfig` can be used to trigger LLM-based summarization after a configured number of turns:

```python
from google.adk.apps import App 
from google.adk.apps.app import EventsCompactionConfig 
app = App( 
 name='hello_world_app', 
 root_agent=agent, 
 events_compaction_config=EventsCompactionConfig( 
 compaction_interval=5, 
 overlap_size=1, 
 ), 
)
```

Memory generation is the broad capability of extracting persistent knowledge from a verbose and noisy data source. In this section, a primary example of extracting information from conversation history was covered: session compaction. Compaction distills the verbatim transcript of an entire conversation, extracting key facts and summaries while discarding conversational filler.

---

#### Summary

To effectively manage long-context conversations, systems must shrink conversation histories to fit within context limits, which reduces API costs and latency. Session compaction achieves this through strategies like keeping the last N turns, token-based truncation, or recursive summarization. Finally, to maintain a quick and responsive agent, memory managers must perform these expensive operations asynchronously, triggering them based on token counts, time elapsed, or specific completed events. 

## Test and evaluate memory-enabled agents

Validating the behavior of a memory-enabled agent requires comprehensive quality and evaluation tests. Evaluating an agent's memory is a multi-layered process. Evaluation requires verifying that the agent remembers the right things (quality), finds those memories when needed (retrieval), and uses those memories to accomplish its goals (task success). While academia focuses on reproducible benchmarks, industry evaluation centers on how memory directly impacts the performance and usability of a production agent.

### Measure generation quality

Memory generation quality metrics evaluate the content of the memories themselves, answering the question: `"Is the agent remembering the right things?"`. This is typically measured by comparing the agent's generated memories against a manually created "golden set" of ideal memories:

* **Precision**: Of all the memories the agent created, what percent are accurate & relevant? High precision guards against a "over-eager" memory system that pollutes that knowledgebase with irrelevant knowledge.
* **Recall:** Of all the relevant facts it should have remembered from the source, what percentage did it capture? High recall ensures that the agent did not miss critical information.
* **F1-Score:** The harmonic mean of precision & recall, providing a single balanced measure of quality.

#### Measure retrieval performance

Memory retrieval performance metrics evaluate the agent's ability to find the right memory at the right time:

* **Recall@K**: When a memory is needed, is the correct one found within the "top K" retrieved results? This is the primary measure of a retrieval system's accuracy.
* **Latency**: Retrieval is on the "hot path" of an agent's response. The entire retrieval process must execute within a strict latency budget (e.g. under 200 ms) to avoid degrading user experience.

#### Evaluate end-to-end task success

End-to-end task success metrics are the ultimate test, answering the question: "Does memory actually help the agent perform its job better?". This is measured by evaluating the agent's performance on downstream tasks using its memory, often with an LLM "judge" comparing the final output to a golden answer. The judge determines if the agent's answer was accurate, effectively measuring how well the memory system contributed to the final outcome.

Evaluation serves as both a tool for benchmarking current capabilities and a roadmap for iterative refinement. This dual approach is broken down into the following areas:

Continuous improvement

Diagram illustrating the agent building journey as a continuous cycle of four stages: Build, Evaluate, Deploy, and Monitor, with a feedback loop connecting monitoring back to building and evaluation.

![Agent Building Journey](images/agent-building-journey.png)

Evaluation is not a one-time event; it is an engine for continuous improvement. The memory generation quality and memory retrieval performance metrics, provide the data needed to identify weaknesses and systematically enhance the memory system over time. This iterative process involves establishing a baseline, analyzing failures, tuning the system (e.g., refining prompts, adjusting retrieval algorithms), and reevaluating to measure the impact of changes.

#### Production-readiness and performance

While these quality and retrieval metrics focus on quality, production-readiness also depends on performance. For each evaluation area, it is critical to measure the latency of underlying algorithms and their ability to scale under load. Retrieving memories "on the hot-path" may have a strict, sub-second latency budget. Generation and consolidation, while often asynchronous, must have enough throughput to keep up with user demand. Ultimately, a successful memory system must be intelligent, efficient, and robust for real-world use.

#### Summary

To effectively validate a memory-enabled agent, evaluation must measure generation quality, retrieval performance, and end-to-end task success. Quality metrics like precision and recall ensure the system captures relevant facts accurately. Retrieval performance uses metrics like Recall@K and strict latency budgets to guarantee timely access to memories. Finally, task success metrics determine if the retrieved memories improve the agent's final output, driving continuous, iterative improvement.

### Consider the architectural pillars of memory

Transitioning a memory-enabled agent from prototype to production demands a focus on enterprise-grade architectural concerns, specifically scalability, resilience, and security. A production-grade system must be designed for enterprise-level robustness rather than just intelligence. 

To manage these complex requirements, development efforts should focus on the following three architectural pillars:

**Decoupling memory processing**

To ensure the user experience is never blocked by computationally expensive memory generation, a robust architecture must decouple memory processing from the main application logic. This is typically implemented via direct, non-blocking API calls to a dedicated memory service. 

This service-based approach ensures that failures or latency in the memory pipeline do not directly impact the user-facing application. This design also informs the choice between:

* **Online (real-time) generation:** Ideal for conversational freshness.
* **Offline (batch) processing:** Useful for populating the system from historical data.

**Resilience and scalability**

As an application grows, the memory system must handle high-frequency events without failure. Systems must prevent deadlocks or race conditions when concurrent requests try to modify the same memory. Mitigation strategies include transactional database operations or optimistic locking, though these can introduce queuing or throttling. A robust message queue is essential to buffer high volumes of events and prevent the memory generation service from being overwhelmed.

Furthermore, the memory service must be resilient to transient errors. If an LLM call fails, the system should use a retry mechanism with exponential backoff and route persistent failures to a dead-letter queue for analysis.

**Data consistency and replication**

For global applications, the memory manager must use a database with built-in multi-region replication to ensure low latency and high availability. Because consolidation requires a single, transactionally consistent view of the data to prevent conflicts, client-side replication is not feasible. 

The memory system must handle replication internally, presenting a single, logical datastore to the developer while ensuring the underlying knowledge base is globally consistent. Managed memory systems, such as Memory Bank on Gemini platform, should assist in addressing these production considerations, allowing developers to focus on core agent logic.

#### Summary

To support enterprise-scale production, memory-enabled agents must decouple memory generation from application logic using non-blocking, service-based architectures. System resilience is maintained through robust message queuing, retry mechanisms with exponential backoff, and internal handling of multi-region replication to ensure data consistency. Ultimately, these architectural patterns guarantee that a memory system remains scalable, performant, and reliable under high-frequency, concurrent demand.

### Mitigate privacy and security risks

Memories are derived from and include user data, requiring stringent privacy and security controls. To maintain integrity and protect sensitive information, production systems must implement the following safeguards:

* **Enforce data isolation:** Strictly isolate memory at the user or tenant level. Use restrictive access control lists (ACLs) to ensure an agent serving one user never accesses the memories of another.
* **Grant user control:** Provide users with programmatic control to opt out of memory generation. Users must also be able to request the deletion of all personal files from the archive.
* **Redact sensitive information (PII):** Meticulously redact personal information (PII) from data. This ensures knowledge is saved without creating a liability.
* **Validate and sanitize data:** Validating and sanitizing information before committing it to long term memory. Use safeguards like Model Armor to prevent malicious users from corrupting persistent knowledge through prompt injection (also known as memory poisioning).
* **Anonymize shared memory:** Perform rigorous anonymization for shared memories. This prevents sensitive information from leaking across user boundaries and mitigates exfiltration risks.

#### Control access with IAM conditions

To technically enforce data isolation principles at the infrastructure level, you can leverage Identity and Access Management (IAM) controls. By default, sessions IAM permissions are at the project level. Let’s explore how to use IAM Conditions to control more granular access to Gemini platform sessions and memory resources.

You can apply IAM Conditions to all kinds of principals, including users of your project and service accounts. That way you can restrict access to your sessions and events so that a user can only access their own information, or so developers can only view certain session and memory resources without special permission grants.

<div class="md-tabs">
  <input type="radio" name="restricting-access" id="tab-restricting-access-1" checked>
  <label for="tab-restricting-access-1">Restrict Access to Sessions</label>
  <input type="radio" name="restricting-access" id="tab-restricting-access-2">
  <label for="tab-restricting-access-2">Restrict Access to Memories</label>
  <div class="tab-panel">

You can control access to sessions based on the userId string within the session resource using the API attribute `[aiplatform.googleapis.com/sessionUserId]` with an expression written in Common Expression Language. User ID is an arbitrary string that is provided when creating sessions, like `userId = "userA"`.

Example to grant read access to sessions with exact user ID match:

```bash
gcloud projects add-iam-policy-binding YOUR_PROJECT_ID \
    --member="user:userA@gmail.com" \
    --role="roles/aiplatform.sessionViewer" \
    --condition="title=Session Access Condition,
     expression=api.getAttribute('aiplatform.googleapis.com/sessionUserId', '') == 'userA'"
```

For more information, see [Specialized Session IAM roles](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/sessions/iam-conditions#session-roles).
  </div>
  <div class="tab-panel">

You can control access to memories based on the scope field within a memory resource using the API attribute `[aiplatform.googleapis.com/memoryScope]` with an expression written in Common Expression Language. Scope is an arbitrary dictionary that is provided when creating or generating memories, like `{'user_id': '123'}`, that lets you organize which memories belong to which group. 


Example to grant read access to memories with exact user ID match:

```bash
gcloud projects add-iam-policy-binding YOUR_PROJECT_ID \
    --member="user:userA@gmail.com" \
    --role="roles/aiplatform.sessionViewer" \
    --condition="title=Memory Access Condition,
     expression=api.getAttribute('aiplatform.googleapis.com/memoryScope', {}) == {'userId': 'userA'}"
```

For more information, see [Specialized Memory Bank IAM roles](https://docs.cloud.google.com/gemini-enterprise-agent-platform/scale/memory-bank/iam-conditions#memory-roles).
  </div>
</div>


---

#### Summary

Memory systems require robust data isolation via ACLs and granular user controls for data opt-out and deletion. Protecting the knowledge base also involves redacting PII, anonymizing shared procedural memories, and using sanitization tools to prevent memory poisoning and prompt injection. To technically enforce these boundaries, you can apply IAM Conditions using Common Expression Language. Restricting access based on the userId attribute for sessions and the scope attribute for memory ensures that users and service accounts only interact with authorized information. 

---











