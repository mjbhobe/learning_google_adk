<link rel="stylesheet" href="./tabs.css">

# Agent Fundamentals

## Introduction to AI Agents

Imagine telling a digital assistant to perform a task. Then, you walk away to grab a coffee. While you're gone, the system doesn't just search the web; it analyzes data, makes strategic decisions, securely uses your company's internal software, and executes the entire task flawlessly on its own.

You're not dreaming. It's happening right now, and it’s called an **AI agent**.

But how do agents actually work? Where and when are they useful in the real world? How are they different from other Google AI tools? This course gives a conceptual overview of AI agents. Discover how these systems use autonomous action and reasoning to solve complex problems, and explore the technical architecture, models, tools, and orchestration, that enables agents to learn, plan, and achieve goals on your behalf.

So, what exactly is an AI agent? An AI agent is a software system that uses artificial intelligence, usually language models, to achieve a specific goal on behalf of a user. Agents observe the world and act upon it, using the tools and inputs that it has available.

Unlike simple chatbots or assistants that follow predefined rules, agents focus on autonomous action. This means they have a higher ability to independently set goals and carry them out within a defined environment. Agents can also be proactive in their approach to reaching their goals.

### Gen AI agents: Beyond the models

Now that you know what an AI agent is, let's look at how they operate under the hood. In the following video, you'll explore how agents combine a continuous reasoning loop with practical tools to solve complex problems and automate multi-step tasks.

[YouTube Video: 
Gen AI agents: Beyond just models](https://www.youtube.com/watch?v=H8cO3iBXx9Q)

### Core capabilities of an agent

AI agents are highly flexible, and their intelligence and effectiveness are driven by a few core features. These features work together to give the agent the ability to understand goals, plan steps, and interact with other systems. Because the AI field and its tooling are evolving at a rapid pace, these core capabilities are just the starting point. New tools, frameworks, and features are being built every single day, constantly expanding what agents can achieve.

True agents are characterized by five essential capabilities:

1. **Autonomous operation**
AI agents don't just respond to queries; they work independently toward an objective. Once given a goal, they proactively determine and execute the necessary steps without requiring explicit instructions or human intervention for every action.

2. **Reasoning and planning**
Agents leverage advanced AI models to make informed decisions and adapt to changing environments.

3. **Continuous learning**
Agents have the ability to learn from experience and continuously improve their performance over time.

4. **Environmental awareness**
Agents observe and perceive their environment through various inputs like user requests, API responses, database states, and error messages. They build a model of the world and update it as they work.

5. **Tool use**
Agents interact with the outside world using the tools at their disposal. This might include APIs, databases, external services, or other systems, enabling them to go beyond just generating text to actually performing actions.

### Agents work best together

While autonomous action, reasoning, planning, and continuous learning enable a single agent to perform powerful tasks, agents often reach their maximum potential when they work together.

**Multi-agent collaboration** allows agents to share knowledge, divide complex tasks, and coordinate their actions to achieve large-scale goals that a single agent could not manage alone. This ability to chain actions and collaborate is precisely what makes them so valuable in the workplace.


### How can agents help in the workplace?

Agents analyze situations, use multiple tools, and make informed decisions without requiring constant human input. They are also capable of handling multi-step tasks that a model alone cannot, such as researching a agent-use-examples, troubleshooting code, or accessing a system by chaining together actions.

AI agents can perform actions across many industries. 

<div class="md-tabs">
  <!-- Tab 1 (Default selected) -->
  <input type="radio" name="agent-use-examples" id="tab-agent-use-examples-one" checked>
  <label for="tab-agent-use-examples-one">Customer Service</label>
  <!-- Tab 2 -->
  <input type="radio" name="agent-use-examples" id="tab-agent-use-examples-two">
  <label for="tab-agent-use-examples-two">Marketing</label>
  <!-- Tab 3 (Optional: remove if only 2 tabs) -->
  <input type="radio" name="agent-use-examples" id="tab-agent-use-examples-three">
  <label for="tab-agent-use-examples-three">Research and Analysis</label>
  <!-- Tab Panels (match the order of the inputs above) -->
  <div class="tab-panel">
    <p>Agents can create support tickets, process simple refunds, and autonomously resolve complex customer issues using internal knowledge bases without human intervention.<br/>
    Example workflow for autonomous refund processing:
    <ol>
    <li>A customer asks for a complex refund.</li>
    <li>The main orchestrator agent sends the task to a verification agent to check the rules and look up the order details.</li>
    <li>The verification agent sends the approved information to the fulfillment agent.</li>
    <li>The fulfillment agent then handles the money refund all by itself and sends the final confirmation email to the customer.</li>
    </ol>
</p>
  </div>
  <div class="tab-panel">
    <p>Agents can generate personalized marketing campaigns, including drafting ad copy, finding and creating images, scheduling posts, and analyzing user behavior.<br/>
    Example workflow for a personalized campaign launch:<br/>
    <ol>
    <li>The main orchestrator agent starts a new product campaign.</li><li>It tells a copywriting agent to write ads and an image creation agent to create graphics aligned with the company's brand identity.</li><li>The scheduling agent chooses the best times to post online to maximize engagement from the target audience.</li><li>Finally, an analytics agent reviews the performance of the ads and tells the main orchestrator agent how to make them better.</li></ol>
    </p>
  </div>
  <div class="tab-panel">
    <p>Agents can perform multi-step research using web searches to gather current data, summarizing findings, and then writing a final report or drafting an email. <br/>
    Example workflow for generating a market analysis report:
    <ol>
    <li>The orchestrator agent is asked to write a report.</li>
    <li>It tells a specialized research agent to search the internet for relevant facts and statistics.</li>
    <li>The raw data the research agent gathers goes to a data cleaning agent that normalizes it and formats it properly.</li>
    <li>A synthesis agent reviews the clean data and writes the first draft of the report.</li>
    <li>The orchestrator agent then sends out the final report.</li>
    </ol></p>
  </div>
</div>

#### AI agents versus traditional chatbots

To truly understand the power of AI agents, it helps to look at where previous technology falls short. In this example, you'll explore how a traditional chatbot handles a complex customer request.

Traditional chatbots are reactive and limited to fixed scripts and single data sources. This can prevent them from solving complex problems.

**Step 1: The customer initiates a complex request**

Imagine a customer requires assistance with a multi-part issue, such as: "I need a refund for order number 123, but I used two different gift cards and a credit card."

**Step 2: Data access limitations**

The chatbot can only access the Order Status API (to confirm the item was shipped/returned) but cannot access the Finance/Policy API needed to verify rules or process the payment splits.

**Step 3: Static response**

The chatbot responds with its only option for non-standard issues: "I am unable to process complex refunds. Please wait for a human agent or call our support line."

**Step 4: Failure point**

The chatbot fails to resolve the issue. The customer is forced to wait, and a human agent must spend time manually gathering the necessary data (order details, payment sources, policy) that an agentic system can handle automatically.

**Summary**

The complex refund is unresolved. The chatbot proved to be functionally limited, forcing the customer to experience a long wait time before their issue is addressed.

**Compare the two scenarios**

Compare the two scenarios involving a complex customer refund. The first scenario utilized an AI agent that provided autonomous refund processing (review the Customer service tab above), while the second used a traditional chatbot. The chatbot failed, whereas the agentic system succeeded. The key takeaway is that chatbots are limited to pre-defined scripts while AI agents can act autonomously.

#### The agent architecture

To grasp how AI agents accomplish such a wide variety of autonomous tasks, it's important to examine the technical architecture that governs their workflows. AI agents rely on models, tools, and memory to work effectively. Together, these elements enable agents to observe, plan, and act in the world to achieve their goals.

*Note:* This video begins at 2:37. This is the intended behavior as this section of the video covers agent architecture.

[YouTube Video -> 
Intro to Agents: What's new and what we've learned ](https://www.youtube.com/watch?v=NWF5Jo0-ziY&t=157s)


#### Key takeaways

This introduction to AI agents highlights a fundamental shift in how technology solves complex problems:

* **From reactive prompts to autonomous goals:** Agents focus on independent action to achieve specific objectives rather than just following predefined rules.
* **From text generation to system integration:** Agents use tools and APIs to act upon their environment, enabling them to perform functional tasks across multiple systems.
* **From fixed scripts to reasoning and planning:** Agents leverage AI models to adapt to changing information and proactively determine the best path forward without human intervention.
* **From isolated answers to executive resolution:** Unlike traditional chatbots, agents can autonomously manage entire workflows in areas like marketing, research, and customer service.

This module demonstrates that the power of agents lies in their transition from an advisory role to an executive one, capable of automating end-to-end workplace processes.  