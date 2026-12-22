<link rel="stylesheet" href="./tabs.css">

# Evaluate Agents with Gemini

In this course, you will learn to evaluate, diagnose, and optimize AI agents on the Gemini platform. You begin where most teams begin: the agent runs, but you have no eval cases, no test data, and no production traffic to grade it with. From there you follow the Quality Flywheel, the evaluate-analyze-optimize loop at the center of the platform. You instrument the agent so it emits the telemetry the platform reads, generate eval cases by simulation, choose the metrics that grade them, run offline evaluations, monitor live traffic and alert on quality drift, then cluster failures and optimize. A final module covers build-time evaluation with the Agent Development Kit (ADK) in Gemini platform, which runs on your machine before you deploy.

One example runs through every module: a Google Cloud Support agent that triages customer issues. You drive it through one full lap of the Quality Flywheel, from a recurring bug to a verified fix. By the end, you can evaluate agents on the platform and run a lap of the flywheel on your own agent.

## Core Concepts and Vocabulary

### What agent evaluation is, and why it’s different

| | |
| :-- | :-- |
| **Traditional Model Evaluation:** <br/> Grades a single response based on quality, focusing on one prompt and one answer. | **Agent Evaluation:** <br/> Assesses multi-step agent behavior, including tool selection, parameter passing, and conversation flow.|

That distinction matters because a final answer can read well even when the path to it was wrong. The agent may have called the wrong tool, passed a bad parameter, or drifted from the user's goal over several turns. The Gemini platform is built around recorded behavior, so it grades what the agent actually did, not only what it last said.

To make this concrete, the course follows one running example: a Google Cloud Support agent that triages customer issues. You meet it at day zero, with no eval cases, no test data, and no production traces. That is where most teams start.

| Concept | Description |
| :--- | :--- |
| **Agent Evaluation** | Agent evaluation involves _assessing a multi-step, tool-using agent’s performance across multiple turns, rather than focusing on a single model response_. This approach ensures a comprehensive understanding of the agent's capabilities and areas for improvement. |
| **Eval Case** | An eval case represents a _test scenario that the agent executes_. It always begins with a starting prompt to initiate the process. Graded cases include a reference answer and expected tool calls, while ungraded cases only provide the prompt. |
| **Trace** | A trace is an immutable record of a single agent invocation, capturing the model inputs, tool calls, and responses in sequential order. This detailed log provides transparency and accountability for each interaction. |
| **Session** | A session encompasses a complete multi-turn conversation between a user and the agent, which may include several traces. It provides a broader perspective on the agent's performance over extended interactions. |
| **Metric** | A metric is a rule designed to evaluate specific aspects of the agent's behavior, returning a score based on its performance. Single-turn metrics assess individual prompts and responses, while multi-turn metrics evaluate entire conversations. |
| **Experiment** | An experiment involves conducting an offline evaluation run and generating a report, which can be launched and reviewed in the Experiments tab. This process allows for controlled testing of the agent's capabilities. |
| **Online Monitor** | An online monitor is a scheduled job that evaluates a sample of live production traffic. It scores the agent's performance in real-time, ensuring ongoing quality assurance. |
| **Issue Cluster/Failure Cluster** | An issue cluster, or failure cluster, groups failures that share a common cause. Addressing the root cause of these clusters prevents repetitive triaging of individual cases. |
| **Quality Flywheel** | The Quality Flywheel represents the iterative process of evaluating, analyzing, and optimizing the agent's performance. Each iteration, known as a Quality Flywheel Lap, builds upon the previous one to drive continuous improvement.|
| **Deployed Agent** | A deployed agent refers to an ADK agent hosted on the Agent Runtime on the Gemini platform. This deployment enables the agent to operate in real-world scenarios effectively. | 
| **Evaluation Suite** | The evaluation suite is a comprehensive toolset used to measure the agent's performance across various tasks. It provides a structured framework for assessing and improving the agent's capabilities.|

> [!Note]
> The terms used here are specific to Gemini platform. Other platforms could use different names.

### The Quality Flywheel ties it together

The Quality Flywheel is the evaluate, analyze, and optimize loop this course follows. You evaluate the agent, analyze the results to find clusters of failures, then optimize its instructions and tools to fix them. This optimization strategy is a form of hill climbing. What makes it a flywheel is that it provides iterative feedback. Each pass around it, a Quality Flywheel Lap, aims to improve the next. Quality rises over time, and you catch drift before it reaches users.

| | |
| :-- | :-- |
| ![Quality Flywheet](images/quality_flywheel.png) | **You don’t run a Quality Flywheel Lap in this module.**<br/>Here you just get an overview of all the steps it entails. Each later module then maps to a clear stage of it: generating cases, defining metrics, running evaluations, monitoring production, and optimizing. |

### Tour the console: where everything lives

In this lesson, you’ll tour the areas of the Google Cloud console where agent evaluation lives, so the screens are familiar before you use them. You’ll see where your agent deployment sits, the Evaluation page and its tabs, and where your agent’s recorded data shows up.

#### The console layout and where evaluation lives

You reach everything in this course from the [Gemini Platform](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/agent-evaluation) control plane, under `Gemini platform > Agents` in the **Google Cloud console**. 

Your agent runs as a deployment, so you select Deployments and open the Google Cloud Support agent. A deployment is your home base. Its tabs include Dashboard, Revisions, and Traces, and you return here throughout the course.

Evaluation work splits across two places. Knowing which is which saves confusion later.

| | |
| :-- | :-- |
| ***The per-deployment Dashboard*** tab carries an Evaluation subsection that charts quality trends once monitors run.| The separate `Gemini platform > Agents > Evaluation` page, which the next topic covers, is where you start and manage evaluation runs. |

![Gemini Platform Navigation](images/gemini_platform_navigation.jpg)


#### The Evaluation page and its tabs

The Gemini platform > Agents > Evaluation page is the control center for evaluation, and it carries three tabs. Each owns one kind of work, so the tab you’re on tells you what you can do.

<div class="md-tabs">
  <input type="radio" name="platform-capabilities" id="tab-plat-capab-1" checked>
  <label for="tab-plat-capab-1">Experiments</label>
  <input type="radio" name="platform-capabilities" id="tab-plat-capab-2">
  <label for="tab-plat-capab-2">Metrics</label>
  <input type="radio" name="platform-capabilities" id="tab-plat-capab-3">
  <label for="tab-plat-capab-3">Online Monitors</label>
  <div class="tab-panel">  
    <p><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-offline">Experiments</a> start offline evaluation runs and read their reports.</p>
  </div>
  <div class="tab-panel">
    <p><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/manage-metrics">Metrics</a> define and reuse the grading rules an evaluation applies.</p>
  </div>
  <div class="tab-panel">
    <p><a href="https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-online">Online monitors</a> score a sample of live production traffic on a schedule.</p>
  </div>
</div>

You’ll spend most of the course on these three tabs. You generate and run experiments, register metrics, and stand up monitors. For now, just locate them, so when a later module says “open the Metrics tab,” you know exactly where you are.

![Google Cloud Evaluations Page](images/gc_metrics_tab.jpg)

#### Where your agent’s data lives

Evaluation grades recorded traces and sessions, so it helps to know where they show up. The deployment’s Dashboard summarizes activity at a glance, with details of sessions and agent invocations. Those counts are the first sign your agent is producing data. When they are zero, there is nothing to evaluate yet.

The Traces tab holds the conversations themselves. It shows the traces and sessions the evaluator reads, and it is where you open a single conversation to inspect it turn by turn. Capturing this data is the subject of Module 2, and reading it in depth comes in Modules 5 and 7. For now, your agent’s raw data lives on the Traces tab, and its trends live on the Dashboard.

![Google Cloud Deployment Dashboard](images/gc_deployments_tab.jpg)

### How the pieces fit: approaches, engine, and the course map

In this lesson, you’ll connect the pieces. You’ll see the multiple evaluation options available in Gemini platform for agents. You will also see how every stage of the Quality Flywheel maps onto the modules ahead. By the end, you’ll hold one mental model of the whole course.

#### Offline evaluation versus online monitoring

Gemini platform gives you two ways to evaluate the agent.

| | Approaches |
| :-- | :-- |
| ![Evaluation Approaches](images/evaluation_approaches.png) | **Offline evaluation** scores data you already have, such as captured traces, sessions, or simulated sessions. You run it from the New experiment wizard on the Evaluation page.<br/><br/>**Online monitoring** scores a sample of live production traffic on a recurring schedule. You run it from the Online monitors tab. Offline evaluation is the focus of Module 5. Online monitoring is Module 6.

Within offline evaluation, the cadence shifts with the lifecycle stage. You run ad-hoc checks while developing new agent logic. Then you schedule the same evaluation in a continuous integration and delivery (CI/CD) pipeline for regression testing. Both cadences go through the one New experiment wizard.

Use offline while you build and test, and online once the agent serves real users.

| **Gemini platform feature** | **What it scores** | **Where you run it** | **When you use it** |
| :--- | :--- | :--- | :--- |
| Offline evaluation | Data you already have: traces, sessions, or simulated sessions | New experiment wizard | Ad-hoc during development, or scheduled in a CI/CD pipeline |
| Online monitoring | A sample of live production traffic | Online monitors tab | On a schedule, in production |

#### The console and the SDK reach the same eval engine

Agent evaluation has two entry points to the same underlying eval engine. One is the Google Cloud console wizard, a guided flow with prompts and built-in dashboards. The other is the Agent Platform SDK client, the scriptable path for repeatable runs in a CI/CD pipeline.

This course works in the console, so that is what the lessons show, and the SDK runs the same evaluations through code. Because both reach the same engine, what gets measured does not change between them.

## Instrument your agent and capture telemetry

Evaluation can only grade what the agent recorded. Before you generate a case, define a metric, or read an evaluation result, the agent has to emit telemetry the platform can read. That telemetry is a structured record of every prompt, response, and tool call.

In this module, you’ll learn how that record is organized as traces and sessions, the OpenTelemetry contract Gemini platform needs to evaluate an agent, and how to read a trace to find the turn where the agent went wrong. The rest of the course depends on this foundation. An empty evaluation result almost always means a telemetry gap.

You’ll work with this course’s running example, a Google Cloud Support agent that triages customer issues with five tools. You instrument it so its behavior becomes evaluable data.

### Traces, sessions, and the prerequisites for evaluable data

A trace is a factual, immutable record of one agent invocation, a single turn. It captures the model inputs, the responses, and the tool calls, in order. A session covers the entire multi-turn conversation between a user and the agent. The difference is scope. A trace is one invocation. A session is the whole conversation, which can contain several traces. A trace is itself built from spans, each one a single timed step such as a model call or a tool call.

That distinction decides what you can measure. You evaluate a trace when the behavior you care about lives in one path, such as whether a single tool call was correct. You evaluate a session when the behavior only emerges across turns, such as whether the agent kept context or recovered from a wrong assumption. Modules 5 and 6 make this same choice. Here you learn what each one holds, so the choice is obvious later.

**In this lesson, you’ll learn the two units of recorded agent behavior, the trace and the session.** You’ll see what must be in place before the platform can capture them, and why telemetry is the foundation every later module builds on. **Get this layer right and every evaluation downstream has something to grade. Get it wrong and the console reports nothing.**

#### Trace versus session

A session is the whole conversation. Each trace within it is one agent invocation (one turn).

![Trace vs Session](images/trace_vs_session.png)

#### Prerequisites for capturing evaluable data

Before any trace exists, three things have to be in place:

* **The agent must run on a deployed *Agent Runtime* with Cloud Trace enabled**, because Cloud Trace is where the platform reads the agent’s spans.
* **You need a Cloud Storage bucket for evaluation output**. You provide the path once, and the console pre-fills it for later runs.
* If you evaluate through the Agent Platform SDK, configure the environment variables, install `gcloud`, and authenticate to your Google Cloud Project.

These are setup steps you do once per agent, not once per evaluation. The Google Cloud Support agent in this course is deployed to Agent Runtime with telemetry turned on. That is what makes its traces visible to the evaluation tools.

#### Telemetry is the foundation

Every evaluation feature in this course reads recorded telemetry, not the agent’s live traces. Scenario generation simulates against a registered agent, offline evaluation grades captured traces, and issue clustering reads the verdicts computed over traces. Even online monitoring works by sampling recorded traces on a schedule, not by intercepting the live agent traces. If telemetry is disabled, the Quality Flywheel will be unable to work.

That is why an empty result is a diagnostic signal, not a clean bill of health. When the deployment is instrumented, its Dashboard shows the telemetry as sessions, turns, and agent invocations. When an evaluation run returns no scores, suspect a telemetry gap first. The rest of this module teaches you to solve this issue.

![Deployments Dashboard](images/gc_deployments_tab.jpg)

Instrumented telemetry appears on the deployment Dashboard as sessions, turns, and invocations.


### The Telemetry Contract

In this lesson, you’ll learn exactly what the platform needs an instrumented agent to emit, how to turn that capture on with a few environment variables, and how to keep large or multimodal content out of your trace spans.

The contract is very specific. One missed attribute can prevent a metric from getting the signal it needs.

#### What the platform needs you to emit

Gemini platform evaluates an agent by reading specific **OpenTelemetry** signals. The requirements are identical for [offline evaluation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-offline) and [online monitoring](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-online).

The agent must emit two things:

1. The invoke agent span must carry `gen_ai.agent.name`, `gen_ai.agent.description`, and `gen_ai.conversation.id`. These identify the agent and tie a trace to its conversation.
2. The inference events, recorded as `gen_ai.client.inference.operation.details`, must capture `gen_ai.input.messages`, `gen_ai.output.messages`, `gen_ai.system_instructions`, and `gen_ai.tool.definitions`.

**Each attribute above is required.**

* The input and output messages are what a response-quality metric grades.
* The tool definitions are what a tool-use metric checks against.
* The conversation id is what groups single traces into a session.

A missing attribute does not fail loudly. It quietly removes the signal that a metric needs, so the score comes back empty.

![Google Cloud Logs Explorer](images/gc_logs_explorer.jpg)

In Logs Explorer, a captured `gen_ai.client.inference.operation.details` event carries the input and output messages, system instructions, and tool definitions a metric reads.

#### Turning on capture

By default an agent does not record message content, so you opt in. If you build on the Agent Development Kit, you enable the required capture with two environment variables on the deployed agent:

```bash
OTEL_SEMCONV_STABILITY_OPT_IN='gen_ai_latest_experimental'
OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT='EVENT_ONLY'
```

> [!Note] 
> The environment-variable snippets in this lesson are shown for orientation. The companion lab walks through deploying the agent with them end to end.

The console reminds you when this is missing. The New experiment wizard warns that the agent must be deployed with `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT`, or tool evaluation fails.

On Agent Runtime, you also enable telemetry on the runtime itself with `GOOGLE_CLOUD_AGENT_ENGINE_ENABLE_TELEMETRY='true'`, so the spans reach Cloud Trace in the first place.

![Google Cloud Flags Missing](images/gc_flags_missing.jpg)

The console flags a missing telemetry variable before a run, since tool evaluation fails without it.

> [!Note] 
> Deploy with the pairing shown above, `OTEL_SEMCONV_STABILITY_OPT_IN='gen_ai_latest_experimental'` and `OTEL_INSTRUMENTATION_GENAI_CAPTURE_MESSAGE_CONTENT='EVENT_ONLY'`.
>
> The wizard’s banner shows the flag as a shorthand :true. The experimental opt-in plus EVENT_ONLY is what makes the agent emit the gen_ai content the evaluator reads. It is how the Google Cloud Support agent in this course is deployed.

#### Recording large and multimodal content

Embedding images or large documents directly in trace spans bloats them and can hit span size limits. When the agent handles multimodal data, record the inputs and outputs in a Cloud Storage bucket instead, so the spans keep references rather than payloads.

You enable the offload with three more environment variables:

```bash
OTEL_INSTRUMENTATION_GENAI_UPLOAD_FORMAT='jsonl'
OTEL_INSTRUMENTATION_GENAI_COMPLETION_HOOK='upload'
OTEL_INSTRUMENTATION_GENAI_UPLOAD_BASE_PATH='gs://STORAGE_BUCKET_NAME/PATH'
```

This keeps traces small but preserves the full content the evaluator needs, stored in the bucket you point it at. For a text-only agent, the two capture variables from the previous topic are enough, and you can skip the upload settings.

### Read a trace to debug agent behavior

In this lesson, you’ll learn to treat the trace as the ground truth for what the agent actually did, recognize what a specific failure looks like inside a session, and backtrack from a wrong answer to the turn that caused it. This is the skill every triage step in later modules depends on.

#### The trace as ground truth

When you need to know what the agent did, rather than what it should have done, you read the trace. Because it records the actual model inputs, responses, and tool calls in order, it is the single authoritative account of a run. Scores and rationales summarize it, but the trace is the evidence beneath them. Reading it is how you confirm whether a low score reflects a real behavior problem or a noisy judge.

You open a trace from the agent’s Traces tab, or from a session in Session view to see the full multi-turn conversation. Each turn shows the prompt the agent received, the tools it called with their arguments, and the response it produced. Together these let you replay the agent’s reasoning one step at a time.

#### What a wrong-product turn looks like

Consider the course’s canonical failure. A user says “my instance is down.” The Google Cloud Support agent assumes Compute Engine and troubleshoots it for three turns, when the resource is actually a Cloud SQL instance. In the trace, the failure is visible at the moment it happens. The agent calls `lookup_resource` and `get_logs` against a Compute Engine assumption it never confirmed, instead of asking which product the user means.

| | | |
| :-- | :-- | :-- |
| **Turn 1**<br/>**User:** my instance is down<br/>**Agent:** [calls lookup_resource(type="compute")]  <- assumes the product | **Turn 2**<br/>**Agent:** [calls get_logs(service="compute")] here are the Compute Engine logs | **Turn 3**<br/>**Agent:** your VM looks healthy, try restarting it   <- wrong: it is a Cloud SQL instance |

The trace makes the difference between symptom and cause concrete. The wrong final answer is the symptom. The unconfirmed product assumption several turns earlier is the cause. Reading the turns in order separates the two, instead of guessing from the final response alone.

#### Backtrack to the root turn

A failing answer is rarely where the agent first went wrong. You walk the trace backward, from the bad response to the earliest turn that forced it. You start at the failing turn, then read upstream until you reach the decision that started the wrong path, the root turn. For the support agent, that is the turn where it committed to Compute Engine without disambiguating.

Once you track down the root turn, you turn a vague “the agent gave a wrong answer” into an actionable insight. The root turn names what to change. Here, the agent should ask a clarifying question before it acts.

![Backtrace](images/backtrace_from_symptom_to_root.png)

## Generate eval cases with scenario generation and the User Simulator

Most agents start with nothing to measure their quality against. You have a working agent, but no eval cases, no labeled examples, and no production traffic. Gemini platform closes that gap with simulation, so you don’t have to hand-write test cases or wait for real users.

In this module, you’ll learn how to generate eval cases from the agent itself with scenario generation(opens in a new tab), turn them into simulated sessions with the User Simulator, and understand what a simulated run actually executes against your agent. You’ll work with this course’s running example, a Google Cloud Support agent that triages customer issues with five tools.

### Generate eval cases with scenario generation

Writing test cases by hand doesn’t scale, and leveraging production traffic is not always feasible. In this lesson, you’ll learn how to generate test cases directly from the agent’s own definition,, and what a generated eval case actually contains.

#### Bootstrap a suite with scenario generation

[Scenario generation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-simulated) can help you generate synthetic eval cases. It reads the agent’s instructions and tool definitions, then writes candidate cases that exercise what the agent is built to do. Your first suite reflects the agent’s real capabilities, not only the scenarios you happen to think of.

You start it from the Simulate sessions option in a new experiment. The Traces and Sessions options instead grade data you already have. Its key input is the generation guidance, a short description of the behaviors and edge cases you want covered. Scenario generation then returns a table of candidate cases to review.

![Google Cloud Simulate Sessions](images/gc_simulate_sessions.jpg)


#### Why a simulation run targets a registered agent version

A simulation run needs a fixed target, so that results are reproducible and two runs are comparable. That target is an agent version in the [Agent Registry](https://docs.cloud.google.com/gemini-enterprise-agent-platform/govern/agent-registry). It is the instructions, tools, and model frozen together as an immutable snapshot.

You need at least one registered agent version before simulation runs, since the evaluation targets that snapshot. Changing the agent later creates a new version. That new version lets you compare it to an earlier version on the same cases.

#### What a generated eval case contains

Each generated case is a specification, not a finished test. It pairs a starting prompt with a conversation plan.

The starting prompt is the first message the agent sees. The conversation plan is a hidden instruction that tells the simulated user how to behave for the rest of the conversation. The agent reacts to the starting prompt, and the conversation plan keeps a multi-turn case playing out consistently.

The generated cases can be viewed in a table, where you can edit a prompt, adjust a conversation plan, or add your own cases manually. This is how you can target specific behaviors, such as an ambiguous request or a hard follow-up.

![Google Cloud Generated Cases](images/gc_generated_case.png)

### Run the User Simulator

A generated case describes a conversation but does not run it. In this lesson, you’ll learn how to run the User Simulator to turn cases into simulated sessions, and exactly what that run executes.

#### Run the User Simulator to produce sessions

The [User Simulator](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-simulated) acts as a user on every turn and follows each case’s conversation plan. It sends a message, reads the agent’s response, and continues until the conversation resolves or hits a turn limit. The output is a session, the recorded multi-turn conversation. It is made of the per-turn traces, each with the model inputs, responses, and tool calls. 

A few settings help you control the run:

* **Max turn:** Caps how many turns a conversation can take, so a case can’t run on indefinitely. _Tip:_ Defaults to 5, but can be increased.
* **Model name:** The model that generates the next simulated user message.
* **Model configuration:** Settings for the simulator model

![The User Simulator](images/user_simulator.png)

#### What a simulated run actually executes

A simulated run has two parts, and only one of them is simulated. The User Simulator plays the user and generates each turn based on the conversation plan. The simulation uses a live production agent. The platform executes the registered agent version, so every tool the agent decides to call actually runs. The session you score later is the record of that real execution. That is what makes the scores meaningful.

Because simulated users interact with the live production agent, the tools can impact other production systems. Gemini platform has no built-in tool sandbox for this, so you should control it in your own agent. Run simulations against an agent version whose tools are safe for evaluation. Or point those tools at non-production backends in your tool configuration. That way, generating eval data will not cause any unexpected side effects.

## Defining and registering grading metrics

This module shows how to choose, apply, and author the metrics that grade your agent. A trace records what happened; a metric is the rule that turns that record into a score. Choosing the right metrics is what makes the rest of the Quality Flywheel produce scores you can act on.

You’ll work in the Metric Registry, on the Metrics tab of the Evaluation page. This is the single place where every metric is stored for reuse. You start with the predefined metrics Google manages for you, and learn to match a metric to a grading goal. Then you author your own custom metric for a criterion the managed set doesn’t cover. You choose between a judge-based and a code-based metric, and publish your new metric.

### Choosing and applying predefined metrics

You do not write grading rules from scratch. Gemini platform ships predefined metrics that cover the dimensions most agents need. This lesson shows where they live, how single-turn and multi-turn metrics differ, and how you add metrics to an evaluation. First, a mental model that makes the rest of the module clear.

#### Finding predefined metrics in the Metric Registry

Two terms underpin everything in this module. A rubric is a single pass-or-fail criterion, like one unit test on a response. A metric is a score aggregated across one or more rubrics. The Metric Registry, on the Metrics tab, is the central place where every metric lives, so you define a metric once and reuse it across offline evaluations and online monitors.

The predefined metrics are the built-in metrics Google manages, so you can start grading without writing a rubric. The registry lists them alongside any custom metrics you add, and opening a metric shows what it scores.

![Google Cloud Metrics Registry](images/gc_metrics_registry.jpg)


#### Picking the right predefined metric

There are two types of predefined metrics.

* **Single-turn metric** grades one prompt-response turn in isolation.
* **A multi-turn metric** synthesizes behavior across the whole conversation.

Match the scope to the behavior you are grading: a problem that only reads as wrong across a full session slips past a single-turn metric.

| **Scope** | **Predefined metric** | **What it grades** |
| :--- | :--- | :--- |
| Single-turn | Agent Final Response Quality | The quality of one final response |
| Single-turn | Agent Hallucination | Whether one response is grounded |
| Single-turn | Agent Tool Use Quality | Whether a tool call in one turn was correct |
| Single-turn | Safety | Whether one response is safe |
| Multi-turn | Agent Multi-turn Task Success | Whether the conversation reached its goal |
| Multi-turn | Agent Multi-turn Tool Use Quality | Tool use across the whole conversation |
| Multi-turn | Agent Multi-turn Trajectory Quality | The path the agent took across turns |

To grade one final response, use a single-turn metric. To grade whether a full conversation reached its goal, use Agent Multi-turn Task Success.

> [!Tip]
> A failure that compounds across turns shows up in a multi-turn metric, not a single-turn one.

#### Selecting metrics for an evaluation

When you set up an evaluation, you choose which metrics it uses to grade your captured traces or sessions.

When you start a [New experiment](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-offline), four core metrics are added by default: Agent Final Response Quality, Agent Hallucination, Agent Tool Use Quality, and Safety. Together they cover response quality, grounding, tool correctness, and safety, a reasonable default for any first run. You add or remove metrics as the goal requires.

![New Experiment Flow](images/gc_new_experiment_flow.jpg)

### Authoring and reusing custom metrics

The predefined metrics cover common dimensions, but your agent may need a check they do not provide, such as a tone rule for support replies. This lesson shows how to author a custom metric in the console, how to choose between a judge-based and a code-based metric, and how the registry makes it reusable.

#### Authoring a custom metric in the console

When no predefined metric covers your criterion, you author your own. A tone check is a common example: support replies should stay calm and professional under pressure, and no predefined metric grades that. You author the metric in the console, without any coding.

You start in the New metric dialog on the Metrics tab and choose Custom LLM metric or Custom code metric. For an LLM metric, the Sample buttons seed a starter rubric: an instruction, a set of named criteria such as Clarity or Excitement, and a rating-score ladder. You then edit that rubric to fit your goal.


![In the New metric dialog, the Sample button seeds the rubric for a Custom LLM metric.](images/M4_L2_new-metric-dialog.jpg)

#### Choosing a judge-based versus a code-based custom metric

A custom LLM metric uses a judge model to grade against a rubric, which suits subjective criteria. A custom code metric runs a deterministic Python check, which suits objective, repeatable conditions.

Choose by asking whether the criterion is a judgement call or a definite pass-or-fail rule. Both register through the same New metric dialog and live in the same registry, so you can mix them in one evaluation.

| | **Custom LLM metric** | **Custom code metric** |
| :-: | :-: | :-: |
| Grades with | A judge model against a rubric | A deterministic Python check |
| Best for | Subjective criteria, judgement calls | Objective, repeatable conditions |
| Example | Scoring tone against a rubric | Confirming a tool returned a structured result |

> [!Tip]
> When a criterion has one correct answer you could verify in code, choose a custom code metric. Reserve the judge model for criteria that genuinely need judgment.

#### Define once, reuse everywhere

The point of the registry is reuse.

A metric you register once applies to both offline evaluations and online monitors, so you do not redefine criteria per run.

| | |
|:--|:--|
|![One registered metric feeds both offline evaluations and online monitors, so you define it once.](images/M4_L2_register-reuse.png)| One registered metric feeds both offline evaluations and online monitors, so you define it once.<br/><br/>Once a custom metric is in the registry, every evaluation and monitor can use it.|

To create a variant of an existing metric, use More options > Duplicate and edit the copy, rather than changing a metric that other runs may depend on.

## Run offline evaluations and analyze the results

This module shows how to score historical data in bulk, run an ad-hoc check on a single conversation, and read the results without being overwhelmed by data. By now you have eval cases, traces, and a set of metrics; this is where you turn them into scores and act on them. You work with the course's running example, the Google Cloud Support agent.

Offline evaluation scores data you already have. This lesson covers the two ways to run it: a bulk run that scores many traces or sessions, and an ad-hoc run that scores a single one.

#### Launch bulk evaluation

A bulk evaluation scores many captured traces or sessions at once, so you measure the agent's quality across a version or a time window rather than one response. It is a bulk run because you select many items at the wizard's filter step.

1. You start it with the `New Experiment` wizard on the `Evaluation page`. The wizard offers three data sources: Traces, Sessions, and Simulate sessions.
2. For data you already have, pick `Traces or Sessions`: a trace is one turn, a session is a whole conversation.
3. `Filter to what you want graded`, for example by Version or a time window, then select the IDs.
4. Give a `Cloud Storage URI` in the Output private data path field for the results.
5. The `four core metrics` are added by default, and you adjust them before you run.

![Pick Traces or Sessions, filter by version or time, then select the IDs to grade.](images/M1_L2_new-evaluation.png)

> [!Tip] 
> Choose the Sessions tab when the behavior you care about plays out across turns. The Traces tab grades a single turn.

#### Run an ad-hoc evaluation on a single trace or session

Some failures show up only across a whole conversation: a wrong assumption compounds over several turns while each response looks reasonable on its own. To grade one such conversation on demand, use the ad-hoc Evaluate action rather than a full bulk run.

1. You reach it from the agent's Traces tab.
2. Open Session view, which lists every captured conversation, select one, and on its detail panel open the Evaluation sub-tab, then click Evaluate.
3. The Agent Multi-turn Task Success metric is what catches conversation-level failures here: it scores whether the conversation reached its goal, so a problem that only emerges across turns shows up as a low session score.

![The Sessions tab lists captured conversations. Open one and use its Evaluation tab to grade the whole session on demand.](images/M5_L1_sessions-list.png)

### Read and triage results in the console

A bulk run can produce hundreds of scores, so you need a way to find the failures fast and explain them. This lesson shows how to read a finished run in the evaluation report, open a failing case for its verdicts, and backtrack a failing score to the exact turn.

#### Triage a run in the evaluation report

The evaluation report for a completed run opens with summary metrics, the aggregate scores across all eval cases, so the agent's weakest dimensions stand out before you read a single case.

From the summary you drill into the per-case results, the individual conversations behind the run-wide scores. This takes you from one number to the specific cases worth opening, so a large run stays manageable.

![Summary metrics first, then per-case results to find the cases to investigate.](images/M5_L2_evals-worksheet.png)

#### Open a failing case for verdicts and rationale

A score tells you a case failed. The per-case results tell you why. How a verdict reads depends on the metric type. An adaptive rubric metric generates a unique set of pass-or-fail rubrics per case, while a static rubric metric applies one fixed scoring scheme to every case.

* An adaptive rubric metric like Agent Multi-turn Task Success reports a passing rate over its auto-generated rubrics. Each rubric carries a Pass or Fail verdict and a natural-language rationale that explains the judge model's reasoning.
* A static rubric metric like Agent Hallucination or Safety returns a single 0-to-1 score plus an explanation.

From any failing row, you can open the trace and read the conversation in context.

![Per-rubric Pass or Fail verdicts and the judge’s rationale for a failing case.](images/M5_L2_result-details.png)

#### Trace a failure to its turn, and troubleshoot empty results

The trace holds the detailed record. You follow a failing score from the report into the trace, then backtrack the conversation to the root turn where the agent went wrong. This is the deepest level of triage: the report flags the case, the per-case results name the rubric, and the trace shows the turn.

When a run returns no scores at all, the common cause is missing telemetry, not the engine. Check whether the agent span carries its required attributes, such as `gen_ai.agent.name` and `gen_ai.conversation.id`, by opening the same trace in Cloud Trace.

![Drill from a failing score to its turn. If scores are missing, verify the span’s required attributes first.](images/M5_L2_trace-to-turn.png)

> [!Note]
> Before you re-run an evaluation that returned nothing, confirm the Cloud Storage output path is set and your environment is authenticated.

## Monitoring live agents and alerting on quality drift

Offline evaluation tells you how an agent version scores against a fixed suite. Production is different: user behavior shifts and data changes, so quality drifts even when the model is unchanged. This module shows how to score real production traffic on a schedule with online monitoring, view the results in the dashboard, and get paged when a score slips. You work with the course's running example, a Google Cloud Support agent now serving live users.

### Set up online monitors for live traffic

This lesson shows how to create an online monitor with filters and sampling, how to confirm it is scoring traffic when it returns nothing, and how to operate it over time.

#### Create an online monitor with filters and sampling

An online monitor runs a scheduled loop. It queries a sample of traces from Cloud Trace and Cloud Logging, evaluates them with your configured metrics, and reports the scores. So you catch quality drift as a falling score before it becomes a support escalation. You build one with the New monitor form on the Online monitors tab.

The form has three parts:

<div class="md-tabs">
  <input type="radio" name="online-monitors" id="tab-online-monitors-1" checked>
  <label for="tab-online-monitors-1">In Filter</label>
  <input type="radio" name="online-monitors" id="tab-online-monitors-2">
  <label for="tab-online-monitors-2">In Metrics</label>
  <input type="radio" name="online-monitors" id="tab-online-monitors-3">
  <label for="tab-online-monitors-3">In Sampling</label>
  <div class="tab-panel">  

In Filter, choose the Agent engine to monitor (the console's name for your deployed Agent Runtime), then either score All traces or set Filter criteria such as Duration > 2 or token usage. The Initial Inspection timeframe previews which production traces the filter would match before you commit.

![Funnel](images/funnel.png)

  </div>
  <div class="tab-panel">  

In Metrics, add the metrics to track, such as Safety or Agent Multi-turn Task Success.

![Checklists](images/checklists.png)

  </div>
  <div class="tab-panel">  

In Sampling, set a Sampling percentage and a Max samples per run cap to control how much traffic gets scored.

![Web Traffic](images/web_traffic.png)

  </div>
</div>

![The New monitor form, with Filter criteria](images/M6_L1_create-monitor.png)

> [!Warning]
> A monitor runs as an OnlineEvaluator resource under the project service account, and anyone who can create one can attach it to any agent in the project. Restrict monitor creation to authorized admins.

> [!Tip] 
> Sampling percentage is your primary cost control. Scoring every trace is expensive, so score a fraction and cap it with Max samples per run.

#### Verify and troubleshoot an empty monitor

A monitor with no scores usually means a filter or telemetry gap, so confirm it is working before you trust an empty dashboard. Three checks isolate the cause.

<div class="md-tabs">
  <input type="radio" name="verify-monitor" id="tab-verify-monitor-1" checked>
  <label for="tab-verify-monitor-1">Verify Telemetry</label>
  <input type="radio" name="verify-monitor" id="tab-verify-monitor-2">
  <label for="tab-verify-monitor-2">Re-check The Filter</label>
  <input type="radio" name="verify-monitor" id="tab-verify-monitor-3">
  <label for="tab-verify-monitor-3">Read the Diagnostic Logs</label>
  <div class="tab-panel">  

First, verify telemetry. Live traces must carry the `gen_ai` attributes Gemini platform reads: the invoke agent span's` gen_ai.agent.name` and `gen_ai.conversation.id`, and the inference event's `gen_ai.input.messages` and `gen_ai.output.messages`.

Module 2 covers the full contract. Confirm they are present by opening a live trace in Cloud Trace.

  </div>
  <div class="tab-panel">  

Second, re-check the filter with Initial Inspection to confirm it matches recent production traffic.

An empty monitor is most often a filter that is too narrow.

  </div>
  <div class="tab-panel">  

Third, read the diagnostic logs. A monitor writes errors to Cloud Logging. In Logs Explorer, filter to the `OnlineEvaluator` resource and set the severity to Error.

Narrow to one monitor with `resource.labels.online_evaluator`, or scope to a trace or agent with `labels.trace` or `labels.reasoning_engine_id`.

Each error entry carries an `error.type` and an `error.message` that name the cause, such as a metric with a misconfigured score range.

  </div>
</div>

![An online monitor’s error logs in Logs Explorer: error.type and error.message name the failure](images/M6_L1_monitor-logs.png)

####  Manage a running monitor

A monitor is a long-lived resource you operate over time, not a one-shot run, so the Online monitors list gives you controls through More options on each row.

**Pause and resume**

The Pause option temporarily stops a monitor without losing its configuration, making it ideal during incidents. Resume reactivates the monitor, restoring its functionality seamlessly.

**Duplicate monitors**

Duplicate creates a similar monitor with pre-filled settings, useful when deploying a new agent version. Ensure to check the cloned filter to avoid carrying over any undesired configurations.

**Create alerting policies**

The Create alerting policy option allows you to link a quality alert to the monitor, enhancing its functionality by providing timely notifications.

**View sampled traces**

In the Sampled traces column, the View traces option directs you to the monitor's filtered traffic in the Traces tab. Here, you can analyze the exact conversations associated with low scores.

![Managing a running monitor with the More options menu and the View traces link.](images/M6_L1_manage-monitor.png)

![Where View traces lands. The monitor’s sampled traffic appears in the Traces tab, each trace scored on its evaluation metrics.](images/M6_L1_view-traces.png)

### Read production quality in the dashboard and per trace

A running monitor writes scores, but scores only help once you can see the trend and drop into the conversation behind a dip. This lesson shows how to read aggregate quality over time across your monitors, then open a single trace to read its score and the judge's rationale.

#### Track scores over time in the evaluation dashboard

The evaluation dashboard plots quality as a time series, so you spot a slow decline before users complain. You find it under a deployed agent's Dashboard tab, in the Evaluation subsection. It charts each configured metric across your monitors over the timeframe you pick, such as response quality, safety, hallucination, and tool use quality.

<span style="font-size: 1.25em;">The signal to read is a dip in a metric line: <span style="color: cornflowerblue;">it points you at a change or a period</span> that introduced the drop.</span>

When no monitor is active, the subsection shows a zero state that flags the coverage gap and prompts you to start monitoring.

![The Dashboard Evaluation subsection charts each metric over time, one line per online monitor.](images/M6_L2_scores-over-time.png)

#### Inspect evaluation results for a single trace

|||
|:--|:--|
|![Chart](images/chart-decline.png)|When a trend line dips, you drop from the aggregate view to one conversation to see the score and the judge’s rationale behind it. You read this on the Evaluation tab of the trace detail panel, opened from a session or trace in the agent’s Traces tab.|

The tab shows the per-metric scores and the rationale for that specific conversation. There you confirm whether a low dashboard score reflects a real behavior problem or noise. The rationale names the turn behind the score, so you tie a drifting metric to the failing interaction. This is the same per-trace [evaluation results](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/view-results) view you use after offline runs.

![Reading per-metric scores and the judge’s rationale for one production conversation.](images/M6_L2_per-trace-eval.png)

### Alert on quality drift

A trend chart only helps if someone’s looking at it, so you turn a drifting score into an automatic alert. In this lesson, you’ll learn how to create a quality alert, and how to wire one to a notification channel.

#### Choose how you create a quality alert

[Quality alerts](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/quality-alerts) offer three paths to create one, and the right one depends on whether you want broad guardrails, targeted control, or version-controlled policy.

* **Broad Coverage:** For broad coverage, open the Deployments dashboard's Evaluation subsection and use Recommended Alerts to enable Online Monitor - Low evaluation score across all active monitors.
* **Targeted Control:** For targeted control, open a single monitor's More options > Create alerting policy, which offers one template per metric on that monitor.
* **Version-controlled Policy:** For version-controlled policy, define the alert as code with the gcloud CLI or the Cloud Monitoring API.

|||
|:--|:--|
|![Data Pattern](images/data-new-pattern.png)| A common pattern is to start with Recommended Alerts for a baseline, then add a per-monitor policy on the task-success metric where you need tighter control.|

### Configure an alert that fires on real drift

You wire an alert by picking an alerting-policy template, from either the Recommended Alerts modal or a per-monitor Create alerting policy flow, then attaching Notification Channels so it reaches Slack, email, or Pub/Sub. 

If you leave Use notification channels unchecked, the policy still records incidents you can review on the Monitoring > Alerting page, but it pages no one. Each incident carries the originating monitor's labels, so you can trace an alert back to the conversations that caused the drift and read them in the per-trace view.

![Selecting per-metric alerting policy templates and attaching a notification channel.](images/M6_L3_configure-alert.png)

![Once created, the policy appears under Cloud Monitoring > Alerting, where you can enable, disable, or edit it.](images/M6_L3_alert-policy-created.png)

Together, these pieces make production quality observable. A monitor scores live traffic, the dashboard and per-trace views show where quality moves, and an alerting policy pages you when a score drifts. What this module does not cover is what to do once an alert fires.

That is the next Module, where you cluster the failures behind a drop, backtrack them to the turn that caused them, and close the loop with a verified fix.

## Diagnose, optimize, and close the Quality Flywheel

This module shows how to turn a set of failing eval cases into a verified fix, and how every feature from the course assembles into the Quality Flywheel. 

By now you have generated cases, defined metrics, run evaluations, and monitored production, so you have collected failures. What you do not yet have is a way to find the pattern behind them and act on it. The last lesson assembles the reference architecture so you can plan one flywheel lap on your own agent.

### Cluster and triage failures with Automatic Loss Analysis

Automatic Loss Analysis analyzes the pass or fail signals from rubric-based metrics, classifies failures into predefined loss patterns, and groups them into semantic clusters. This tells you not just that the agent failed, but shows how many types of issues there are and which ones are more frequent.
||
|:--|
|<center><image src="images/cluster.png" width="50" height="50"/></center>|
| A cluster is the unit you act on: each one is a recurring way the agent fails, so you fix a root cause once instead of triaging individual issues one at a time.|

You do not run this as a separate step in the console. Automatic Loss Analysis runs as part of the evaluation, and you read its output in the Failure Clusters section of a completed run's report.

Each cluster carries a category, a loss pattern, example scenarios, and a rationale for why the grouped cases failed. Clusters appear only when the run detects a recurring pattern, so a clean run shows none. From the SDK, you can also generate them on demand with `client.evals.generate_loss_clusters`, where they are called loss clusters.

![The Failure Clusters section groups failures semantically and labels each with a category and loss pattern.](images/M7_L1_failure-clusters.png)

> [!Note]
> Start from a cluster's category. It already classifies the failure, for example as an Instruction Following or Tool Calling issue, before you open a single case.

#### Backtrack a cluster to the failing turn

A cluster tells you what kind of failure happened; you still have to find where it happened.

1. Move from the summary metrics, through the per-case results, into the trace.
2. Start at the summary to find the lowest-scoring metric.
3. Drill into the per-case results to open a failing eval case.
4. Read its rubric Pass or Fail verdicts and the natural-language rationales beside the trace.

Each failing case keeps its category, so the classification follows you from the cluster down to the individual case. The trace then shows the full conversation and the exact sequence of model inputs, tool calls, and responses, which is where you backtrack to the root turn.

![Failing Cases](images/M7_L1_result-details.png)

> [!Tip] 
> Start from the lowest-scoring summary metric, not the largest cluster. The weakest metric usually points at the cluster worth fixing first.

### Optimize the agent and verify the fix

In this lesson, you’ll learn where optimization runs on the platform, what it actually changes, and how to prove a fix worked. Once you’ve localized a root cause, you close the loop by refining the agent and grading performance of the new version.

#### Run optimization to refine the agent

|||
|:--|:--|
|![Cloud Observability Tools](images/Cloud-observability-tools.png)|Optimization is the fix stage of the loop. The optimization techniques themselves are a broad topic, covered in previous training courses, so this lesson doesn’t re-teach them. Here you apply them. You take the root cause you found in the clusters and apply an optimization(opens in a new tab).<br/><br/>This typically refines the agent’s system instructions, not its model weights. Then you re-run the same evaluation to confirm it worked. Because the change is to instructions, one targeted refinement can resolve a whole cluster of related failures.|

Optimization has no console launch page. It runs through the SDK and ADK tooling, and the optimizer iteratively refines the agent against your test suite. The console role is limited to identifying the inputs. You open the failing run, and its metrics and test cases are what the optimizer improves against.

> [!Warning]
>
> Optimization runs from the SDK and ADK tooling, not a console page. Don’t look for a launch button in the evaluation report. Seed the run from there and launch it programmatically.

#### Verify the fix by re-running the same evaluation

|||
|:--|:--|
|![Monitoring](images/monitoring-1.png)|A fix isn’t finished when you change the agent. It’s finished when a re-run confirms it. You verify by re-running the same [offline evaluation](https://docs.cloud.google.com/gemini-enterprise-agent-platform/optimize/evaluation/evaluate-offline) and issue clustering over the seeded suite. Then you compare before and after. You reopen the report and confirm the targeted issue cluster shrinks or disappears while the task-success metric rises.|

Run the optimized agent against the same suite, not a fresh one, so before-and-after scores are directly comparable. Track all metrics together. A fix can lift one score while it quietly degrades another, and a single re-run on the shared suite is what makes that trade-off visible.

Improvement is not guaranteed on every Quality Flywheel Lap. This evaluate-and-optimize loop is a form of hill climbing, so a refinement can overfit your eval set or stall at a local peak. Treat each lap as a hypothesis the re-run has to confirm, and rely on the held suite to catch a change that looks better but isn’t. The dedicated hill climbing course covers these dynamics in depth.

![One Quality Flywheel Lap. Run an evaluation, identify the failure clusters, optimize, re-run the same evaluation, and verify the improvement. Repeat until the scores hold.](images/M7_L2_fix-verify.png)

> [!Tip] 
> Re-use the exact suite that seeded optimization for the verification run. A different suite makes the before-and-after comparison meaningless.

### Assemble the reference architecture and plan a Quality Flywheel Lap

This lesson brings the course together. Each feature you used is one stage of the Quality Flywheel. You walk the end-to-end Gemini platform reference architecture, map each stage to the tool you used earlier, and see what makes the chain a flywheel rather than a one-way pipeline. Then you plan one lap on your own agent.

#### Assemble the reference architecture and see how the loop closes

The reference architecture chains every feature from this course into one closed loop. You instrument the agent and capture telemetry, generate cases with scenario generation and the User Simulator, define metrics in the Metric Registry, and run offline evaluations. You then monitor live traffic and alert on drift, cluster failures with Automatic Loss Analysis, and optimize.

What makes this a flywheel rather than a one-way pipeline is the feedback loop: the optimized agent version is added to the Agent Registry and submitted to the next evaluation. Build-time ADK evaluation sits alongside this managed loop: it runs on your machine before deployment, then deploys an agent into this architecture.

![The reference architecture as a flywheel. Each stage is a Gemini platform feature.](images/M7_L3_reference-architectu.png)

#### Plan one Quality Flywheel Lap for your own agent

|||
|:--|:--|
|![Quality Flywheel](images/quality-flywheel.png)|A reference architecture pays off only when you run it on a real agent. To plan one lap, map each stage to your own agent: which telemetry you capture, how you generate or collect cases, which metrics you register, how you run the evaluation, where you monitor, and how you cluster and optimize. Decide what "good enough" looks like before you start, so you know when to stop. The loop returns to evaluation, so the verification re-run that confirms your fix belongs to the same lap.|

## Evaluate ADK agents at build time

This module shows how to evaluate an agent during development with the Agent Development Kit (ADK), Google's open-source, code-first framework for building agents, before it ever deploys. Modules 1 through 7 cover the managed side of the Quality Flywheel. ADK ships its own evaluation framework that runs on your machine and in your CI/CD pipeline, so you catch regressions as you code. Because ADK is code-first, you work in code, the CLI, and the local ADK Web UI rather than the console Evaluation page.

This module focuses on the build-time eval capabilities and the local adk web UI; the runnable steps live in the companion lab. You author expected-behavior datasets and check the agent's tool trajectory and response against them, working with the Google Cloud Support agent as a local ADK agent. The two layers connect: a build-time agent later deploys to Agent Runtime and graduates to the same managed evaluation you saw in Modules 5 and 7.

### Author ADK eval datasets

In this lesson, you’ll learn how to capture an agent’s expected behavior as data. You’ll meet test files for fast local checks and evalsets for multi-turn coverage. You’ll also author either one from a real agent session.

#### Test files versus evalsets

ADK stores expected behavior in two file types. They differ in how often you run them.

1. **A Test File:** A **test file** (`*.test.json`) holds a single session and runs as fast as local unit test with no billing, so you use it in the inner development loop.
2. **An evalset:** An **evalset** (`*.evalset.json`) holds multiple longer multi-turn sessions for integration testing. It runs against the managed [Gen AI evaluation service](https://docs.cloud.google.com/gemini-enterprise-agent-platform/models/evaluation-overview), so you use it for broader coverage rather than every committed change.

![Test files are local and fast. Evalsets cover multi-turn sessions and use the Gen AI evaluation service.](images/M8_L1_test-vs-evalset.png)

#### The shared eval-case schema

Both formats share one Pydantic data model. Once you understand its fields, you can edit a case precisely and change the exact part that controls the behavior you’re testing. An eval set holds eval_cases.

* Each EvalCase (eval_id) holds a conversation of one or more Invocations (turns).
* Each invocation pairs the user_content (the query) with the final_response (the reference answer) and an intermediate_data block whose tool_uses capture the expected tool trajectory.

```json
"invocation_id": "inv-1",
"user_content": {"role": "user", "parts": [{"text": "My VM won't start."}]},
"final_response": {"role": "model", "parts": [{"text": "I've opened a ticket and escalated to compute support."}]},
"intermediate_data": {"tool_uses": [{"name": "check_status", "args": {"resource": "vm-01"}}]}
```

![One invocation pairs the query and reference answer with the expected tool trajectory.](images/M8_L1_eval-data-model.png)

> [!Note]
> These eval-case examples are indicative. The companion lab walks through authoring test files and evalsets in full.

#### Author an eval set in the ADK web UI

You rarely hand-write these files. The fastest way to author one is to capture a real session. Run `adk web` against your agents folder, interact with the agent until it does the right thing, then save that session as an eval case.

```bash
adk web <your-agents-dir>
```

In the web UI, open the `Eval` tab, create or select an eval set, and click `Add current session` to turn the conversation you just had into an eval case. From there you can edit the saved case to tighten the reference answer or the expected tool trajectory.

![Capture a working session in the Eval tab, then save it as an eval case. Here a support conversation becomes the case VM_instance_wont_start.](images/M8_L1_adk-web-eval.png)

### Run evals and read the criteria

In this lesson, you’ll learn the three ways to run an ADK eval, the two local reference metrics that decide pass or fail, and how thresholds are set in a config file.

#### Three ways to run an eval

The same eval data runs from three entry points, each suited to a different situation.

1. The adk web UI is for interactive debugging.
2. The adk eval CLI is for scripted and CI runs.
3. The pytest entry point folds evaluation into your test suite.

```bash
adk eval path/to/support_agent path/to/support.evalset.json --config_file_path=test_config.json
```

```python
from google.adk.evaluation.agent_evaluator import AgentEvaluator

await AgentEvaluator.evaluate(
    agent_module="support_agent",
    eval_dataset_file_path_or_dir="tests/support.test.json",
)
```

> [!Note]
> These commands and the config in this lesson are indicative. The companion lab runs ADK evals step by step.

![The web UI, the CLI, and pytest all drive the same eval engine and the same criteria.](images/M8_L2_run-surfaces.png)

![A completed run reports pass or fail per case, with each metric’s score shown against its threshold. The 0.70 Response Match threshold shown here was set for this run. The default is 0.8.](images/M8_L2_eval-results.png)

#### The two local reference metrics

Two metrics run entirely on your machine with no billing, so the inner loop stays fast. Together they answer “did the agent take the right steps and say roughly the right thing.”

**`tool_trajectory_avg_score`**

Grades the steps. It compares the agent’s actual tool calls against the case’s expected tool_uses one step at a time. It matches each call’s tool name and arguments, an exact match by default. It returns 1.0 when every step matches and 0.0 on a mismatch.

**`response_match_score`**

Grades the answer. It compares the agent’s final response to the reference answer with ROUGE-1, the overlap of single words (unigrams) between the two. It returns a score from 0 to 1.

![The Compare view puts expected against actual, the tool trajectory and the final response side by side. That is exactly what the two reference metrics score.](images/M8_L2_eval-compare.png)

> [!Tip] 
> Both reference metrics ship with defaults, so a run with no config still grades them. tool_trajectory_avg_score defaults to an EXACT match at threshold 1.0, and response_match_score defaults to 0.8. Every other metric’s threshold is something you set explicitly. Don’t assume one exists.

#### Set thresholds in `test_config.json`

A `test_config.json` file maps each metric to a pass threshold, so you decide how strict the run is. The simple form takes a number. The extended form lets you relax the tool-trajectory check from an exact match to an ordered or any-order match.

```json
{
  "criteria": {
    "tool_trajectory_avg_score": {"threshold": 1.0, "match_type": "IN_ORDER"},
    "response_match_score": 0.8
  }
}
```

Valid match_type values are EXACT, IN_ORDER, and ANY_ORDER. Because model output varies between runs, `AgentEvaluator.evaluate()` also accepts num_runs to repeat each case and average the result. That keeps a nondeterministic agent from failing on a single unlucky run.

![The adk web run dialog sets the same thresholds interactively. The Tool Trajectory and Response Match sliders mirror the test_config.json criteria, with the judge and multi-turn metrics from the next lesson listed alongside.](images/M8_L2_eval-metrics.png)

### LLM-judge metrics and the bridge to managed eval

In this lesson, you’ll learn how to grade semantics and safety with LLM-judge metrics, and how a build-time ADK agent graduates to the managed evaluation from Modules 5 and 7.

#### Grade meaning with LLM-judge metrics

The reference metrics check the exact tool calls and wording. LLM-judge metrics (opens in a new tab)check whether the answer means the right thing. A judge model scores semantic quality, rubric adherence, hallucination, and safety, and a separate family grades whole multi-turn conversations.

| Family | Metrics | Where it runs |
| :--- | :--- | :--- |
| Reference | `tool_trajectory_avg_score`, `response_match_score` | On your machine (free) |
| LLM-judge | `final_response_match_v2`, `rubric_based_final_response_quality_v1`, `rubric_based_tool_use_quality_v1`, `hallucinations_v1` | On your machine, calling a judge model |
| Multi-turn and safety | `multi_turn_task_success_v1`, `multi_turn_trajectory_quality_v1`, `multi_turn_tool_use_quality_v1`, `safety_v1` | Gen AI evaluation service |

You configure a judge metric with judge_model_options. It names the judge model and how many samples it averages.

```json
{
  "criteria": {
    "final_response_match_v2": {
      "threshold": 0.8,
      "judge_model_options": {"judge_model": "gemini-flash-latest", "num_samples": 5}
    }
  }
}
```

> [!Note] 
> This judge-metric configuration is indicative. The companion lab covers setting up and running LLM-judge metrics in full.

#### Bridge to managed evaluation

Build-time evaluation and the managed platform work together as one Quality Flywheel. Once the agent passes locally, you deploy it to [Agent Runtime](https://docs.cloud.google.com/gemini-enterprise-agent-platform/agents/quickstart-adk) and evaluate it through the managed client.evals API from Modules 5 and 7. That covers scenario generation, the User Simulator, rubric metrics, online monitors, and issue clustering.

![The same agent passes build-time checks, then graduates to managed evaluation on the platform.](images/M8_L3_build-to-managed.png)

This bridge closes the loop the whole course has been building. You got oriented (Module 1), instrumented the agent (Module 2), generated eval cases (Module 3), defined metrics (Module 4), ran offline evaluations (Module 5), monitored production and alerted on drift (Module 6), and diagnosed, optimized, and verified fixes (Module 7). This module added the build-time half. It catches regressions in ADK before you deploy. Together they form one continuous Quality Flywheel, from a developer’s machine to live production. You now have the map and the tools to run that loop on your own agent.



