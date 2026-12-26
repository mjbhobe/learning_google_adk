<link rel="stylesheet" href="./tabs.css">

# << WIP >> Evaluate Generative and Agentic Systems 

Deploying reliable generative and agentic systems requires moving beyond traditional 
software testing and subjective assessments. Because these probabilistic systems introduce 
unique failure modes, technical teams need structured frameworks to measure quality, 
enforce guardrails, and tie model behavior directly to business outcomes. This lesson 
gives engineers and architects practical tools to design, execute, and scale rigorous 
evaluation pipelines. You will master the full evaluation hierarchy, from fast 
deterministic checks to calibrated Large Language Model (LLM) autoraters and 
human-in-the-loop workflows. Learn how to simulate high-fidelity test datasets, trace 
multi-turn agent trajectories, and establish reliable consistency metrics across runs. By 
the end of this lesson, you will be prepared to translate organizational Key Performance 
Indicators (KPIs) into actionable technical benchmarks, calibrate objective rubrics, and 
maintain a continuous quality flywheel from initial offline experiments through live 
production monitoring. 

## Foundations of generative AI evaluation

Custom evaluation strategies are essential when you're working with generative and agentic 
systems. Because these models are probabilistic, standard tests and generic public 
benchmarks won't give you the full picture. If you want to build dependable systems that 
deliver real value for your organization, you need an evaluation-driven strategy tailored 
to your specific use case. 

In this module, you'll explore the main hurdles of evaluating generative artificial 
intelligence (AI) and agentic systems, including unpredictability and the "oracle 
problem," where verifying the right answer isn't always straightforward. You'll see how 
tailored evaluations protect against business risk and keep you from relying on static 
benchmarks. Finally, you'll walk through a six-stage lifecycle that guides your system all 
the way from initial goals to live telemetry monitoring. 

### Making the case for custom evaluation

Generative artificial intelligence (AI) models are probabilistic, so traditional software 
testing just isn't enough. Standard tests often miss nuanced issues like hallucinations, 
sycophancy, and instruction drift. With a custom evaluation plan, you can catch these 
behaviors early and make sure your system delivers on your organization's goals. 

To get there, you need tailored evaluations rather than static public benchmarks—helping 
you avoid the unpredictable performance swings known as the "ragged edge." 

#### The generative AI uncertainty challenge

In traditional software development, you write code to produce predictable, deterministic 
outputs. A specific input always yields the exact same output. Generative AI breaks this 
model. Because generative AI models are probabilistic, they are inherently 
non-deterministic. The same prompt can produce different responses each time you run it.

This uncertainty introduces three core challenges when you evaluate generative AI systems:

1. **Stochasticity or non-determinism:** You can't rely on simple string matching to 
verify responses. Instead of expecting single static values, you need flexible definitions 
of correctness that account for natural variations in phrasing.
2. **Capability variability:** Model performance is inconsistent. A model might handle 
highly complex logic perfectly, yet fail on a seemingly simple task (sometimes called 
_"jagged edge"_ or _"ragged edge"_ or _"jagged frontier"_.)
3. **The oracle problem:** For generative tasks like summarizing a document or writing an 
email, there is no single "correct" answer. Because there isn't one ground-truth output, 
writing rigid programmatic checks becomes resource-intensive and often impossible.

These challenges appear as distinct failure modes in applications using generative AI 
models:

<div class="md-tabs">
  <input type="radio" name="platform-capabilities" id="tab-platform-capabilities-1" 
checked>
  <label for="tab-platform-capabilities-1">Hallucinations</label>
  <input type="radio" name="platform-capabilities" id="tab-platform-capabilities-2">
  <label for="tab-plat-capab-2">Sycophancy</label>
  <input type="radio" name="platform-capabilities" id="tab-platform-capabilities-3">
  <label for="tab-platform-capabilities-3">Instruction Drift</label>
  <div class="tab-panel">  
    <p>The model generates factually incorrect but highly plausible assertions.</p>
  </div>
  <div class="tab-panel">
    <p>The model agrees with your incorrect premises or biases to be "helpful," 
prioritizing compliance over correctness.</p>
  </div>
  <div class="tab-panel">
    <p>The model fails to follow constraints over long conversations, gradually deviating 
from your original instructions.</p>
  </div>
</div>

**Evaluation is how you ultimately mitigate these issues.**

Developers engage in prompt engineering, model changes, rearchitecture, and other 
technical fixes to mitigate these issues.

Without quantitative evaluation, you're essentially flying blind. You have no systematic 
way to measure whether your fixes, prompt tweaks, or guardrails are actually improving the 
system or quietly breaking something else.

#### Evaluation as risk management 

Organizations adopt generative AI to hit specific targets. 

However, launching probabilistic models without solid evaluation invites major business 
risks. If a generative system or agent underperforms, your team risks missing key 
performance indicators (KPIs). That shortfall quickly turns a promising AI initiative into 
a costly, failed investment.

Beyond missed KPIs, unmeasured systems can cause:
* **Reputation Damage:** Embarassing model outputs can damage customer trust.
* **Legal Liability:** Outputs can accidentally violate compliance standards or laws.

To build support for the time and cost of evaluation, frame it around mitigating risks. 
For example, if your team is deploying a customer support chatbot, a key KPI might be 
customer satisfaction.

If the AI frustrates users, satisfaction drops. Therefore, you must evaluate the chatbot 
to ensure it maintains or increases customer satisfaction levels.

Evaluation is the process of de-risking. You should anchor your evaluation investments 
directly to the severity of the risks involved.

* **High-risk systems:** These include financial or medical advice tools, that require 
evaluation that covers function, safety, and compliance. 
* **Low-risk systems:** These include internal brainstorming tools, which require far less 
evaluation.

#### The public benchmark trap 

When a new model launches, it is usually accompanied by a wave of public benchmarks. These 
scores show relative progress in model capabilities. However, you cannot substitute public 
model benchmarks for custom system evaluations.

Public benchmarks are often not applicable to systems you build for several reasons:

* **Data contamination:** The benchmarks are frequently leaked into the models' training 
data, inflating their performance scores. One experiment changed only the numbers in a 
math benchmark. Even though the core task remained identical, the models' performance 
scores dropped significantly.
* **Toy workloads:** Many benchmarks test academic puzzles or multiple-choice questions 
that fail to represent real-world tasks. The datasets required for realistic testing are 
often proprietary and unavailable. Benchmarks purporting to measure real-world tasks often 
fall short when scrutinized against real-world expectations.
* **Ambiguous metrics:** It is often unclear what a public benchmark is measuring, making 
the score difficult to translate into organizational value.

#### Model benchmarks are primarily marketing tools.

Evaluate the model on your specific needs. _A model that scores 99% on a math benchmark 
will not automatically translate to a high-performing customer support agent for your 
specific company_. You must evaluate the model on your specific needs.

**The ragged edge of model capabilities** 

As generative models improve, their capabilities do not scale uniformly. This behavior is 
called the _"ragged edge"_. Getting better at one task does not guarantee a model will get 
better at other closely related tasks.

The first generation of useful coding agents is a great example of this phenomenon. 
Generative AI models got good at producing code that passed a test case far more quickly 
than they got good at producing code that was highly readable or easy to maintain.

So while "code function" represents one capability generative AI models have come to excel 
at, "code quality" represents a different but closely related capability that has lagged 
behind.

### Exploring evaluation-driven development

In this lesson, you'll learn how the development lifecycle of generative and agentic 
systems is driven by evaluation.

Building generative and agentic systems requires moving away from traditional pass-fail 
testing because model outputs are probabilistic. Instead, an iterative, evaluation-driven 
development lifecycle guides your progress.

In this lesson, you'll trace the six stages of development, from setting initial goals to 
monitoring production, using an e-commerce chatbot walkthrough.

Finally, you'll see how evaluation evolves as your application grows. You'll track the 
shift from early qualitative "vibe checks" to system-level offline simulations and online 
telemetry. Along the way, you'll learn how real-world failure logs feed back into offline 
golden datasets for continuous optimization.

#### Evaluation as the engine of the gen AI development lifecycle 

Traditional software development is deterministic. You write code, compile it, and run 
unit tests with binary assertions. The code either works or it does not. Testing is a 
validation gate that you run after the code is written.

Building generative and agentic systems is fundamentally different because models are 
probabilistic. The exact same prompt can yield different outputs on back-to-back runs. 
Because of this uncertainty, traditional binary tests fall short. Relying on them leads to 
random test failures or missed regressions.

Instead, developing generative and agentic systems requires an iterative loop driven by 
quantitative measurement. Evaluation is never just a final checkpoint. It serves as the 
engine powering every phase of design and optimization.

The development lifecycle for generative and agentic systems consists of six distinct 
stages. Let's explore these now.

**1. Organizational goals**

Define and/or identify the organizational priorities and goals that your generative or 
agentic system will help achieve. What value should the system deliver to the organization 
and the organization's customers?

**2. Map KPIs to model metrics agent capabilities**

Translate high-level organizational goals into measurable evaluation metrics you can 
collect from your generative or agentic system. Early on, it's more important to determine 
what you can measure rather than determining the exact target values for these metrics.

**3. Design and build**

Select foundation models, construct prompts, build agents, design the system architecture, 
and perform initial vibe checks.

**4. Evaluate**

Run evaluations on your system to establish a baseline quality score.

**5. Optimize and hill climb**

Adjust prompts, change models, modify agents, tune parameters, modify the system 
architecture, systematically measuring improvements against previous changes.

**6. Deploy and monitor**

Release the system to production and track real-world performance, user feedback, and 
capability drift.

#### Walk-through: A lifecycle in action 

To experience how this lifecycle works in practice, follow a project team building a 
customer support chatbot for an e-commerce platform. The chatbot handles return and refund 
requests.

<div class="md-tabs">
  <input type="radio" name="lifecycle-in-action" id="tab-lifecycle-in-action-1" checked>
  <label for="tab-lifecycle-in-action-1">Organizational Goals</label>
  <input type="radio" name="lifecycle-in-action" id="tab-lifecycle-in-action-2">
  <label for="tab-lifecycle-in-action-2">Map KPIs to Agent Capabilities</label>
  <input type="radio" name="lifecycle-in-action" id="tab-lifecycle-in-action-3">
  <label for="tab-lifecycle-in-action-3">Design and Rebuild</label>
  <input type="radio" name="lifecycle-in-action" id="tab-lifecycle-in-action-4">
  <label for="tab-lifecycle-in-action-4">Evaluate</label>
  <input type="radio" name="lifecycle-in-action" id="tab-lifecycle-in-action-5">
  <label for="tab-lifecycle-in-action-5">Optimize and hill climb</label>
  <input type="radio" name="lifecycle-in-action" id="tab-lifecycle-in-action-6">
  <label for="tab-lifecycle-in-action-6">Deploy and Monitor</label>
  <div class="tab-panel">  

The team begins by identifying an **organizational priority** to process refunds faster, 
along with a key performance indicator (KPI) for the support team on high customer 
satisfaction survey scores.

This leads them to define a KPI for the e-commerce team: **Auto-resolve 30% of return 
requests within 2 hours while keeping customer satisfaction above 4.5/5**. Notice that 
this is an organizational goal, not a model metric.

  </div>
  <div class="tab-panel">  

Next, the team **maps this organizational KPI to technical agent characteristics of a 
generative or agentic system** that they can measure and hill climb.

They decide that to auto-resolve refunds and returns safely and maintain satisfaction, the 
model must achieve:

* **High classification** accuracy for return requests.
* **Low errors** when calculating refund amounts.
* **Quick escalation to a human support agent** for questions the chatbot cannot answer.
* **Pleasant chatbot interactions** for users.

  </div>
  <div class="tab-panel">  

The team chooses a base model and drafts an initial prompt, doing `"vibe"` checks on the 
chatbot quality. The outputs reveal major issues with determining if a product is eligible 
for return along with how much to refund customers.

The team then pivots to an `agentic architecture` to separate the refund and return flows 
into multiple subagents. `Vibe testing` suggests the system is improving, but because of 
the cost of the errors and the risk to customer satisfaction, the team decides that a 
`fully automated chatbot is too risky` for initial launch.

They do `additional experiments`, and further vibe testing leads the team to believe they 
can reliably identify when a refund or return request is made by a customer.

They `redesign the system architecture` from fully automated into a `partially 
human-in-the-loop` system, where the chatbot gathers information for the return or refund 
request, but everything is surfaced to a `human support rep for confirmation` and possible 
intervention before a refund is issued or a return accepted.

  </div>
  <div class="tab-panel">  

The team gathers `"golden"` historical data of refunds and returns from the human chat 
support agents, to help identify edge cases and different scenarios to test the chatbot. 
This data helps the team build a `data simulator`, which they continually monitor against 
manual and automated checks for correctness.

The team also builds a `rubric` (a structured task to evaluate open-ended outputs) on 
chatbot helpfulness and validates the rubric with human annotators before scaling up usage 
of the rubric with `autoraters` (an automated system, typically a foundation model itself, 
used to evaluate, score, or critique the outputs of another generative AI application).

This leads the team to discover that some `impolite customer behavior and strange 
requests` cause the chatbot to go off the rails. The team returns to the `Design and 
build` stage to incorporate more guardrails to handle these cases.

The team develops a `formal pre-launch evaluation plan to measure the chatbot's 
performance`, to make sure the organizational KPIs are going to be met:

* **Simulation:** Details on how simulated evaluation data will be generated, how 
relevancy will be ensured, and how humans will partially review the simulated data to 
ensure quality.
* **Helpfulness autorater:** A rubric of chatbot helpfulness, used by autoraters, 
validated by humans. Thresholds for helpfulness rubric scores must be met before launch.
* **Refund and return correctness:** An annotation workflow (primarily LLM-based, with 
some human oversight) of random simulated chats to check for correct return and refund 
determinations and calculations, with thresholds for return determination precision and 
recall and refund calculation mean average error that must be met before launch.
* **Chatbot-to-human handoff:** An annotation workflow (primarily LLM-based, with some 
human oversight) of random simulated chats to measure precision and recall of 
human-chatbot handoffs, with thresholds to be met before launch.
* **Guardrails, regressions, and edge cases:** A manually created test set to check the 
function of specific guardrails, other edge cases, and regressions the team has noticed in 
the past, with a pass rate of 100% required prior to launch.
* **Customer satisfaction:** A plan to perform an A/B test on a cohort of customers to 
look for drift in customer satisfaction surveys.

  </div>
  <div class="tab-panel">  

With their pre-launch evaluation plan established, the team runs their first full 
`baseline test on simulated data`.

The results reveal that while refund and return functionality is adequate, guardrails are 
respected, and the chatbot is helpful enough, the `chatbot fails to meet the pre-launch 
required thresholds for return request classification accuracy and handoff precision` (it 
often fails to escalate complex requests or escalates too slowly).

To optimize performance, the team `adjusts the instructions for the routing agent and 
refines the escalation triggers in the prompt`. After making these changes, they `run the 
evaluation suite again`. The new scores show a significant `positive delta`.

The team runs an `A/B test`, and finds that the customer satisfaction surveys are lower 
than expected. They analyze the chat logs and return to their `helpfulness rubric`, doing 
additional rounds of rubric development with `human agreement testing`. They also test the 
rubric to make sure the `autorater` applies it consistently.

This lets them `hillclimb their system instructions` effectively, and a subsequent A/B 
test shows that customer satisfaction is now close to their `target KPI`, and they decide 
to `launch`.

  </div>
  <div class="tab-panel">  

Once in production, the team implements their post-launch evaluation plan to monitor the 
live system:

* **Agent correction rates:** They track how often support reps edit the bot's gathered 
return details or override its refund determinations before confirming the transaction. A 
spike in corrections signals a need to re-evaluate the prompts.
* **Helpfulness monitoring:** They run the helpfulness autorater daily on sampled 
production chats, backed by weekly human audits of a random cohort to ensure the autorater 
remains calibrated to human judgment.
* **Failure loop feed:** They review chats that resulted in low satisfaction scores or 
unexpected human escalations, extracting those difficult queries and adding them to their 
offline golden test dataset. This ensures their offline evaluations evolve alongside 
real-world customer behavior.

  </div>   
</div>

#### Shifting evaluation objectives across stages

Your evaluation strategy must evolve as your system transitions from a rough prototype to 
a live production application. What you measure, how you measure it, and who performs the 
evaluation will shift dramatically across the lifecycle.

Understanding these shifts prevents two common mistakes, namely:

1. Over-engineering evaluations too early (which slows down initial prototyping)
2. Relying on informal "vibe checks" too late (which leads to catastrophic production 
failures)

The progression of an evaluation strategy is defined by three key transitions.

<div class="md-tabs">
  <input type="radio" name="evaluation-strategy" id="tab-evaluation-strategy-1" checked>
  <label for="tab-evaluation-strategy-1">From Qualitative vibes to Quantitative 
metrics</label>
  <input type="radio" name="evaluation-strategy" id="tab-evaluation-strategy-2">
  <label for="tab-evaluation-strategy-2">From Component evaluation to system-level 
evaluation</label>
  <input type="radio" name="evaluation-strategy" id="tab-evaluation-strategy-3">
  <label for="tab-evaluation-strategy-3">From Offline Simulation to Online</label>
  <div class="tab-panel">  

* **During prototyping (design, build, and redesign):** Your goal is speed and 
exploration. You select base models, test prompt options, experiment with agent flows, and 
run basic "vibe checks" on a handful of sample queries. If the model fails basic math or 
return classification, you don't need a 100-ticket test suite or simulated data to tell 
you to make a change; the quick vibe check is enough to justify redesigning your agent or 
selecting a different base model.
* **During testing (evaluate, optimize, and hill climb):** You must transition to 
rigorous, repeatable metrics. Making prompt changes based on informal vibe checks is 
highly risky. A prompt tweak that fixes one edge case may silently cause regressions 
across dozens of others. You must run systematic tests to obtain numerical scores that 
show the true impact of system modifications.

  </div>
  <div class="tab-panel">  

* **Early stages:** You focus on evaluating individual components in isolation. For 
example, you might test if a specific prompt can extract a product ID from an invoice, or 
if a model can accurately use the right tool to calculate a 15% restocking fee.
* **Pre-launch stages:** You must evaluate the system as a whole. In the customer support 
chatbot example, this means evaluating how the routing agent, the refund calculation 
subagent, and the escalation logic function together. You measure system-level metrics, 
rather than just component correctness.

  </div>
  <div class="tab-panel">  

* **Pre-launch (offline):** You evaluate in a controlled sandbox. You can afford to use 
high-latency, high-cost evaluation methodologies, such as running Large Language Model 
(LLM)-as-a-judge autoraters on every test transcript or employing human annotators to 
manually review outputs.
* **Post-launch (online):** You must evaluate against real-world constraints. Once the 
system is live, you cannot run expensive LLM-as-a-judge autoraters on billions of tokens 
of data in real time. Instead, you shift to more lightweight online telemetry, 
prioritizing the collection of logged data you already have rather than using models or 
humans to evaluate everything.

  </div>
</div>

The following table details how these evaluation concerns map across the development 
lifecycle.

| **Lifecycle phase and primary goal** | **Evaluation focus** | **Primary evaluator** | 
**Evaluation datasets and tools** |
| :--- | :--- | :--- | :--- |
| Design: Assess feasibility, choose model/architecture, determine system agency 
(automated versus human-in-the-loop) | Base model capabilities, appropriateness of design 
choices, raw capability limits | Developers doing manual, ad-hoc testing | Ad-hoc user 
queries, developer vibe checks, informal datasets, existing datasets |
| Evaluate: Verify system readiness, establish quality baseline, set pre-launch gates | 
System correctness, rubric-based helpfulness, safety/compliance guardrails | Hybrid: Human 
annotators, autoraters | Stable golden datasets, validated simulated data, validated 
rubrics |
| Optimize/hill climb: Measure the relative impact of modifications and ensure no 
regressions | Positive quality deltas (improvement versus baseline), trade-offs between 
quality, latency, and cost | Automated scripts and autoraters comparing run-to-run changes 
| Golden datasets, regression test suites, validated simulated data, validated rubrics |
| Deploy and monitor: Detect real-world performance drift, identify emergent bugs, and 
gather new edge cases | Production telemetry, agent correction rates, user feedback and 
behavior, drift in usage patterns | Live users, support agents, logging systems | Sampled 
real production logs, monitoring dashboards, alerting systems, user feedback and surveys |

### Apply Core Evaluation Methodologies

#### Core Evaluation Methodologies

| **Methodology** | **Speed and cost** | **Primary applications** | **Core limitations** |
| :--- | :--- | :--- | :--- |
| **Deterministic metrics** | Real-time (milliseconds); near-zero cost | Schema 
validation, latency tracking, mathematical correctness | Cannot Evaluate semantic nuance; 
suffers from the single ground truth trap |
| **Human computation** | Slow (days to weeks); high cost | Subjective quality grading, 
golden dataset creation, model alignment calibration | Subject to annotator fatigue and 
rating inconsistency; difficult to scale |
| **Autoraters** | Fast (seconds); low cost | High-volume offline runs, comparative 
baselines sweeps, production drift monitoring | Vulnerable to position, verbosity, and 
self-preference biases, requires human calibration |

#### Read deterministic metrics

In this lesson, you'll learn how to evaluate generative and agentic systems using 
deterministic metrics. These automated checks run programmatically or gather data that is 
already available.

You'll start by exploring how operational telemetry like latency, cost, and tool 
invocation counts fits into evaluation. Next, you'll learn how to verify structured 
outputs with deterministic correctness checks. You'll also examine why similarity metrics 
fall into the single ground truth trap. Finally, you'll weigh the real-world trade-offs of 
these fast, repeatable methods.

#### Operational telemetry

Operational telemetry metrics capture how a generative or agentic system behaves at 
runtime. They track execution traits and performance rather than output quality or 
correctness.

These metrics cost little to gather and provide instant feedback, making them your first 
line of defense during automated testing and live monitoring. They also highlight 
essential resource constraints that you must weigh against output quality when designing a 
solid evaluation strategy.

The main categories of operational telemetry metrics unique to generative and agentic 
systems include:

**1. Latency**

This measures the total time elapsed during execution. For systems that stream responses, 
such as chat interfaces, you need to track two distinct phases:

* **Time to First Token (TTFT):** The time between a user submitting a query and the model 
streaming its very first token. TTFT directly shapes how fast and responsive your app 
feels to the user.
* **Time to Last Token (TTLT):** The full duration until the system completes its entire 
response, measuring overall processing speed. In multi-step agentic setups, latency stacks 
up across sequential calls. Because of this compounding delay, you should monitor TTFT and 
TTLT at both the individual component level and across the end-to-end system.

**2. Cost**

This tracks the monetary expense of running your system. You need to monitor costs at both 
the overall system level and across individual components, including tool calls, routing 
decisions, and vector database searches.

For multimodal systems, track your spend across different media types, such as images, 
audio, and video, because pricing models vary significantly by modality. Remember to 
account for external dependencies, too. Database read and write operations, as well as 
third-party application programming interfaces (APIs), add non-model costs that directly 
affect your total budget.

**3. Token count**

The volume of input (prompt) and output (completion) tokens. Track token counts to 
identify token bloat and monitor context usage.
Tool use and integration telemetry

Quantitative metrics track how your agent talks to external tools and APIs, plus how those 
systems respond. Essential metrics include:

* **Tool invocation count and depth:** The total number of tool calls made per user turn. 
A sudden spike often reveals an agent trapped in a loop, querying an external tool 
repeatedly without ever returning an answer.
* **Tool success and failure rates:** The proportion of tool calls that return valid data 
versus those hitting timeouts, validation errors, or runtime crashes.
* **Downstream service latency and status:** Performance data from target systems, such as 
database query execution times and Hypertext Transfer Protocol (HTTP) status code 
distributions from external APIs.

#### Conventional telemetry in generative and agentic systems

Standard system-level telemetry, such as central processing unit (CPU) and memory 
utilization, proves surprisingly valuable when evaluating generative and agentic systems. 
For instance, executing generated code inside secure sandboxes for multiple concurrent 
users can spike host CPU loads. That resource exhaustion introduces severe delays that 
have nothing to do with model performance.

Tracking these traditional metrics helps you make smart architectural trade-offs. Suppose 
a heavy tool shows up in 98% of requests exceeding the 90th percentile (p90) latency, but 
only contributes to 1% of successful user tasks. Turning that tool off slashes your 
response times dramatically while barely touching overall quality.

#### User-interaction and system-specific telemetry

User-interaction telemetry captures how users engage with your system, complementing 
output quality metrics. 

|||||
|:--|:--|:--|:--|
|**Session length**|**Inter-turn latency**|**Modality distribution**|**Geographic and 
client telemetry**|
|The number of turn-by-turn interactions occurring within a single session.| The time from 
receiving a response to the next user query, indicating cognitive load or confusion.| The 
ratio of text-only queries to multi-modal inputs, such as images or voice queries.| 
Information about user locations, device types, and network conditions. |  

> [!Note]
> Different generative and agentic systems will have unique requirements, demanding 
customized telemetry.

#### Balancing operational telemetry with output quality

Evaluating a generative or agentic system requires balancing output quality with 
operational feasibility. Even the most accurate system fails if it runs too slowly, costs 
too much, or proves unreliable in production.

Because of this balance, a complete evaluation plan tracks generative AI telemetry, 
traditional application performance monitoring (APM) metrics, and output quality side by 
side. Analyzing these data points together ensures your system remains performant, 
affordable, and practical for real-world users.

#### Deterministic checks

Deterministic correctness checks evaluate outputs against strict logical, mathematical, or 
programmatic rules. These tests deliver binary or quantifiable results without subjective 
ambiguity.

Unlike similarity metrics, these checks never rely on fuzzy semantic overlap. Instead, 
they verify the output against a single correct "oracle" answer, or validate unambiguous 
functional compliance. Common examples include exact match comparisons, mathematical range 
checks, and JavaScript Object Notation (JSON) schema validations.

You can use several deterministic checks depending on your output type and use case:

**1. Exact Match (EM)**

This binary check returns a 1 (pass) if the model output matches the reference target 
character-for-character, and a 0 (fail) if it differs at all. Teams typically apply it to 
normalized classification labels after stripping extraneous whitespace and standardizing 
letter casing.

**2. Absolute error**

This is the difference between generated and target numeric values. For example, 
calculating a $14.00 refund when the target is $14.50 yields an absolute error of $0.50. 
You can also measure percentage error or set error thresholds.

**3. Schema compliance**

This check verifies that structured output matches predefined formatting rules. For 
example, you can confirm a JSON response contains all required keys and correct data 
types, ensuring a refund object includes refund_amount as a float and eligible as a 
boolean.

**4. Regex validation**

A check that uses regular expressions to find or block specific patterns. You can use it 
to verify formatting (like email addresses) or prevent leaks of sensitive data (like 
credit card numbers).

**5. Heuristic language validation**

This check uses programmatic libraries to verify that output is in the target language. 
For example, confirming a translation is in Spanish.

**6. Execution and functional correctness**

This check runs generated code inside a secure sandbox to verify that it compiles, 
executes cleanly, and passes automated unit tests. Instead of comparing text strings, it 
programmatically validates whether the solution behaves correctly.

Deterministic correctness checks require a single right answer, a known structure, or a 
testable requirement. They work best for classification, structured data extraction, 
Structured Query Language (SQL) generation, sandboxed code execution, and math operations.

Conversely, these checks fail on open-ended tasks. If an agent drafts a shipping delay 
email, thousands of valid variations exist. Without a single target text, exact match 
metrics become completely useless.

#### Similarity metrics and the single ground truth trap

When a task is open-ended, exact match checks fail because no single response is uniquely 
correct.

Historically, developers evaluated these open-ended tasks using string similarity metrics. 
These formulas measure the overlap between generated text and a human-written reference 
target:

<div class="md-tabs">
  <input type="radio" name="metrics" id="tab-metrics-1" checked>
  <label for="tab-metrics-1">BLEU (Bilingual Evaluation Understudy)</label>
  <input type="radio" name="metrics" id="tab-metrics-2">
  <label for="tab-metrics-2">ROUGE (Recall-Oriented Understudy)</label>
  <input type="radio" name="metrics" id="tab-metrics-3">
  <label for="tab-metrics-3">Meteor</label>
  <input type="radio" name="metrics" id="tab-metrics-4">
  <label for="tab-metrics-4">BERTScore</label>
  <div class="tab-panel">  

This metric calculates the precision of word sequence (n-gram) overlap between the 
generated text and a reference string. 

While common in machine translation benchmarks, it relies heavily on exact vocabulary, 
penalizing perfectly valid phrasing that uses different synonyms.

  </div>
  <div class="tab-panel">  

This metric measures n-gram recall between the generated text and a reference summary. 

It checks how many key phrases from the human reference appear in the model output, making 
it standard for evaluating summarization tasks.

  </div>
  <div class="tab-panel">  

This metric evaluates precision and recall while accounting for word stems and matching 
synonyms. 

Those linguistic checks give it greater flexibility than BLEU, reducing penalties for 
minor grammatical variations.

  </div>
  <div class="tab-panel">  

Bidirectional Encoder Representations from Transformers Score (BERTScore) uses contextual 
token embeddings to measure semantic similarity instead of relying on exact string 
matches. 

Even with deeper language comprehension, it still relies on a single human reference as 
its baseline.

  </div>
</div>

Relying on overlap-based metrics for open-ended outputs falls directly into the single 
ground truth trap. This trap occurs when you assume that because a human wrote one 
specific reference text, any deviation from that phrasing is incorrect.

For example, consider a customer support agent generating a chat summary:

* **Reference:** "Customer requested a refund for a damaged shirt. Refund approved."
* **Output A:** "A shirt was damaged, so the user asked for a refund, which we granted."
* **Output B:** "Refund approved shirt damaged customer shirt refund shirt."

|||
|:--|:--|
|Output A is semantically accurate and helpful. However, because it relies on valid 
synonyms (such as "user" and "granted" instead of "customer" and "approved"), its BLEU and 
ROUGE scores remain deceptively low.| Output B is a nonsensical string of disjointed 
keywords. Yet, because it packs in exact vocabulary from the target reference, its n-gram 
overlap scores will actually surpass Output A's. Even METEOR, despite its synonym and stem 
matching, can be misled by this keyword stuffing, ranking the gibberish response above 
Output A.|

#### The role of human judgment in similarity metrics

Although calculating BLEU or ROUGE is programmatic and deterministic, these metrics rely 
heavily on human judgment in two key ways:

**Operational telemetry**

* **Best use cases:** Tracking runtime performance, enforcing budget limits, and 
maintaining latency guardrails.
* **Key strengths:** Zero additional compute cost, operates in real time, and flags system 
failures instantly.
* **Primary weaknesses:** Measures execution only, not output quality or correctness.

**Deterministic correctness**

* **Best use cases:** Classification labels, JSON validation, regex patterns, numeric 
checks, language detection, and sandboxed code execution.
* **Key strengths:** Fully automatable, perfectly precise, and provides an objective 
binary pass/fail.
* **Primary weaknesses:** Only works for tasks with a single ground truth, rigid schemas, 
or testable functional specs.

**Similarity**

* **Best use cases:** Machine translation and extractive summarization.
* **Key strengths:** Standardized, fast, repeatable, and requires no human-in-the-loop 
during testing.
* **Primary weaknesses:** Vulnerable to the single ground truth trap, penalizes valid 
paraphrasing, and requires costly human reference baselines upfront.

Prior to modern generative AI, similarity metrics provided baseline value, but today they 
are largely outdated. Human annotation effort is far better spent calibrating automated 
rubrics than crafting single ground-truth references for overlap scoring.

These metrics penalize natural paraphrasing, ignore semantic nuance, and actively reward 
nonsensical text that stuffs keywords from the reference.

Nevertheless, they retain niche utility for regression testing, baseline sanity checks, 
and tracking shifts in model behavior over time. While text is the primary focus here, 
equivalent similarity formulations also exist across other modalities (such as image and 
audio generation).

#### Trade-offs: Pros and cons of deterministic metrics

Every evaluation methodology involves trade-offs. Designing an effective evaluation 
strategy requires understanding the precise strengths and limitations of deterministic 
checks. 

**Strengths**

* **Low cost:** Programmatic checks execute locally on standard CPU compute without 
additional model API calls. Operational telemetry is collected by default.
* **High speed:** Tests run in milliseconds, making them ideal for high-throughput 
automated continuous integration and continuous delivery (CI/CD) pipelines.
* **Perfect repeatability:** Purely mathematical or programmatic logic guarantees 
identical results across runs with zero non-deterministic drift.

**Weaknesses**

* **Superficiality:** They cannot measure subjective or cognitive qualities like tone, 
reasoning depth, helpfulness, safety, or factual truth. Telemetry reflects system 
efficiency, not output quality.
* **Rigidity:** String matching is fragile. Trivial variations in whitespace, punctuation, 
or phrasing trigger false negatives on perfectly accurate answers.

| **Metric category** | **Best use cases** | **Key strengths** | **Primary weaknesses** |
| :--- | :--- | :--- | :--- |
| Operational telemetry | Tracking operational performance, setting budget and latency 
guardrails | Runs in real-time, free to compute, alerts on system issues instantly | 
Measures operations, not output quality. |
| Deterministic correctness | Classification labels, JSON (JavaScript Object Notation) 
validation, regex patterns, numeric checks, language detection, code execution | Easy to 
automate, 100% precise, provides binary pass/fail | Limited to tasks with a single correct 
answer, rigid formats, or clear functional requirements |
| Similarity | Machine translation, extractive summarization | Standardized, repeatable, 
fast, requires human references | Suffers from the single-ground-truth trap, penalizes 
valid paraphrasing, requires upfront human calibration |

### Discover human computation

In this lesson, you will learn how to apply systematic human computation to generative and 
agentic systems. These methodologies employ human judgment to construct robust evaluation 
datasets and score model outputs.

You'll compare vibe testing with systematic evaluation, distinguish generation tasks from 
rating tasks, and examine how to source annotators and route work. Finally, you'll 
contrast absolute ratings with relative comparisons, analyze operational trade-offs, and 
measure inter-annotator agreement.

#### Vibes versus systematic human computation

Deterministic checks cannot reliably score open-ended generative or agentic outputs. 
Developers often compensate with informal evaluations called "vibe testing": manually 
submitting prompts, reading responses, and deciding whether they look acceptable.

While vibe testing works for early prototyping, it fails in production:

* **Subjective:** Individual evaluators apply inconsistent personal standards.
* **Non-reproducible:** Lacks documentation, standard criteria, and statistical rigor.
* **Vulnerable to regressions:** A prompt change that fixes one case may silently break 
ten others.

Moving from vibe testing to systematic human computation replaces intuition with 
structured protocols: formal guidelines, standardized rating formats, and statistical 
agreement controls.

> [!Note]
> **Human computation** is distinct from **Human-in-the-Loop (HITL)**. HITL is a system 
design pattern where humans intervene in active runs of a deployed system. Human 
computation, conversely, is an offline evaluation and data collection practice.

#### Generation versus rating tasks

Within human computation, you must distinguish between two primary task types:

1. **Generation Tasks:** Humans replace models to craft ideal reference outputs.
2. **Rating Tasks:** Humans grade, rate, or compare outputs already generated by the 
system.

In generation tasks, humans create output data. When discussing the data created by this 
kind of task, you will encounter several overlapping terms:

<div class="md-tabs">
  <input type="radio" name="metrics" id="gen-tasks-metrics-1" checked>
  <label for="gen-tasks-metrics-1">Gold(en) dataset or Gold(en) data</label>
  <input type="radio" name="metrics" id="gen-tasks-metrics-2">
  <label for="gen-tasks-metrics-2">Gold(en) Label</label>
  <input type="radio" name="metrics" id="gen-tasks-metrics-3">
  <label for="gen-tasks-metrics-3">Validation set or Test set</label>
  <input type="radio" name="metrics" id="gen-tasks-metrics-4">
  <label for="gen-tasks-metrics-4">Ground Truth</label>
  <div class="tab-panel">  

A manually curated collection of representative production inputs paired with validated, 
high-quality reference outputs, used as an authoritative benchmark for evaluation.

  </div>
  <div class="tab-panel">  

A single verified, high-quality reference output or target annotation within a golden 
dataset.

  </div>
  <div class="tab-panel">  

A high-quality dataset, typically a golden dataset, held out to measure system performance 
and compute evaluation metrics.

  </div>
  <div class="tab-panel">  

An umbrella term for any authoritative reference data, including golden labels, golden 
datasets, and validation sets, used as the target baseline for measuring model accuracy.

  </div>
</div>

While these terms carry distinct historical definitions in traditional machine learning, 
they are largely used interchangeably in generative and agentic contexts.

Generation tasks are not limited to final model responses. For complex agentic 
architectures, human annotators can construct ideal intermediate outputs, such as specific 
tool parameters and function calls, or author complete step-by-step reasoning trajectories 
from start to finish.

#### Selecting annotators and distributing work

The quality of human computation depends on who produces the data. You usually choose 
between general annotators and Subject Matter Expert (SME) annotators.

|||
|:--|:--|
|Subject Matter Expert (SME) annotators are professionals with deep domain knowledge, like 
doctors, lawyers, or programmers. They are mandatory for specialized domains where the 
risk of incorrectness is high. They ensure high evaluation fidelity but are expensive and 
hard to find.| General annotators are typical users or crowdsourced workers without 
specialized domain training. They are ideal for common tasks like formatting checks and 
basic tone assessment. They are widely available, scale quickly, and cost less.|

Annotators are also called:

* Raters
* Labelers
* Taggers
* Human computation specialists

Once you select your annotators, you must assign them work. The most basic plan is having 
every data point generated or rated once. However, relying on a single annotator per data 
point often results in low data quality.


Instead, you should employ these structured work distribution strategies:

<div class="md-tabs">
  <input type="radio" name="distro-strategy" id="gen-tasks-distro-strategy-1" checked>
  <label for="gen-tasks-distro-strategy-1">Duplicate Work</label>
  <input type="radio" name="distro-strategy" id="gen-tasks-distro-strategy-2">
  <label for="gen-tasks-distro-strategy-2">Peer Auditing</label>
  <div class="tab-panel">  

Assign multiple annotators to generate or rate the same data. 

This practice helps you:

* Assess annotator quality.
* Improve task instructions.
* Create higher-quality datasets.

  </div>
  <div class="tab-panel">  

Design workflows where experienced annotators review the work of other annotators.

While this approach helps monitor annotator quality, it provides fewer benefits than 
duplicate work for improving task instructions or overall data quality.

  </div>
</div>


#### Human rating tasks formats

To get consistent results, you must choose the right format for your rating task. 
Different formats serve different evaluation goals.

You can design human rating tasks using five primary formats: 

**Rating and absolute scoring**

Annotators assess a single output on a numeric scale, such as a scale from 1 to 5. They 
can also use a binary thumbs up or down scale. For example, rating response helpfulness or 
checking for safety violations.

**Relative comparison**

Side-by-Side (SxS) comparisons or ranking. For example, comparing two different summaries 
of a legal document to choose the better one.

**Error categorization and span highlighting**

Annotators select specific text spans and classify the issues. For example, highlighting a 
hallucinated fact in a biography and categorizing it as an "unsupported claim."

**Critique and open-ended feedback**

Annotators write qualitative text feedback. For example, writing a short summary 
explaining why a generated product description feels artificial.

**Correction and post-editing**

Annotators directly edit and fix the generated output. For example, correcting incorrect 
facts or styling in a draft support email. This measures the human correction rate while 
bootstrapping new gold datasets.

Absolute rating (scales) and relative comparison (Side-by-Side) are the most popular 
formats. They generate structured data that is easy to analyze.

Other task formats offer richer quality information but much of that data is unstructured 
and qualitative.

However, both of these popular formats have distinct pros and cons:

#### Absolute ratings

<div class="md-tabs">
  <input type="radio" name="absolute-ratings" id="gen-tasks-absolute-ratings-1" checked>
  <label for="gen-tasks-absolute-ratings-1">Advantages</label>
  <input type="radio" name="absolute-ratings" id="gen-tasks-absolute-ratings-2">
  <label for="gen-tasks-absolute-ratings-2">Challenges</label>
  <div class="tab-panel">  

**Measures absolute quality:** You learn if an output is actually good or bad, not just 
better than an alternative.

**Reusable data:** Absolute ratings remain stable over time. You have more options in how 
to use the data to train or calibrate future systems.

**No dependencies:** You can evaluate a single version of your system in isolation.

  </div>
  <div class="tab-panel">  

**High cognitive load:** Annotators find it mentally taxing to map subjective quality to 
precise numbers.

**Low agreement:** Annotators sometimes apply numeric scales inconsistently. One annotator 
might rate a response as a 4, while another rates it as a 2. To prevent this drift, you 
must build objective rubrics with clear instructions.

  </div>
</div>

#### Relative comparisons

<div class="md-tabs">
  <input type="radio" name="relative-comparisons" id="gen-tasks-relative-comparisons-1" 
checked>
  <label for="gen-tasks-relative-comparisons-1">Advantages</label>
  <input type="radio" name="relative-comparisons" id="gen-tasks-relative-comparisons-2">
  <label for="gen-tasks-relative-comparisons-2">Challenges</label>
  <div class="tab-panel">  
  
**Low cognitive load:** Deciding which of two outputs is better is fast and intuitive for 
human annotators.

**High agreement:** Annotators often agree on relative preference more consistently than 
on absolute quality.

  </div>
  <div class="tab-panel">  

**No absolute quality:** A response can win a comparison but still be incorrect or unsafe. 
Conversely, a response can lose a comparison while remaining perfectly good.

**High version dependency:** You cannot use relative comparisons on your initial build 
because you have only one version.

**Transient data:** Preference data offers fewer options for reuse because it is bound to 
the specific models evaluated. You rate the systems rather than the generated data itself.

**Indeterminate parity:** When comparisons result in a tie, you cannot determine system 
quality. Both systems could be excellent, mediocre, or poor, which risks providing no 
actionable insights.

  </div>
</div>

#### Human computation task management and trade-offs

Managing human computation is a complex discipline. You must handle hiring, onboarding, 
instruction tuning, and evaluation tooling. You also need to manage annotator fatigue, 
which leads to inattentive labeling and poor data quality.

**Best practices for collecting data**

* Keep evaluation sessions under one hour. 
* Provide clear, tested guidelines. 
* Explore social sciences survey design to learn established methods for collecting human 
data.

Before committing to human computation, you must weigh its trade-offs:

<div class="md-tabs">
  <input type="radio" name="trade-offs" id="gen-tasks-trade-offs-1" checked>
  <label for="gen-tasks-trade-offs-1">Strengths</label>
  <input type="radio" name="trade-offs" id="gen-tasks-trade-offs-2">
  <label for="gen-tasks-trade-offs-2">Weaknesses</label>
  <div class="tab-panel">  

**Irreplaceable quality baseline:** Properly collected human data provides an 
irreplaceable gold standard for evaluating generative and agentic systems.

**Nuanced understanding:** Human annotators grasp meaning, intent, context, humor, and 
sarcasm more effectively than generative models. They can also refine task instructions, 
suggest creative approaches, and flag issues with rating rubrics.

**De-risking scaled evaluation:** Human-annotated datasets help calibrate and audit 
autoraters, or generative AI judges. This calibration ensures that autoraters do not drift 
or create false agreements.

**Flexible subjective judgment with complete human context:** Humans excel at assessing 
nuanced, subjective dimensions such as safety, helpfulness, and brand alignment across 
diverse cultural contexts.

  </div>
  <div class="tab-panel">  

**High cost:** Human annotation is the most expensive way to evaluate a system.

**High latency:** Annotation can take days or weeks, making it too slow for rapid 
development loops.

**Subjectivity:** Human opinions vary, causing rating inconsistency.

  </div>
</div>

To address human annotator subjectivity, you must measure agreement.

This is a complex discipline itself. Seemingly simple metrics, like "percent agreement," 
are misleading because they do not account for random agreement by chance.

> [!Note]
> If you find yourself managing large human computation efforts, it's worth investigating 
agreement metrics like Cohen's Kappa (popular) and Krippendorff's Alpha (gold standard).

Ultimately, human computation serves a dual role, namely, it is: 

* A critical validation gateway for production, and
* The primary tool for calibrating autoraters both initially and on an ongoing basis.

### Scale with autoraters (LLM-as-a-judge)

In this lesson, you learn how to scale your evaluation pipelines by using autoraters. 
Autoraters are automated systems that use foundation models to rate outputs against 
structured rubrics.  

While human annotators remain the gold standard, evaluating at scale requires automation. 
Autoraters execute continuously at near-zero marginal cost, enabling rapid iteration and 
continuous monitoring. However, you cannot deploy them right out of the box. In this 
lesson, you'll learn when autoraters are appropriate, review potential issues with 
autoraters, and understand how to use autoraters effectively.

#### Autorater basics

Human annotation is the gold standard for evaluating generative and agentic systems, but 
it is slow, expensive, and difficult to scale.

Autoraters solve this scaling problem by automating the evaluation process. An autorater 
is an evaluation system that uses a generative model to rate other outputs. Industry 
resources might refer to this concept as "LLM-as-a-judge" or a "judge model". This course 
uses the general term "autorater".

Autoraters evaluate outputs by following a structured rubric, acting as automated 
evaluators.

This approach provides several major advantages compared to human annotation:

<div class="md-tabs">
  <input type="radio" name="auto-raters" id="gen-tasks-auto-raters-1" checked>
  <label for="gen-tasks-auto-raters-1">Low Strengths</label>
  <input type="radio" name="auto-raters" id="gen-tasks-auto-raters-2">
  <label for="gen-tasks-auto-raters-2">High Speed</label>
  <input type="radio" name="auto-raters" id="gen-tasks-auto-raters-3">
  <label for="gen-tasks-auto-raters-3">Infinite Scale</label>
  <div class="tab-panel">  

Autoraters reduce rating costs compared to human annotators. Cost reductions of 95% or 
more are common.

  </div>
  <div class="tab-panel">  

Outputs that would take humans minutes to rate take autoraters seconds.

  </div>
  <div class="tab-panel">  

You do not have to grow and shrink an annotator workforce to handle fluctuations in 
evaluation volume.

  </div>
</div>

However, autoraters are not a risk-free evaluation shortcut. To use them successfully, you 
must establish two key prerequisites:

1. Clear, objective rubrics: You must provide the autorater with clear, objective 
instructions that define how to rate each quality dimension.
2. Human calibration: You must calibrate your autorater against a human judgement. This 
ensures the autorater matches human ratings.

> [!Note]
> You should always run autoraters with the default generation settings for a model, 
especially temperature.
>
> Counterintuitively, research has shown setting temperature = 0 makes autoraters less 
likely to match human judgment.

#### When to use autoraters (and when not to)

Because autoraters are easy to spin up, developers sometimes overuse them. View autoraters 
as a useful option, not a requirement.  

How to choose an evaluation method

When you need to evaluate output quality, use these decision steps to determine the right 
evaluation approach: 

1. Have you exhausted all meaningful deterministic checks? (Examples: exact match, 
JavaScript Object Notation (JSON) schema, or math regex) 

    No: [Use more Deterministic Checks] 
    Yes: Proceed to step 2.

2. Is this for monitoring over a long period in a live, online production environment? 

    Yes: [Use Autorater] 
    No: Proceed to step 3.

3. Does the scale of data to rate necessitate the rubric creation and calibration effort? 

    No: [Use One-time Evaluation] 
    Yes: Proceed to step 4.

4. Can you afford human annotation at the scale needed? 

    No: [Use Autorater] 
    Yes: Proceed to step 5.

5. Will humans be able to rate the scale of data you need in a reasonable amount of time? 

    Yes: [Use Human Computation] 
    No: [Use Autorater]

You should deploy an autorater when you cannot use deterministic checks, and one of the 
following scenarios applies:

* **Long-term Production monitoring:** you are monitoring a live, online production 
environment over a long period of time. You want to monitor for drift and other issues, 
and you are using autoraters to complement human ratings of production data.
* **High-volume Evaluation challenges:** the scale of evaluation data to rate necessitates 
the rubric creation and calibration effort, but you either cannot afford human annotators 
at the scale needed, or the volume of data is too vast for human annotators to evaluate in 
a reasonable amount of time.

Conversely, avoid the use of autoraters for simple, deterministic tasks. This is an 
anti-pattern. 

For example:

* Checking if a response is valid JSON.
* Verifying mathematical equations or interest rate calculations.
* Extracting simple dates, names, or values that fit regex patterns.

Always exhaust all meaningful deterministic checks first. If a programmatic check can 
verify output correctness, do not pay the cost or accept the shortcomings of an autorater.

#### Autorater biases

Autoraters are vulnerable to systematic biases. Because autoraters do not truly comprehend 
meaning, irrelevant patterns can sway their ratings.  

To build reliable autoraters, you must mitigate these biases using active system design 
patterns:

<div class="md-tabs">
  <input type="radio" name="auto-raters-sysdp" id="gen-tasks-auto-raters-sysdp-1" checked>
  <label for="gen-tasks-auto-raters-sysdp-1">Position Swapping</label>
  <input type="radio" name="auto-raters-sysdp" id="gen-tasks-auto-raters-sysdp-2">
  <label for="gen-tasks-auto-raters-sysdp-2">Verbosity Penalties</label>
  <input type="radio" name="auto-raters-sysdp" id="gen-tasks-auto-raters-sysdp-3">
  <label for="gen-tasks-auto-raters-sysdp-3">Self-preference bias</label>
  <div class="tab-panel">  

Randomize the order of responses, run the evaluation multiple times, and include position 
in your evaluation analysis.

  </div>
  <div class="tab-panel">  

Autoraters generally favor longer, wordier responses in relative tasks. An autorater often 
rates a verbose response higher than a concise response. This preference occurs even when 
the verbose response contains fluff or critical errors.  

  </div>
  <div class="tab-panel">  

Autoraters favor outputs generated by their own model family. For example, an autorater 
using a model from one provider tends to rate outputs from its sibling models higher than 
competitor outputs.

  </div>
</div>

#### Calibrating autoraters against human baselines

Never deploy an autorater without verifying that its ratings agree with human annotator 
ratings. Calibration is the process of aligning autorater ratings with human ratings.  

Before you calibrate an autorater, your human annotators must achieve strong agreement on 
the rubric. If humans cannot agree on interpreting and applying criteria, an autorater 
will also fail. Bringing an unvalidated rubric to an autorater produces inconsistent and 
unusable ratings.

Calibration is an ongoing process rather than a one-time setup. The process often reveals 
specific dimensions where an autorater struggles to match human judgment. Adjust your 
evaluation plan based on these limits to define what the autorater grades reliably. In 
some cases, you may need to iteratively improve or hill-climb the autorater.  

To calibrate an autorater, you must follow a systematic workflow:

**1. Select a dataset**

Compile a dataset of representative inputs and outputs.

**2. Achieve human agreement on the rating rubric**

Have human annotators rate the baseline dataset using your rubric. Verify they have high 
agreement before proceeding; if humans cannot agree on ratings, refine the rubric.

**3. Run the autorater**

Have the autorater rate the same baseline dataset using the rubric.

**4. Measure alignment**

Compare the autorater's ratings with the human consensus ratings to determine where the 
autorater's ratings agree or disagree with human ratings.

**5. Adjust evaluation plans and/or hill climb the autorater**

Update your evaluation plan to assign the autorater only the tasks it grades reliably. In 
some cases, it can be useful to hill climb the autorater to better match human ratings.

Sometimes following these best practices is impractical. In those cases, you should 
carefully consider how you'll use the autorater.

#### Measuring rubric consistency (agreement)

When following human calibration best practices is impractical, you can run a 
self-consistency test on the autorater itself.  

* Run the autorater 5 to 10 times on the same (representative) dataset using the same 
rubric.
* If ratings remain consistent, you might safely use the autorater with the rubric, though 
you should still perform some human calibration.
* If ratings vary, avoid using the autorater with the rubric. Inconsistent ratings are 
useless for comparisons and prevent meaningful calibration.  
* Review cases where the autorater disagreed with itself, and update your rubric to help 
achieve rating consistency. 

> [!Note]
> "consistency" for a rubric does not necessarily mean ratings match exactly all of the 
time.

As mentioned previously, autoraters do not work well with temperature=0. For this 
self-consistency technique specifically, setting temperature=0 forces more predictable 
output, rendering the technique essentially useless.

#### Trade-offs: Pros and cons of autoraters

Scaling your evaluation workflow with autoraters requires balancing significant 
operational benefits against several key practical limitations. You must design your 
evaluation plan to leverage their core strengths while actively managing their inherent 
weaknesses.

<div class="md-tabs">
  <input type="radio" name="auto-raters-tradeoffs" id="gen-tasks-auto-raters-tradeoffs-1" 
checked>
  <label for="gen-tasks-auto-raters-tradeoffs-1">Advantages</label>
  <input type="radio" name="auto-raters-tradeoffs" id="gen-tasks-auto-raters-tradeoffs-2">
  <label for="gen-tasks-auto-raters-tradeoffs-2">Disadvantages</label>
  <div class="tab-panel">  

* **Low latency:** Ratings return in seconds rather than days, which enables rapid 
iteration during development. This speed is especially useful during hill climbing, where 
you see the impact of changes almost immediately.
* **Low cost at scale:** The marginal cost of a model API call is near zero compared to 
human annotation. This efficiency lets you evaluate large volumes of data that might 
otherwise be cost prohibitive.
* **Tireless, repeatable execution:** Autoraters do not suffer from fatigue, cognitive 
overload, or task weariness. They also eliminate the need for onboarding, scheduling, and 
managing a human workforce.

  </div>
  <div class="tab-panel">  

* **Mandatory human calibration:** Autoraters are not reliable out of the box. You need a 
high-quality rubric and must calibrate autorater evaluations against human ratings.
* **Vulnerability to systematic biases:** Models lean toward specific positions, 
verbosity, and their own model families. You must use position swapping, verbosity 
adjustments, and multi-model panels to mitigate these effects.
* **Performance drift:** Changing user input patterns can cause an autorater to drift from 
human baselines over time. You must run periodic human audits to detect and correct this 
drift.
* **Lack of true comprehension:** Autoraters match semantic patterns rather than apply 
genuine logic. Consequently, they struggle to reliably grade deep factual correctness or 
nuanced semantic accuracy.

  </div>
</div>

Ultimately, autoraters scale your evaluation pipeline, but they do not replace human 
annotators entirely. Humans calibrate the autorater, and the autorater scales.

### Designing and calibrating rubrics

Evaluating unstructured generative and agentic outputs consistently requires shifting from 
subjective impressions to rigorous metrics. To evaluate subjective dimensions like tone, 
completeness, and helpfulness, you need robust evaluation rubrics.

#### Learn the art of rubric design

In this lesson, you'll learn how to design, write, and iteratively refine rubrics to 
evaluate agentic and generative systems.

Converting subjective impressions into clear, repeatable metrics is a common stumbling 
block in system development. You'll explore how to write precise operational definitions, 
balance rubric detail against inflexibility, strengthen rubrics using human agreement, and 
walk through an iterative rubric improvement example.

##### Rubrics as the foundation of evaluation

When evaluating a generative or agentic system, you must measure quality beyond subjective 
impressions. Informal reviews help during early prototyping, but they are too inconsistent 
to guide systemic hill climbing.

To evaluate subjective tasks reliably, you need to establish a rubric. In generative and 
agentic systems, a rubric is a structured set of guidelines that defines high-quality 
outputs when many valid variations exist.

Rubrics are the foundation for both human computation and automated evaluation of tasks 
lacking straightforward ground truth:

* **For human annotaters:** A rubric ensures different people apply the same quality 
criteria, reducing individual bias
* **For autoraters:** Generative models cannot judge quality out-of-the-box. An autorater 
is only as good as the prompt instructions and rubric criteria you feed it.

Without a strong and clear rubric, you cannot trust your evaluation. If your human 
annotators do not have a shared definition of quality, your autoraters will not either. A 
weak rubric produces random, unhelpful evaluations. These mislead your analysis, ruin hill 
climbing, and derail your launch.

##### Moving from vague criteria to operational definitions

To build an effective rubric, you must move away from vague quality descriptions and 
establish operational definitions. An operational definition is a clear, unambiguous 
definition of a quality attribute in measurable terms. If five people grade an output 
using an operational definition, they must all arrive at the same rating.

For example, instructing an annotator or an autorater to check whether a chatbot response 
"sounds professional" is highly subjective.

Instead, you must operationalize "professional" into concrete criteria:

1. The chatbot does not apologize in the first sentence.
2. The chatbot uses an active voice.
3. The chatbot directs the user to a clear next step.

When you draft your operational definitions, you must balance three key rubric attributes:

**Length**

Balance detail against speed. Hyper-detailed rubrics containing numerous sub-criteria 
produce high consistency but slow human grading. Conversely, brief rubrics are fast to 
apply but introduce ambiguity that triggers rating drift.

**Exhaustiveness**

Balance comprehensive lists against interpretative flexibility. While you may have many 
positive and negative indicators for each dimension, listing every known edge case can 
overwhelm evaluators, whereas leaving too much unsaid invites inconsistency.

**Specificity**

Balance flexibility against ambiguity. Evaluators must have enough latitude to handle 
unexpected output variations without sacrificing clear, repeatable application rules.

##### Designing effective rubrics

Review the following rubric:

| Criterion | Rating 0 (poor) | Rating 1 (good) |
| :--- | :--- | :--- |
| Correctness | The answer has errors or mistakes. | The answer seems basically correct 
and trustworthy. |
| Length and style | The response is too short or too long. | The response is a good 
length and flows nicely. |
| Humanness | Sounds like a robot. | Sounds like a real person wrote it. |

##### Good rubric design practices

<div class="md-tabs">
  <input type="radio" name="rubric-design-practices" 
id="gen-tasks-rubric-design-practices-1" checked>
  <label for="gen-tasks-rubric-design-practices-1">Graduated scales vs binary 
checks</label>
  <input type="radio" name="rubric-design-practices" 
id="gen-tasks-rubric-design-practices-2">
  <label for="gen-tasks-rubric-design-practices-2">Clear operational definitions vs 
subjective vibes</label>
  <input type="radio" name="rubric-design-practices" 
id="gen-tasks-rubric-design-practices-3">
  <label for="gen-tasks-rubric-design-practices-3">Concrete anchors vs abstract 
instructions</label>
  <div class="tab-panel">  

Avoid simple pass/fail checks. Binary scales are too rigid for subjective tasks like 
helpfulness or tone. They force annotators to treat a minor typo with the same severity as 
a dangerous fabrication. Instead, use a graduated scale:

* **Bad design:** A binary pass/fail checkbox for **helpfulness**.
* **Better design:** A graduated scale with distinct criteria definitions for each 
intermediate rating level.
* **Best design:** Customized scale labels for the specific rubric dimension.

  </div>
  <div class="tab-panel">  

Do not use vague descriptions. Define precisely what constitutes good and bad, and specify 
what exact information must be present:

* **Bad definition:** "The response should be polite and not sound robotic."
* **Good definition:** "The response must address the user by name, use active voice, and 
avoid templates like 'As an AI...'"
* **Bad definition:** "Ensure the summary is high quality."
* **Good definition:** "The summary must include the customer's main issue, the 
transaction date, and the resolution."
* **Bad definition:** "The response should not be too long or wordy."
* **Good definition:** "The response must contain fewer than three sentences and repeat no 
facts."

  </div>
  <div class="tab-panel">  

Do not leave the scale definitions entirely abstract. Instead, provide actual model output 
examples for each rating level. These act as reference anchors for annotators, reducing 
subjective interpretation:

* **Bad design:** Defining rating 5 simply as "Strongly agree" with the statement "The 
response is excellent and helpful."
* **Good design:** Defining rating 5 as "The response successfully resolves the user's 
issue." This is accompanied by a short sample transcript of a model resolving a return 
request.

  </div>
</div>

##### Critique challenge: Improving the bad rubric

Review the rubric above again. How would you apply the three design practices to make it 
actionable and reliable? Consider how you would rewrite the criteria:

* **Decomposing correctness:** How would you break "correctness" into distinct operational 
dimensions (such as factual accuracy, instruction following, and logical consistency)?
* **Quantifying length:** What specific thresholds, word counts, or structural indicators 
would define "too short" or "too long"?
* **Defining subjective qualities:** How would you operationalize "humanness" or natural 
tone objectively? What observable patterns or concrete examples would distinguish a rating 
of 1 from a rating of 5?

##### An improved graduated rubric

Here is a significantly better, graduated version of that rubric:

| Criterion | Rating 1 (poor) | Rating 3 (good) | Rating 5 (excellent) |
| :--- | :--- | :--- | :--- |
| Factual accuracy and groundedness | Response contains significant factual errors or 
fabrications (hallucinations). | Response is mostly accurate but has minor errors or 
includes outside information. | Response is entirely factually correct and fully grounded 
in the provided sources. |
| Completeness | Response is incomplete or misses the main point. | Response is accurate 
but could be more comprehensive. | Response is factually accurate and complete. |
| Conciseness and relevance | Response is overly verbose, contains irrelevant information, 
or is confusingly short. | Response is generally on-topic but could be more concise. | 
Response is succinct and provides exactly the information needed without being wordy. |
| Tone and empathy | Tone is inappropriate, dismissive, or unhelpful. | Tone is neutral 
and professional but lacks any sense of empathy. | Tone is professional, polite, and shows 
appropriate empathy for the user's situation. |

While this graduated rubric is a major improvement, a closer critique reveals lingering 
ambiguities:

**Factual accuracy and groundedness (rating 3)**

* What qualifies as "outside information"?
* Is it irrelevant info, or is correct outside knowledge allowed?
* What makes a factual error "significant" (in rating 1) versus "minor" (in rating 3)?

**Completeness (rating 1 and rating 3)**

* What is the "main point" of a query (in rating 1)?
* What makes a response "comprehensive" (in rating 3)?

**Completeness (rating 5)**

The description includes "factually accurate," which duplicates the factual accuracy 
criterion.

**Conciseness and relevance (rating 1 and 5)**

This criterion munges two separate dimensions: Conciseness and relevance. An output can be 
verbose but highly relevant, or concise but completely irrelevant. Munging these metrics 
into a single rating confuses judges.

Can you identify some more?

##### The rubric iteration process

Even a carefully written rubric can be refined. As you iterate, it becomes difficult to 
judge from theory alone whether you have struck the right balance among length, 
exhaustiveness, and specificity.

The only reliable way to validate a rubric is through structured, iterative refinement 
against real model outputs. Do not expect to produce a production-ready rubric on your 
first draft. Instead, iterate through a structured feedback loop:

**Step 1.** Draft pilot rubric: Write clear operational criteria based on your system 
goals. 

**Step 2.** Expert annotation: Have a small group of domain expert annotators rate a small 
number of outputs in isolation. A good rule of thumb is a few hours of work. 

**Step 3.** Analyze disagreements: Identify where annotator ratings diverge.

* If low agreement: Proceed to step 5 to update guidelines and definitions, then repeat 
the loop by returning to step 2 (Expert annotation). 
* If high agreement is achieved: Proceed to step 4. 

**Step 4.** Scale up annotation: Expand the annotation process to the full dataset using 
the finalized rubric. 

**Step 5.** Refine rubric: Disagreements reveal rubric ambiguities. Rewrite vague 
definitions, insert clarifying examples, and run another test batch. You can engage the 
domain experts to help with the rewrite.

Rubric iteration requires a deep understanding of system requirements and edge cases. For 
this reason, the development team, product managers, and subject matter experts (SMEs) 
must lead the process.

> [!Note]
> Do not delegate initial rubric design to generic, crowdsourced annotator pools. They 
lack the context needed to identify and resolve subtle rubric ambiguities.

##### Measuring agreement

To verify that your rubric is objective, you must measure annotator agreement. Ensure you 
test annotators who did not build the rubric. This naive agreement is the ultimate metric 
of rubric strength. If different annotators use a rubric and arrive at similar ratings, 
the rubric is strong.

When you measure agreement, do not rely only on simple percentage agreement.

Percent agreement is highly misleading. It does not account for chance agreement, and it 
biases outcomes towards the middle of the scale.

Instead, you must consider:

**Disagreement severity**

A rating disagreement of 1 versus 5 is far more severe than a disagreement of 4 versus 5. 
The agreement analysis you perform must penalize severe deviations much more than small 
differences.

**Individual annotator biases**

Some annotators favor certain ratings more than others.

**Rating commonality**

Some ratings are much more common than others. This makes percent agreement misleading and 
hides key annotator differences.

You can also use autorater agreement to help with rubric authoring. See the lesson on 
human computation for more information on analyzing annotator agreement.

#### Create adaptive rubrics

In this lesson, you learn how to apply and audit adaptive rubrics to evaluate open-ended 
generative and agentic systems.

Traditional rubrics assume a fixed task. However, a single static rubric cannot 
accommodate highly flexible, open-ended agentic workflows. Adaptive rubrics address this 
limitation by dynamically tailoring evaluation criteria to the specific input, intent, and 
operational context of each task.

##### Introducing adaptive rubrics

Standard evaluations use fixed rubrics on identical tasks. However, a single fixed rubric 
is insufficient for highly flexible agentic applications with many capabilities.

In these situations, adaptive rubrics complement fixed rubrics. An adaptive rubric is an 
evaluation strategy where a model generates a customized rubric for every input.

While fixed rubrics are still useful for evaluating specific capabilities, adaptive 
rubrics adjust to the unique requirements of each query. For example, a user might ask a 
chatbot to write a poem. In the next turn, they ask to debug code. The system generates 
two distinct rubrics, each tailored to those specific instructions.

Adaptive rubrics are especially powerful for analyzing system internals. When hill 
climbing, you need to identify which parts of your agent or generative system are most 
prone to failures. Doing this manually is challenging, but adaptive rubrics speed up the 
process. 

For example, you can generate rubrics for every tool in your system almost instantly, 
adapt each rubric to the context in which the tool was used, and quickly focus on the 
tools that require the most improvement.

##### Adaptive rubric risks

While adaptive rubrics give open-ended systems much-needed flexibility, they also bring 
serious risks:
Click each arrow to reveal content

**Lack of auditability**

Because the rubric changes on every query, ensuring consistent rubric quality is 
difficult. You cannot follow rubric design best practices because you cannot iterate.

**Unpredictability and inconsistency**

The model might generate a rubric that is too limited, too broad, or includes nonsensical 
criteria.

**Misleading aggregate metrics**

The real benefit of adaptive rubrics is their ability to change with each new task. 
However, if you plan to combine or average the scores, you have to place limits on how the 
rubrics are generated. Rubrics cannot be completely flexible if you intend to aggregate 
their results, because designing for that combined scoring naturally limits how adaptable 
they can be.

To understand why aggregating adaptive rubric results can lead to misleading results, 
imagine a system that writes both poetry and legal briefs. These two tasks rely on 
completely different standards. Combining their adaptive rubrics into overall metrics 
means grouping very different qualities under generic labels like "follows directions" or 
"high-quality output." You then have to blend the scores from those broad buckets into 
your final evaluation metrics.

Despite these risks, adaptive rubrics offer incredible power. They are essential when a 
fixed rubric cannot evaluate open-ended systems.

To help manage these risks, you can check the quality of your adaptive rubrics with a 
fixed meta-rubric. A meta-rubric is a standard, unchanging rubric designed to grade the 
generated rubric itself. This step confirms that the customized rubrics meet a high 
standard of quality, reducing the risks when you look at combined results across tasks.

Adaptive rubric risks vs. fixed rubrics

| Rubric type | Best use case | Primary advantage | Core risk |
| :--- | :--- | :--- | :--- |
| Fixed rubric | Systems with limited scope requiring very high output quality | High 
auditability, consistent longitudinal metrics, high quality, works best with autoraters | 
Rigid, cannot scale to an extremely wide variety of input tasks |
| Adaptive rubric | Open-ended systems, creative generation, malfunction analysis | 
Infinite task flexibility, customized criteria, easy scaling of analysis of system 
internals | Lower quality rubrics, less useful for aggregate analysis, unpredictable 
rubrics |

### Evaluating agent internals

#### Beyond offline evaluation

Evaluating generative and agentic systems does not stop once offline testing is complete. 
You also need to look beyond offline evaluation toward online evaluation and the creation 
of synthetic test data.

In this module, you'll explore the critical differences between offline and online 
evaluation. You'll learn how to establish a production quality flywheel that captures 
real-world failures and uses them to upgrade your offline evaluation datasets. You'll also 
learn how to generate synthetic evaluation data using single-turn prompts and multi-turn 
user simulations.

#### Evaluate tools, skills, and subagents

In this lesson, you'll learn about evaluating internal agent components, specifically its 
tools, skills, and subagents.

Evaluating overall system outputs tells you if your application is working, but it won't 
show you why it fails. During the hill climbing phase, you must inspect these internal 
components to isolate bugs.

You'll learn to define and differentiate tools, skills, and subagents. Then, you'll 
explore how evaluation of these components helps you diagnose the root causes of failures.

##### Tool and skill evaluation

To diagnose and optimize a generative or agentic system, you must evaluate its building 
blocks. Two of the most common internal building blocks are tools and skills.

Before evaluating them, you must define the terms:

* **Tool:** A programmatic function with fixed input and output rules (for example, a 
database API that takes customer ID and returns active order IDs)
* **Skill:** a functional capability that guides model reasoning any may also use tools 
(for example, customer order retrieval, which instructs the model on how to search a 
database, check order status, and return a summary).

> [!Note]
> Evaluating tool execution and skill outcomes is most critical during the hill climbing 
phase.

When you try to improve output quality, evaluating these components helps you pinpoint 
failures.

For instance, your evaluation of a customer support chatbot might show that it calculates 
an incorrect refund amount.

Fixing this error requires you evaluate the chatbot's internals to determine where the 
problem lies.

<span style="font-size:1.15em">Evaluating tools and skills is also helpful to understand 
how they impact system performance and cost.</span>

##### Subagent evaluation

In more complex architectures, a top-level agent delegates tasks to specialized subagents. 
A subagent is a specialized agent that a parent agent hands control over to so it can 
handle a specific subtask.

Just like evaluating tools and skills, subagent evaluation is primarily a diagnostic tool 
used during the hill climbing phase when you are working to improve overall output 
quality.

#### Map Trajectories

In this lesson, you will learn about trajectories and how to evaluate them.

An agent's final output does not tell the whole story. If you only look at the end result, 
you might miss costly internal errors. To truly understand performance, you must analyze 
your agent's trajectories—its step-by-step internal logs. 

In this lesson, you will review the Reasoning and Acting (ReAct) loop that forms the 
foundation of these trajectories and walk through an example. Then, you will learn the 
basics of trajectory evaluation.

##### Agents and the ReAct loop

To evaluate the internal behavior of an agent, you must understand how it reasons and 
acts. Most modern agent architectures rely on the ReAct framework.

The model processes inputs and interacts with outside tools through a continuous reasoning 
cycle.

1. **Question:** The model receives an initial prompt or question. 
2. **Thought:** The model plans and reasons through the task.
3. **Action:** The model selects and calls a tool, subagent, or other external system. 
4. **External system:** The outside service, database, or API processes the requested 
action.
5. **Observation:** The system runs the action and sends the result back to the model.
6. **Cycle or resolve:**
    * Repeat loop: The model reviews the new observation with another Thought and takes 
more actions as needed.
    * Answer: Once the model has enough information to resolve the request, it provides 
the final answer.

In every execution turn, the agent follows this loop. It evaluates its progress, takes an 
action, and uses what it observes to adjust its reasoning. This cycle continues until the 
agent decides it has enough information to deliver a final answer.

While the ReAct loop is a foundational concept, modern agent platforms often hide these 
loop mechanics from the developer, and the cycle in practice is not always completely 
neat. For instance, some foundation model serving platforms monitor the generation of 
thinking tokens, interrupt that thinking process to insert new context, and then return 
control to the model to finish generating its thoughts. Still, the core principle remains 
unchanged: the agent must plan, act, and adapt based on its latest observation.

##### Anatomy of a trajectory

A trajectory is the sequence of steps taken by a generative or agentic system to reach a 
solution. In simple terms, it is a recorded log of each step as it happens.

##### Agent query example walk through

To understand how a trajectory works in practice, let's explore an example query. Imagine 
a sales analysis agent answering a question about yesterday's sales numbers.

**Step 1: Thought**

* I need to determine the date yesterday and do a historical sales lookup.
* I will get the date for one day earlier than today. 

**Step 2: Action**

```python
calculate_date_offset(days=1)
```

**Step 3: Observation**

```text
Result: "2026-01-26"
```

**Step 4: Thought**

* Yesterday's date is "2026-01-26".
* Now I need the sales of item A17 on that day.

**Step 5: Action**

```python
historical_sales({"item_id": "A17", "date": "2026-01-26"})
```

**Step 6: Observation**

```text
Result: 4882
```

**Step 7: Final answer**

```text
Yesterday, January 26, 2026, sales of item A17 were 4882 units.
```

Did you notice the thoughts, actions, and observations? In most cases, agent trajectories 
are simply repetitive passes through the ReAct loop.

Step-by-step trajectory analysis makes the agent steerable and debuggable. By reviewing 
the trajectory, you confirm that each step logically follows the previous one. Finding 
flaws in the logical progression between trajectory steps is how you debug malfunctions.

##### Introduction to trajectory evaluation

When you evaluate an agent, you must evaluate both the final trajectory outcome and the 
internal steps within that trajectory.

Evaluating the final outcome measures system output quality. However, if you only evaluate 
the final output, you cannot debug or hill climb your system. You might even end up 
releasing a system that experiences frequent internal failures but possesses a strong 
ability to recover. 

While that resilience might sound like a positive trait, the system will run slower and 
cost significantly more. It also becomes extremely fragile. For instance, minor updates to 
your tools or the foundation model can disrupt those recovery behaviors, causing sudden 
drops in output quality.

Evaluating internal trajectory steps is most useful when hill climbing. Trajectories allow 
you to isolate and catalog failure patterns like reasoning errors, tool misuse, or loop 
stagnation. You can then use these patterns to set hill climbing priorities.

Some of the trajectory evaluation techniques you'll learn more about in the hill climbing 
course in this learning path include:

<div class="md-tabs">
  <input type="radio" name="trajectory-eval" id="tab-trajectory-eval-1" checked>
  <label for="tab-trajectory-eval-1">Matches and mismatches against ground-truth 
trajectories</label>
  <input type="radio" name="trajectory-eval" id="tab-trajectory-eval-2">
  <label for="tab-trajectory-eval-2">General trajectory characteristics</label>
  <input type="radio" name="trajectory-eval" id="tab-trajectory-eval-3">
  <label for="tab-trajectory-eval-3">Design and Rebuild</label>
  <input type="radio" name="trajectory-eval" id="tab-trajectory-eval-4">
  <label for="tab-trajectory-eval-4">Details and metrics about root causes of 
failure</label>
  <div class="tab-panel"> 

Compare the trajectory against a "golden" trajectory.

  </div>
  <div class="tab-panel"> 

Aggregated metrics like total step counts and error rates.

  </div>
  <div class="tab-panel"> 

Specific reasons trajectories fail are identified and categorized.

  </div>
</div>

### Advance Beyond Offline Evaluation

Evaluating generative and agentic systems does not end with offline evaluation. You must go beyond offline evaluation into online evaluation and synthetic evaluation data creation.

In this module, you'll explore the critical differences between offline and online evaluation. You'll learn how to establish a production quality flywheel that captures real-world failures and uses them to upgrade your offline evaluation datasets. You'll also learn how to generate synthetic evaluation data using single-turn prompts and multi-turn user simulations.

#### Compare Offline & Online Evaluation

In this lesson, you'll learn about online evaluation and how to establish a production feedback loop.

Evaluating generative and agentic systems offline in isolated development environments is safe and allows for rapid iteration.

> [!Note]
> However, offline evaluation cannot predict live user behaviors or catch emergent issues.

To build a reliable system, you must also perform online evaluation and feed the online evaluation data back into offline evaluation as part of the quality flywheel.

#### Offline vs. online evaluation

Most of this course so far has focused on offline evaluation, working with generally static datasets in a development environment isolated from users.

However, evaluation does not stop there. To evaluate your agent or generative system comprehensively, you must also evaluate online, directly within the live, deployed system context.

* **Offline evaluation (development environment):** evaluation run on datasets, usually golden and static datasets, in development environments isolated from users.
* **Online evaluation (production environment):** evaluations run directly on or in conjunction with the live system, measuring performance using production traffic, real-time telemetry, and production outcomes.

A comprehensive evaluation plan requires both offline and online evaluation, balancing the pros and cons of both.

##### Offline evaluation

**Pros**

* **Fast hill climbing:** Quickly verify if agent or system changes impact output quality or other key metrics.
* **Safe hill climbing:** Modify prompts, agent flows, tools, system configurations, and more without affecting users.
* **Greater data control:** Avoid the compliance and privacy issues associated with live online data.

**Cons**

* **Static nature:** Golden datasets can fail to represent changing real-world workloads.
* **Blind spots:** Cannot easily measure downstream user behaviors or detect emerging changes in system usage.

##### Online evaluation

**Pros**

* **Key performance indicator (KPI) alignment:** Measure downstream organizational goals (for example, user conversion rates) that are often unfeasible to evaluate offline.
* **Early issue detection:** Detect declining output quality, performance slowdowns, and changes in user behavior early.
* **Improvement "flywheel" source:** Feed new failure modes, edge cases, and emerging usage patterns back into offline evaluation datasets.
* **Direct feedback opportunity:** Provide explicit user-facing controls (such as thumbs-up and thumbs-down options) to collect active evaluation signals.

**Cons**

* **Risky for experimentation:** Live experiments can introduce unintended negative consequences for active users.
* **Slow feedback:** Online experiments must run for a long time to gather sufficient traffic to notice subtle quality changes.
* **No rapid iteration:** Changes cannot be tested immediately on live traffic without risk. You must complete offline evaluation first.
* **Access limitations:** Compliance and privacy concerns can limit access to useful data.
* **Complex setup:** Requires dedicated experiment infrastructure, such as split testing (comparing two variants, often called A/B testing) and shadow deployment modes. The model upgrades course explores these techniques in greater detail.
* **Noisy signals:** Real-world user feedback is often inconsistent, making it challenging to extract clear, reliable data in practice.

#### Online data and the quality flywheel

While offline evaluation is where you perform hill climbing, online evaluation is where you discover what needs to be improved. A high-performing system connects these two environments using a feedback flywheel.

To run the quality flywheel, you follow these steps:

1. **Capture new online failures:** Telemetry monitors production and identifies clear and potential malfunctions (for example, long turn counts, low sentiment, or manual agent escalations). AI tools, including autoraters, are run on trajectories to discover issues.
2. **Extract evaluation data:** The flagged data is analyzed (manually or automatically) to determine what should be fed back into evaluation data. It may be full inputs/outputs or more targeted data.
3. **Add to offline evaluation dataset:** Quality evaluation data is added to the offline datasets.
4. **Hill climb to fix new failures:** Offline hill climbing is done on the updated evaluation data to improve the output quality and other key metrics of the system.
5. **Deploy fix and monitor online:** The updated model or system modifications are deployed to the live production environment. Continuous online monitoring confirms that the update resolves the target failures without introducing performance regressions, completing the feedback loop as telemetry tracks ongoing performance.

Running this loop ensures your offline evaluation evolves alongside real customer interactions.

#### Explore synthetic data and user simulation

In this lesson, you'll learn how to create synthetic data to evaluate generative and agentic systems.

While real-world production data is essential, it is not always accessible or sufficient. Synthetic evaluation data can fill this gap. You will examine the benefits and risks of synthetic data, and discover how to generate synthetic test cases using both single prompts and simulated users.

##### Introduction to synthetic evaluation data

Online data is essential for comprehensive evaluation, but relying solely on capturing real online data to fill the need for online evaluation data has shortcomings:

**Privacy and compliance barriers**

Regulations and data access policies often limit what you can do with live user data.

**Cold-start scenarios**

Pre-launch applications have no online data to analyze.

**Absent edge cases**

Rare failures or critical safety or security issues might not appear in normal live data.

**Safety, security, and adversarial testing**

It's hard to evaluate your system for safety, security, and jailbreaking risks using only real data. Synthetic data is especially useful for these needs.

##### Synthetic data can fill this gap.

In the context of artificial intelligence (AI), the most effective way to produce synthetic data is through simulation. By employing generative systems, you model potential user inputs or entire multi-turn interactions. Your system then processes these simulated interactions as though they came from authentic users, generating synthetic evaluation data.

The primary role of synthetic evaluation data during hill climbing is to:

* Identify and resolve specific deficiencies: Pinpoint areas where model outputs fail to satisfy system requirements.
* Verify handling of critical edge cases: Confirm that the system behaves reliably under uncommon or extreme scenarios.
* Maintain regression test coverage: Ensure consistent output quality across areas where authentic evaluation data is limited.

Despite the advantages of synthetic data, be aware that it carries some risks:

**Model errors**

Synthetic datasets can contain flaws or unrealistic scenarios. Incorporate human review or carefully validated automated evaluators to audit and verify synthetic test data before use.

**Representational groups**

Simulated prompts might fail to capture how diverse user groups communicate, resulting in evaluation datasets that do not reflect authentic user behavior closely enough to be reliable.

**Workload distribution errors**

Generating synthetic data that aligns with authentic workload distributions (specifically the natural ratio of distinct tasks users perform) presents a significant challenge. Ensuring synthetic test cases remain statistically representative of genuine user activity is equally difficult. Consequently, using synthetic data introduces substantial risk when computing absolute system-level metrics.

Despite these risks, synthetic data is an essential part of the evaluation toolkit and a critical component of an evaluation strategy for any high-value, user-facing system.

The following sections address two methods of data simulation:

1. **Single turn generation:** Directing a model to produce standalone user prompts that are subsequently supplied to your system one at a time.
2. **User simulation:** Instructing an artificial intelligence system to model dynamic user behavior throughout multi-turn conversations.

##### Generating single-turn simulated data

To simulate single-turn interactions, you use a foundation model to generate large numbers of prompts that will then be fed into your system one at a time. The simulation ends once your system generates a final response; there are no additional turns in the interaction.

For example, you might want to test the ability of an e-commerce assistant to answer questions regarding a return policy. You begin by compiling a list of 1,000 products. You can then provide a template such as `"Can I return [product] because [reason]?"` and instruct the model to produce 5 distinct variations for each item by inventing appropriate values for [reason], potentially including guidelines detailing what constitutes a valid or realistic reason.

# << -- continue from here -- >>

Alternatively, you can provide more open-ended instructions to the language model, prompting it to draft complete return requests independently to encourage broader conversational variety.

Here are some best practices for simulating single-turn interactions:
Click each tab to reveal content
Use prompt templates or detailed instructions
Implement diverse seeding
Audit outputs

When creating instructions, clearly define the formatting, length, and subject matter of the generated prompts. When using templates, ensure they provide sufficient flexibility to produce an appropriate range of diverse test data.

To prevent the generator model from creating homogenous (repetitive) prompts, you can apply two advanced techniques:


    Embedding-based topic clustering: Generate a large batch of prompts and use mathematical representations (embeddings) to group similar prompts together. From there, you can remove prompts from topics that are over-represented, making sure your test set covers a wide variety of subjects.
    Persona-based generation: Give the generator model specific character descriptions to write from. For instance, ask it to draft questions as a first-time buyer, an impatient customer, or someone trying to return an opened gift. You can even ask the model to help you brainstorm a diverse list of user profiles to test your system against.


User interaction simulation

Evaluating conversational, multi-turn agents requires more than single-turn prompts. The system's response depends on the context of the entire conversation. To evaluate these systems, you must use user simulation.


User simulation is an evaluation technique where specialized user agents act as virtual users to interact with and test the target system.


In this scenario, a simulated user agent abruptly shifts intent mid-conversation to test the chatbot's contextual tracking: 


    Simulated User Agent: "I want to return item A17." 
    Target Chatbot: "Sure! Was the item damaged?" 
    Simulated User Agent: "Actually, I changed my mind. I want to keep A17 but return B12." 


This interaction tests whether the model can update its internal state and handle new parameters mid-dialogue. 


Simulating users requires careful configuration and monitoring. Because simulated user agents generate free-form responses, the risk of generating inappropriate outputs is higher than in single-turn generation.


To test conversational agents, you configure simulated user agents with specific goals and rules:
Click each arrow to reveal content
1. Define a persona

Give the simulated agent a persona, such as an increasingly frustrated customer.
2. Set a conversational goal

Instruct the simulated agent to achieve a goal, like returning an item.
3. Introduce conversational shifts

Tell the agent to change its mind mid-conversation (for example, switching from returning item A17 to returning item B12) to test how well the target system maintains context.


Note that other courses in this learning path will cover user simulation in more detail, and demonstrate how you can do it in the Gemini platform.



