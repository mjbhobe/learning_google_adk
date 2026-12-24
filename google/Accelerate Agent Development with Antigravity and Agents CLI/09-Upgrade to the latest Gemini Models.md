<link rel="stylesheet" href="./tabs.css">

# Upgrade to the latest Gemini Models

## Production model upgrade strategy

Upgrading a production-grade generative or agentic system requires a structured strategy to maintain output quality, latency, and cost. Swapping models in live applications can introduce silent regressions that degrade user experience or derail agents. To mitigate these risks, you must establish rigorous testing pipelines that span from isolated offline evaluations to controlled online rollouts.

In this module, you'll learn how to plan a model upgrade, including building code, load, and output quality regression tests. You'll explore how to deploy upgrades online using A/B testing and shadow mode, how to identify and reduce prompt engineering technical debt, and how to identify risks specific to agents. Finally, you'll review a step-by-step checklist for migrating live applications safely.

By the end of this module, you'll be able to:

1. Explain why upgrading production generative and agentic systems requires a dedicated quality evaluation workflow.
2. Identify the goals of code, load, and output quality regression testing in an upgrade pipeline.
3. Design online model rollout architectures using A/B testing and shadow mode configurations.
4. Refactor legacy prompt templates and unwind prompting anti-patterns to reduce technical debt.
5. Differentiate between traditional software testing (SDLC) and machine learning (ML) evaluation for AI agents.
6. Execute a model upgrade checklist to migrate live applications and agents.

### Planning and strategy for model upgrades

In this lesson, you'll learn how to plan your model upgrade strategy and design a comprehensive regression testing suite to de-risk upgrading your production application.

Upgrading to the latest foundation models is necessary to stay competitive, improve output quality, and take advantage of the latest capabilities. However, upgrading a system that is already serving production users carries technical risks. While systems in production provide clear performance and latency baselines, they also introduce the possibility of regressions. To prevent these failures, you must run three distinct types of tests—code, load, and quality—before switching over production traffic to the new model version.

By the end of this lesson, you'll be able to:

1. Explain why upgrading production models is an operational necessity that carries a risk if not done properly.
2. Identify different types of regression tests required for a model upgrade.
3. Differentiate between software code regression tests and generative quality regression tests.

#### Why model upgrades are hard but necessary

To keep your application competitive, you must access the latest model versions and capabilities. Upgrading gives your application access to the latest and greatest performing models to maintain your organization's performance edge. Furthermore, model deprecation is an unavoidable part of the foundation model lifecycle. Model providers eventually retire older model versions, making upgrades mandatory.

However, upgrading a live system that is in production and serving users is challenging:

* **The Advantage:** you have a baseline for what is good enough. You already know what standards you must meet for output quality, latency, and cost.
* **The risk:** you risk introducing silent regressions. Swapping the underlying model can alter response styles, break output formats, or fail on inputs that the older model handled perfectly.

**Because of this risk, you can't treat model upgrades as simple drop-in replacements. You must design a formal strategy to evaluate, measure, and mitigate upgrade risks before deploying changes to users.**

#### Three kinds of tests

To ensure a successful upgrade, you must test your system systematically. You must verify that the new model version doesn't break integration code, degrade system performance under load, or reduce response quality.

To prevent regressions, your upgrade plan must include three distinct types of tests:

**Code regression tests**

Traditional software regressions tests. Regressions are caught via standard DevOps best practices (unit tests, CI/CD pipelines). **Testing from a software engineering perspective.**

**Load tests**

Performance and infrastructure tests. You must verify that your system can handle production traffic volumes with the new model. Latency, throughput, and token consumption rates can shift significantly between model versions, which affects your system's service-level objectives (SLOs). **Testing from an infrastructure perspective.**

**Model output quality regression tests**

Generative and agentic system quality tests, often called evaluations. You must verify that the quality of the model's output doesn't degrade. The new model's outputs may differ from the old model's outputs. Outputs may be of lower quality in some cases, or differ in response style or format. **Testing from an ML/DS perspective.**

#### Check for prerequisites

Before you run model quality evaluations, verify these prerequisites:

1. **Stack compatibility:** Ensure the new model version is available in your required Google Cloud regions
2. **Feature availability:** Confirm the new model version supports the capabilities you use, such as fine-tuning or context caching.
3. **Cost boundaries:** Calculate the cost impact of the new model's token pricing against your typical production traffic volumes to ensure the new model fits your budget.

While all three test categories are essential, <span style="color:#569CD6;">evaluating model output quality</span> represents the <span style="color:#569CD6;">most complex challenge</span>.

The remainder of this module focuses on establishing a quality evaluation process to protect your production system from output quality regressions.

### Offline and online evaluation for model upgrades

In this lesson, you'll learn how to design safe upgrade evaluation pipelines for both offline testing and online production traffic testing.

Exposing users to an unvalidated model is a risk. You must establish a strong quality baseline and pass all offline tests before routing traffic to the new model. However, offline evaluations only provide a directional indicator, not a statistical guarantee. To confirm that the new model maintains quality in the production, you must deploy it online using either A/B testing or shadow mode. If your online tests reveal failures that your offline evaluations missed, you must perform an analysis to find and resolve the testing gap.

By the end of this lesson, you'll be able to:

1. Differentiate between offline and online evaluations.
2. Compare A/B testing and shadow mode deployments.
3. Resolve diagnostic gaps when online results mismatch offline evaluations.

#### Offline vs. online evaluation

Always start your model upgrade evaluation offline. You must establish a strong baseline and pass all offline tests (matching or exceeding the previous model’s output quality) before exposing the new model to online traffic.

However, a comprehensive upgrade plan requires running both offline and online evaluations, because they serve different purposes:

* **Offline Evaluations:** 

    Run in isolated testing environments using historical logs or synthetic datasets. These tests are fast, cheap, and safe. However, they only provide a directional indication of production performance rather than a statistically significant guarantee.

    **Outputs:** model performance metrics (computable, autorater based, annotator-based).

    Data science and engineering teams own this phase.

* **Online Evaluations:** 

    Run in production or staging environments connected to real user traffic. These tests provide high-confidence, statistically significant signals of production performance, but carry user-facing risk.

    **Outputs:** estimates of organizational metrics based on explicit or implicit user feedback, such as session length or customer retention.

    This phase requires close collaboration among data science, engineering, DevOps, and site reliability engineering (SRE) teams.


#### A/B testing vs. shadow mode

When you transition from offline to online testing, you must choose an online deployment strategy that minimizes user-facing risk. The two primary strategies are **A/B testing** and **shadow mode**.

**A/B Testing Mode**

![A/B testing mode](images/AB-Testing-Mode.png)

In an A/B test, you split production traffic between a control group (running the old model) and a test group (running the new model) of end users.  

A/B testing is preferred in B2C use cases with high volume of end users, when downstream business metrics (like conversion, click through rates, or engagement) must be measured, or UX considerations mean you cannot expose the two models directly to end users. For example, use A/B testing in retail conversational search, customer service agents, social media assistants. You must run the test until you gather enough user actions to prove the new model performs as well as, or better than, the old one.

**Shadow mode**

![Shadow Mode](images/shadow-mode.png)

In a shadow deployment, your system routes some or all production queries to both the old model and the new model. There are two types of shadow modes depending on where the new model predictions are surfaces, and both can be run simultaneously:

**Invisible shadow mode (log-only)**

The system writes the shadow model's responses to a database alongside the production model's logs. Human annotators or autoraters compare the outputs later using side-by-side (SxS) evaluation.

This configuration carries zero user risk and requires no frontend UI changes.

**Visible shadow mode (User Acceptance Testing--UAT SxS UI)**

The application surfaces outputs from both models (typically to a subset of test users or internal User Acceptance Testing (UAT) staff) to gather live preference feedback.

This option requires modifying the user interface.

#### Criteria for choosing

Your choice depends on your user experience constraints and measurement goals:

**Use A/B testing**

When you must measure downstream organizational impact, have high traffic volumes, can tolerate minor user-facing quality risks, or want to hide the generative model from users.

**Use Shadow mode**

When user experience consistency is critical; the potential of a degraded experience is very high risk. Examples: talk2doc type apps, knowledge work assistants and copilots, code generation and assistance tools, generative and agentic systems for marketing, retail merchandising and assortment related solutions, content generation related tools, risk and fraud use cases.

#### Analysis of a failed online/passed offline test

Sometimes, a model upgrade passes all offline evaluations with high quality ratings, yet performs poorly when launched in an online test. This mismatch points to a diagnostic gap.

A diagnostic gap means your offline evaluation dataset doesn't accurately represent the queries, edge cases, or user behaviors occurring in production. To resolve this gap, you must run an iterative diagnostic loop:

**1. Identify the discrepancy**

Compare the production logs where the model failed against your offline test cases. Pinpoint what use cases, inputs, phrasing, or user behaviors the offline data missed.

**2. Update the dataset**

Extract those missed patterns from production data and add them to your offline evaluation dataset (anonymize as needed).

**3. Re-run offline evaluation**

Your offline evaluation should now show failures on the same types of inputs that caused failures online.

**4. Optimize**

Perform hill climbing offline until the model passes both the old test cases and the newly added production edge cases.

**5. Re-evaluate online**

Repeat the online evaluation process.

<span style="font-size: 1.25em;">**By treating online failures as data collection opportunities, you ensure your offline evaluations evolve alongside real-world customer usage.**</span>

### Gen AI-Specific Technical Debt

In this lesson, you will learn about two key technical debt challenges in generative AI: prompt engineering debt and factuality drift. You will also explore how GenAIOps helps manage technical debt and model upgrades.

As generative systems mature, they naturally accumulate prompt engineering technical debt.

Overfitting prompt instructions to legacy model eccentricities using magic words, overloading prompts with instructions to fix minor edge cases, or relying on ‘vibe check’ and neglecting data-driven evaluations degrades performance when migrating to newer, more capable models.

To upgrade successfully, you must identify and unwind these anti-patterns. As your systems age, changing facts over time present a unique challenges. Finally, because model deprecations are recurring lifecycle events, you must invest in reusable GenAIOps tooling to automate regression testing and protect system dependencies over the long term.

By the end of this lesson, you'll be able to:

1. Identify and refactor prompt engineering technical debt.
2. Explain why relying on vibe evaluations jeopardizes the model upgrade process.
3. Recognize factuality drift.
4. Identify the key GenAIOps building blocks needed to ease model upgrades.

#### Unwinding prompt technical debt

Generative and agentic systems naturally accumulate prompt engineering technical debt. Early in development, writing quick prompt instructions is a cheap way to get results. However, over time, these prompt adjustments accumulate debt (usually, incrementally) that you must unwind during an upgrade.

Unwinding prompt engineering debt is especially important when migrating from older model generations. Older models required highly customized, complex prompts to achieve basic quality. Newer models possess significantly better reasoning capabilities, and legacy prompts can confuse newer models and in some cases degrade performance.

You must identify and refactor four common prompt engineering anti-patterns:

**Spaghetti prompting**

Tangling multiple instructions and constraints over time into long, complex, and poorly structured prompts, leading to inconsistent outputs.

**Hocus pocus prompting**

Overfitting prompts to a model's eccentricities using specific "magic words."

**Prompt overload**

Lengthening system instructions with dozens of edge cases and examples. This bloat consumes context window space and reduces the model's ability to follow core instructions.

**Unintentional hill climbing**

Optimizing prompt templates on a small, non-representative set of queries. While the prompt passes the small test set, it fails to generalize when exposed to the wider distribution of production traffic.

#### Factuality drift

As you work with legacy generative and agentic systems, you must also watch for factuality drift. This occurs when outputs that were correct in the past are now incorrect because underlying facts changed.

For example, if your HR chatbot references an outdated policy document, its correct output is flagged as a regression unless you update your evaluation datasets.

<span style="font-size: 1.25em;">**Factuality drift is distinct from <span style="color:#569CD6;">data drift</span>, which refers to shifts in the distribution of user queries entering the system.**</span>

#### Scaling with GenAIOps

Upgrading a generative and agentic system without operational tooling is labor-intensive, slow, and prone to error. Because foundation models evolve rapidly, you face deprecation timelines repeatedly. Treating each upgrade as a manual project is unsustainable.

GenAIOps (LLMOps) is the collection of tools and practices that make building and running generative and agentic systems faster, easier, and less prone to failure. The benefits of GenAIOps extend to model upgrades, making them repeatable and fast instead of a one-off task, allowing you to move quickly to new models and stay cutting-edge, getting a recurring competitive advantage.

Upgrade projects are a great opportunity to invest in reusable ops capabilities, as you must build some of this GenAIOps functionality to execute the upgrade. The key building blocks of a mature GenAIOps stack relevant to upgrades include:

**Production telemetry and logs**

Good tracking and visibility of production activity is essential. You need production logs, full agent traces, information about user interactions and behaviors, and information from feedback UIs that may exist (like thumbs up/down interfaces). This information is essential for evaluating and testing your upgrade.

**Model routing and traffic-splitting middleware**

This layer routes traffic dynamically between different model versions. This enables smooth rollouts, A/B testing, and immediate rollbacks if the new model fails. It ideally includes support for shadowing—sending traffic to two models so the results can be compared (or even surfaced side-by-side to users in a shadow mode UI). Model routing is particularly useful for upgrades, letting you easily deploy and evaluate a new model online.

**Automated evaluation pipelines**

These pipelines run automated offline evaluations against your test datasets. They trigger every time you update a prompt or upgrade a model.

**Evaluation dataset versioning and lineage**

This process keeps your evaluation datasets versioned and aligned with your system's current data sources. This ensures you don't test new model versions against outdated facts. Data lineage ensures you know where the data came from.

**Evaluation experiment tracking**

All evaluation runs are logged in a system that tracks the dataset version, the prompts, the version of the agent, models used, code, evaluation results, and other metadata. This helps track hill climbing progress and aids debugging (especially of output quality regressions).

**Agent testing harnesses**

These harnesses simulate and test multi-turn agent interactions, tool calls, and agent planning and decision making in sandbox environments. This helps you better understand the effects of the model upgrade, along with aiding with regression testing both of output quality and code issues.

**Prompt and configuration registries**

These registries store and version prompt templates, system instructions, and configuration parameters (like temperature) outside your application code. This lets you quickly roll back changes or update prompts without redeploying the entire application.

#### Architecting for long-term resilience & scalability

Part of GenAIOps is ensuring your system is built resiliently. Dependencies and externalities can change on you at any time, and the better your system can monitor for and detect the following, the easier operating your system will be for:

✓ Embedding version upgrades.

✓ Tool upgrades.

✓ Changes in factuality

✓ Updates to knowledge bases and other data sources.

✓ Significant increases in number of users.

✓ Changes in distribution of user activity, like new intents and topics.

### Model upgrades for AI agents

In this lesson, you'll learn special concerns related to upgrading the foundation model behind an agent.

Unlike standalone prompts, AI agents make decisions, call tools, and execute multi-turn trajectories. A minor shift in reasoning behavior can derail planning loops or cause tool execution failures. To safely upgrade the foundation model powering an agent, you must bridge  two distinct cultures of testing—integrating traditional software engineering (SDLC) stateful environments with statistical machine learning (ML) evaluations. To do this, you'll explore how to construct sandbox testing harnesses with prod-like dependencies to validate complete agent trajectories.

By the end of this lesson, you'll be able to:

1. Explain why agentic architectures are sensitive to minor shifts in model behavior.
2. Differentiate between traditional software development lifecycle (SDLC) testing and machine learning (ML) evaluation for agentic systems.
3. Explain the infrastructure and dependency requirements for building agent testing harnesses.

#### Agent sensitivity to model upgrades

AI agents represent a major increase in complexity from single-turn prompt interfaces. When you upgrade the underlying model of an agent, a change in model behavior that is small for a single model call can lead to major changes in agentic behavior: multi-turn, tool selection, or routing can be significantly affected.

To safely upgrade an agent, you must navigate these challenges:

**Evaluating trajectories, not just isolated prompts**

You can no longer evaluate a single model response. You must evaluate the entire agentic structure, including evaluating tool selection, multi-turn trajectories, and decision-making logic rather than single-turn responses.

**Planning and reasoning shifts**

Minor changes in reasoning and instruction-following can alter the agent's internal planning. A newer model might interact with tools differently, run tools in a different order, or bypass an important validation step. Make sure to test your tools both in isolation and in trajectories.

#### The two cultures of software testing

To understand why agents are difficult to test, we must look at the two distinct cultures of software testing:

* Traditional Software Development Life Cycle (SDLC) with its complex user criteria, prod-like dependencies, and a stateful environment.
* ML evaluation with its statistical validity and bulk inference.

Agents represent the "worst of both worlds," requiring a cultural integration of both traditional software development practices and data science practices.

<table>
  <thead>
    <tr>
      <th></th>
      <th><strong>Deterministic SDLC testing</strong></th>
      <th><strong>Predictive ML / simple GenAI evals</strong></th>
      <th><strong>Complex agentic harness</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Data and test case requirements</strong></td>
      <td>
        <span style="color: #569CD6;">Complex, user journey-specific and user input-specific test criteria.</span><br><br>
        Flexible data quality constraints.<br><br>
        Small number of predetermined test cases.
      </td>
      <td>
        Simple and repeated individual testing criteria per test case (evaluation metrics).<br><br>
        <span style="color: #569CD6;">Strong data quality constraints.</span><br><br>
        <span style="color: #569CD6;">Strong statistical validity and test case coverage constraints.</span>
      </td>
      <td>
        <span style="color: #569CD6;">Complex, user journey-specific and user input-specific test criteria.</span><br><br>
        <span style="color: #569CD6;">Strong data quality constraints.</span><br><br>
        <span style="color: #569CD6;">Strong statistical validity and test case coverage constraints.</span>
      </td>
    </tr>
    <tr>
      <td><strong>Environment and execution requirements</strong></td>
      <td>
        <span style="color: #569CD6;">“Prod like” integration constraints.</span><br><br>
        <span style="color: #569CD6;">“Prod like” dependencies.</span><br><br>
        <span style="color: #569CD6;">Needs online, stateful environment.</span>
      </td>
      <td>
        No integration constraints.<br><br>
        Little to no dependencies.<br><br>
        Can be run in batch, offline.<br><br>
        <span style="color: #569CD6;">Requires bulk inference infrastructure.</span>
      </td>
      <td>
        <span style="color: #569CD6;">“Prod like” integration constraints.</span><br><br>
        <span style="color: #569CD6;">“Prod like” dependencies.</span><br><br>
        <span style="color: #569CD6;">Needs online, stateful environment</span> - 1 per individual test case.<br><br>
        <span style="color: #569CD6;">Requires bulk inference infrastructure.</span>
      </td>
    </tr>
  </tbody>
</table>

#### Agents combine the hardest parts of both worlds.

They require the complex, stateful environment and dependency integration of traditional software testing, combined with the statistical rigor and bulk inference scale of data science.

Setting up a baseline testing harness for an agent is a significant engineering effort that must be completed before you can even begin optimizing prompts.

### Execution plan for upgrades

In this lesson, you'll learn how to execute a model upgrade step-by-step using a structured migration framework.

Upgrading a production model requires addressing both deterministic software challenges and output quality evaluations in parallel. To learn how to meet this challenge, you'll explore a five-phase framework spanning scoping, baselining, optimization, online testing, and production rollout to transform high-risk upgrades into a repeatable, automated operation.

By the end of this lesson, you'll be able to:

1. Explain the different types of evaluation tasks to be tackled during the model upgrade process.
2. Apply a five-phase execution process to upgrade an application or agent to a new model.

#### Step-by-step model upgrade checklist

To execute a model upgrade successfully, split your challenges into two categories and address them in parallel:

|<span style="color:#569CD6">**Deterministic SDLC type tasks**</span>|<span style="color:#569CD6">**Output quality—ML/stats type tasks**</span>|
|:--|:--|
|Code and infrastructure changes—such as managing adjustment in thinking level parameters, different API response forms, or passing thought tokens between model calls. You test for and resolve these using standard software regression pipelines.|Changes in model behavior, response quality, length, or style. These require robust, data-driven evaluations.|

<div class="md-tabs">
  <input type="radio" name="five-phase-approach" id="tab-five-phase-approach-1" checked>
  <label for="tab-five-phase-approach-1">Five Phase Approach</label>
  <input type="radio" name="five-phase-approach" id="tab-five-phase-approach-2">
  <label for="tab-five-phase-approach-2">Phase 1</label>
  <input type="radio" name="five-phase-approach" id="tab-five-phase-approach-3">
  <label for="tab-five-phase-approach-3">Phase 2</label>
  <input type="radio" name="five-phase-approach" id="tab-five-phase-approach-4">
  <label for="tab-five-phase-approach-4">Phase 3</label>
  <input type="radio" name="five-phase-approach" id="tab-five-phase-approach-5">
  <label for="tab-five-phase-approach-5">Phase 4</label>
  <input type="radio" name="five-phase-approach" id="tab-five-phase-approach-6">
  <label for="tab-five-phase-approach-6">Phase 5</label>
  <div class="tab-panel">  

![5 Phase Approach](images/5-phase-approach.jpg)

  </div>
  <div class="tab-panel">  

<span style="font-size:1.25em;">Scoping and preparation</span>

1. **Review documentation:** Read through the migration guide and review the model cards to ensure the new model possesses the capabilities you need.
2. **Scope the migration effort:** Conduct a migration effort scoping to understand the resources and timeline required.
3. **Build a GenAIOps foundation:** Design for resilience. Don't treat the project as a one-off; build systems that anticipate future model upgrades.

  </div>
  <div class="tab-panel">  

<span style="font-size:1.25em;">Baseline evaluations and code updates</span>

1. **Establish acceptance criteria:** Define clear acceptance criteria for the model upgrade. This should include model output quality checks on offline evaluation datasets as well as online metrics and potentially metrics like latency and cost.
2. **Prepare offline evaluation data:** Document your evaluation requirements, create a comprehensive evaluation plan, and curate  offline golden evaluation datasets.
3. **Perform code updates & regression tests:** Make the necessary code modifications (including model parameters updates) to support the new model, and run standard software regression pipelines to ensure no code crashes.
4. **Run offline evaluations:** Execute comparative offline evaluations using your golden datasets to measure the existing model against the new one.

  </div>
  <div class="tab-panel">  

<span style="font-size:1.25em;">Analysis and optimization</span>

1. **Analyze and hill climb:** Analyze the evaluation results and iterate (hill climb) if necessary.  
    * Aim to simplify: Newer models are generally more capable. You can likely shorten prompts, stop using fine-tuned models, and condense prompt chains.

  </div>
  <div class="tab-panel">  

<span style="font-size:1.25em;">Online testing and staging</span>

1. **Develop a deployment plan:** Create an online testing and deployment plan. Document how you split traffic, log results, and roll back if quality degrades.
2. **Conduct load testing:** Run comprehensive load testing to ensure the infrastructure can handle the new model's latency and throughput service-level objectives (SLOs).

  </div>
  <div class="tab-panel">  

<span style="font-size:1.25em;">Rollout and production</span>

1. **Deploy in shadow mode or A/B test:** Roll out the new model using A/B testing and/or a shadow mode to safely complete online evaluations against live traffic without risking the primary user experience.
2. **Complete online evaluation:** Review production metrics and verify that the live metrics meet the acceptance criteria defined earlier.
3. **Perform full production rollover:** Officially switch 100% of production traffic to the new model.
4. **Sustain and monitor:** Conduct post-production sustain activities, including continuous monitoring to catch any ongoing data and model performance drift.

  </div>
</div>

## Upgrading to Gemini 3

Beyond improved output quality, Gemini 3 introduces improvements to reasoning capabilities along with the addition of media resolution controls, multimodal function calling, streaming, and more. However, migrating to Gemini 3 requires managing a few breaking changes.

In this module, you'll learn how to modify your code for the Gemini 3 update. You'll explore changes to sampling parameters and thinking, pass thought signatures in chained API calls, and configure media resolution controls. Finally, you'll learn how to implement multimodal function calling, stream tool executions, and choose the right Gemini 3 model.

By the end of this module, you'll be able to:

1. Configure Gemini 3 API calls that comply with sampling parameter recommendations.
2. Configure thinking levels and pass thought signatures in multi-turn conversations.
3. Implement media resolution controls to optimize multimodal processing costs and latency.
4. Implement multimodal function calling and stream tool executions.
5. Differentiate between Gemini Pro, Gemini Flash, and Gemini Flash-Lite.

### Gemini 3 sampling and thinking changes

In this lesson, you'll learn how to change your code to account for Gemini 3's sampling and thinking behavior.

Gemini 3 transitions away from users needing to set custom sampling parameters like temperatures and thinking token budgets. To prevent breaking changes and to take full advantage of the new models, you must align your code with these choices. You'll study the implications of the temperature setting, learn how to configure thinking levels, and analyze how to pass thought signatures in chained API sequences and tool executions.

By the end of this lesson, you'll be able to:

1. Address changes to sampling parameters in Gemini 3: temperature, top_p, and top_k.
2. Configure thinking levels and thought signatures in chained model calls.
3. Differentiate thought signature handling from thought preservation in Gemini 3.5 Flash.

### Gemini 3 sampling parameters: `temperature`, `top_p`, and `top_k`

Historically, developers set the temperature parameter to 0.0 to force deterministic, factual responses. In Gemini 3, this practice is strongly discouraged:

1. **Temperature 1.0 Optimized:** Gemini 3's reasoning capabilities are optimized for the default settings: `temparature` of 1.0 and `top_p` of 0.95. `top_k` is fixed at 64.
2. **API behavior:** While the Gemini 3 API accepts custom `temperature` and `top_p` values, doing so might cause a decrease in performance or looping issues.

For tasks requiring structured outputs, rely on `response_mime_type` and schema constraints rather than temperature lowering to enforce formatting.

#### Thinking levels, thought signatures, and thought preservation

Gemini 3 includes native reasoning capability (thinking). To manage this reasoning process, the API replaces legacy thinking budget parameters with thinking level configurations.

**Thinking level**

In Gemini 3, you control model reasoning depth by setting the categorical thinking_level parameter instead of setting a thinking token budget.

To migrate your configuration, transition from the legacy token-budget settings to the new level-based settings:

|||
|:--|:--|
|![Gears](images/gears.png)|**New setting (Gemini 3 and later):**<br/><br/>Use the thinking_level parameter to set a categorical reasoning depth.|

```python
# Configure thinking level using the Google Gen AI SDK
config = types.GenerateContentConfig(
    thinking_config=types.ThinkingConfig(
        thinking_level=types.ThinkingLevel.LOW
    )
)
```

> [!Note]
> The default value of a `thinking_level` parameter differs between models, so check the model card. Values are `"minimal"`, `"low"`, `"medium"`, or `"high"`. Experiment with `thinking_level` to find the optimal setting for your specific cost, latency, and performance needs.

|||
|:--|:--|
|![Gears](images/gears.png)|**Legacy setting (Gemini 2.5 and earlier):**<br/><br/>Older models required a numeric token budget limit. The recommendation is to remove this parameter. Note: Specifying both thinking_level and thinking_budget in a single config object triggers an API error.<br/><ul><li><b>Fine-tuning warning:</b>If you are performing Supervised Fine-Tuning (SFT) on a Gemini 3 model, you must disable thinking (thinking_level set to "minimal") during the training phase.</li><li><b>Deprecation:</b> Transition away from legacy token-level thinking budget fields, as future API updates will remove them.|

#### Thought signatures

In Gemini 3, thought signatures are introduced—encrypted tokens that preserve the model’s reasoning state during multi-turn conversations, specifically when using Function Calling.

|||
|:--|:--|
|![GenAI](images/genai-model.png)|When a thinking model calls an external tool, it pauses its internal reasoning process. The thought signature acts as a "save state," allowing the model to resume its chain of thought seamlessly once you provide the function's result.|

Gemini 3 Pro enforces stricter validation and updated handling on thought signatures. To ensure the model maintains context across multiple turns of a conversation, you must return the thought signatures in your subsequent requests.

* Model responses with a function call always return a thought signature.
* When there are parallel function calls, the first function call part returned by the model response has a thought signature.
* When there are sequential function calls (multi-step), each function call has a thought signature, and clients must pass the signature back.
* Model responses without a function call return a thought signature inside the last part returned by the model.

If you are using the Google Gen AI SDKs and utilizing the standard chat history features or appending the full model response, thought_signatures are handled automatically. You don't need to make any changes to your code.

> [!Note]
> If you are interacting with the API directly or managing raw JSON payloads, you must correctly handle the thought_signature included in the model's turn. You must return this signature in the exact part where it was received when sending the conversation history back. If proper signatures are not returned, Gemini 3 returns a "400 Error" in the content block is missing a thought_signature”.

#### Thought preservation

In Gemini 3.5 Flash, the model maintains intermediate reasoning across multi-turn conversations automatically. When present in the conversation history, reasoning context carries forward automatically, improving performance on complex multi-step tasks like iterative debugging and code refactoring. No API changes are needed.

|||
|:--|:--|
|**New default behavior:**<br/><br/>Thoughts from previous turns are now preserved by default. The service no longer clears thought history from the conversation context before passing it to the model.|![GenAI](images/genai-model.png)|

When sending conversation history, be consistent with previous turns: either include the full context (thoughts, function calls, and responses) or omit it entirely. Partial context can degrade model performance.

> [!Note]
> Notice that thought preservation may increase token usage and response time. For simple, independent queries, clearing thoughts between turns can help.

#### Note on knowledge cutoff and backward compatibility

|||
|:--|:--|
| **Knowledge cutoff boundaries:**<br/><br/>Keep in mind that Gemini 3 has an internal knowledge cutoff of January 2025.| **Backward compatibility:**<br/><br/>While Google Cloud provides compatibility with older API schemas, you should refactor your code to use the native Gemini 3 API library to access all new features and guarantee long-term support.|

### Leveraging new Gemini 3 capabilities

In this lesson, you'll learn how to implement the new advanced features of Gemini 3, including media resolution controls, multi-modal function calling, and function calling streaming. You also learn how to select the appropriate model for your workload.

Gemini 3 introduces several new API capabilities that allow you to optimize performance, cost, and latency. You'll learn how to configure media resolution controls to downscale or upscale multi-modal inputs. You'll also explore advanced function calling capabilities, including multi-modal function calling and function calling streaming.

By the end of this lesson, you'll be able to:

1. Configure media resolution controls per media part or globally to optimize cost and latency.
2. Implement multi-modal function calling and function calling streaming to improve tool integration.
3. Match agentic workload requirements to Gemini Pro, Flash, or Flash-Lite.

#### Media resolution controls

Gemini 3 supports granular control of how the model processes multimodal (image, video, and audio) inputs by using the media_resolution parameter.

Higher resolutions improve the model's ability to read fine text or identify small details, but increase token usage and latency. The media_resolution parameter determines the maximum number of tokens allocated per input image, PDF page, or video frame.

You can set the resolution to low, medium, or high per individual media part or globally (via generation_config). If unspecified, the model uses optimal defaults based on the media type.

This control lets you balance processing quality, cost, and latency:

* **Low resolution:** Downscales input media. This option is ideal for high-volume analysis tasks where fine details are not required. It consumes a flat 258 tokens per image, which significantly reduces cost and processing latency.
* **High resolution:** Preserves or upscales input media. This option is necessary for tasks requiring precise detail analysis (such as reading small text on invoices). The token count scales dynamically with the image dimensions, which can consume thousands of tokens and increase latency.

**Recommended settings:**

<table>
  <thead>
    <tr>
      <th><strong>Recommended settings</strong></th>
      <th><strong>Usage guidance</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>High</td>
      <td>Image analysis tasks to ensure maximum quality.</td>
    </tr>
    <tr>
      <td>Medium</td>
      <td>Document understanding (PDFs) including OCR and layout understanding.</td>
    </tr>
    <tr>
      <td>Low</td>
      <td>Sufficient for most tasks.</td>
    </tr>
  </tbody>
</table>

```python
# Set resolution for multimodal inputs globally
config = types.GenerateContentConfig(
  types.MediaResolution.MEDIA_RESOLUTION_LOW 
)
```

You can also set media_resolution per individual media part.

> [!Note]
> By adjusting the media resolution based on user context, you can optimize your application's operational costs.

#### Advanced tool calling features

Gemini 3 expands its function calling capabilities to support richer integration patterns.

**Function calling: strict response matching**

Mismatched responses cause the model to return empty responses with finish_reason: STOP in most cases. Always follow these conventions:

<table>
  <thead>
    <tr>
      <th><strong>Requirement</strong></th>
      <th><strong>Details</strong></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Include <span style="color: #4EC9B0;"><code>id</code></span></td>
      <td>Every <span style="color: #4EC9B0;"><code>FunctionResponse</code></span> must include the <span style="color: #4EC9B0;"><code>id</code></span> from the corresponding <span style="color: #4EC9B0;"><code>FunctionCall</code></span></td>
    </tr>
    <tr>
      <td>Match <span style="color: #4EC9B0;"><code>name</code></span></td>
      <td>The <span style="color: #4EC9B0;"><code>name</code></span> in the response must match the <span style="color: #4EC9B0;"><code>name</code></span> in the call</td>
    </tr>
    <tr>
      <td>Match counts</td>
      <td>Return exactly one <span style="color: #4EC9B0;"><code>FunctionResponse</code></span> for each <span style="color: #4EC9B0;"><code>FunctionCall</code></span> received</td>
    </tr>
  </tbody>
</table>

**Multimodal function calling**

For Gemini 3, function declarations and response payloads can return multimodal data structures. The model can process this multimodal content in its next turn to produce a more informed response. The following MIME types are supported for multimodal content in function responses:

* **Images:** `image/png`, `image/jpeg`, `image/webp`
* **Documents:** `application/pdf`, `text/plain`

Developers often provide images outside the function response. This practice can lead to unexpected model behavior (such as thought leakage) and result in lower output quality. Follow the recommendation in the Multimodal Function Responses API documentation instead, and include multimodal content in the function response parts that you send to the model. The model can process this multimodal content in its next turn to produce a more informed response.

```python
# Include multimodal content in the function response
final_response = client.models.generate_content(
    model="gemini-3.5-flash",
    config=config,
    contents=[
        *previous_contents,
        response.candidates[0].content,
        types.Content(role="user", parts=[
            types.Part.from_function_response(
                name=tool_call.name,
                response={
                    "result": "instrument.jpg",
                    "image": base64_image_data,
                },
                id=tool_call.id,
            )
        ]),
    ],
)
```

**Function calling streaming**

For Gemini 3 models, you can request that function call arguments be streamed as they are generated by the model, rather than waiting for the full set of arguments to be generated. This is useful for reducing perceived latency when functions need to be called.

You can stream partial function call arguments to improve the streaming experience on tool use. This feature can be enabled by explicitly setting `stream_function_call_arguments` to `true`.

```python
get_weather_declaration = types.FunctionDeclaration(
  name="get_weather",
  description="Gets the current weather temperature for a given location.",
  parameters={
      "type": "object",
      "properties": {"location": {"type": "string"}},
      "required": ["location"],
  },
)
get_weather_tool = types.Tool(function_declarations=[get_weather_declaration])


for chunk in client.models.generate_content_stream(
   model="gemini-3.1-pro-preview",
   contents="What's the weather in London and New York?",
   config=types.GenerateContentConfig(
       tools=[get_weather_tool],
       tool_config = types.ToolConfig(
           function_calling_config=types.FunctionCallingConfig(
               mode=types.FunctionCallingConfigMode.AUTO,
               stream_function_call_arguments=True,
           )
       ),
   ),
):
   function_call = chunk.function_calls[0]
   if function_call and function_call.name:
       print(f"{function_call.name}")
       print(f"will_continue={function_call.will_continue}")
```

#### Choosing the right model from the Gemini 3 family

In legacy model generations, the "Pro" model was the default choice for complex tasks, while "Flash" was used for simple, cost-sensitive workloads.

The current recommended strategy for agentic workflows uses a tiered approach to optimize quality, speed, and cost:

**Gemini Pro**

Reserve for high-complexity cognitive tasks requiring deep reasoning, such as initial root planning, complex problem-solving, difficult coding, and critical decision-making.

**Gemini Flash**

Use as the primary "workhorse" for execution tasks, tool calling, and intermediate reasoning steps, offering the best balance of performance and efficiency.

**Gemini Flash-Lite**

Deploy for high-volume, low-latency reprocessing and structural tasks where speed and cost are paramount, such as intent routing, data extraction, tagging, and classification.

#### Consolidated notes on migration to Gemini 3

* Remove temperature, top_p, and top_k from your config (no longer recommended).
* Replace thinking_budget with thinking_level.
* Simplify prompts. If you used chain-of-thought prompt engineering to force reasoning, try thinking_level: medium or high with simpler prompts instead.
* Test PDF and document workloads. Token consumption for PDFs may increase (higher default resolution), while video token usage may decrease. Reduce media_resolution explicitly if requests exceed the context window.
* For Gemini 3 models, if a thought signature is expected in a turn but not provided, the model returns an error instead of a warning.
* For 3.5 Flash: thought preservation is now on by default. Reasoning context carries forward across turns, which improves performance but may increase token usage.
* Reduce unnecessary tool calls: start by reducing the thinking level (medium, low, or minimal); add a system instruction to constrain tool usage if overuse persists.
* Leverage combined tool use. Google Search, URL context, code execution, and custom functions can be used in the same request.
* If using multimodal function responses, move multimodal content inside function response parts, not alongside them.
* If using inline instructions with function responses, append them to the function response text separated by two newlines, not as separate parts.

<span style="font-size:1.25em;">The model upgrade phase is a good opportunity to evaluate different models and choose the best ones for your specific use cases.</span>














