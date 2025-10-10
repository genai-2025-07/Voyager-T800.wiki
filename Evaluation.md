# G-Eval (LLM as a judge)
G-Eval first generates a series of evaluation steps using chain of thoughts (CoTs) before using the generated steps to determine the final score via a form-filling paradigm (this is just a fancy way of saying G-Eval requires several pieces of information to work). For example, evaluating LLM output coherence using G-Eval involves constructing a prompt that contains the criteria and text to be evaluated to generate evaluation steps, before using an LLM to output a score from 1 to 5 based on these steps.

Let’s run through the G-Eval algorithm using this example. First, to generate evaluation steps:

1. Introduce an evaluation task to the LLM of your choice (eg. rate this output from 1–5 based on coherence)
2. Give a definition for your criteria (eg. “Coherence — the collective quality of all sentences in the actual output”).

After generating a series of evaluation steps:

1. Create a prompt by concatenating the evaluation steps with all the arguments listed in your evaluation steps (eg., if you’re looking to evaluate coherence for an LLM output, the LLM output would be a required argument).
2. At the end of the prompt, ask it to generate a score between 1–5, where 5 is better than 1.

Here is some code example using DeepEval framework:
```python
from deepeval.test_case import LLMTestCase, LLMTestCaseParams
from deepeval.metrics import GEval

test_case = LLMTestCase(input="input to your LLM", actual_output="your LLM output")
coherence_metric = GEval(
    name="Coherence",
    criteria="Coherence - the collective quality of all sentences in the actual output",
    evaluation_params=[LLMTestCaseParams.ACTUAL_OUTPUT],
)

coherence_metric.measure(test_case)
print(coherence_metric.score)
print(coherence_metric.reason)
```

# AI Agent Metrics

## Task Completion

Task completion is single-turn, end-to-end agentic metric that uses LLM-as-a-judge to evaluate whether your LLM agent is able to accomplish its given task. The given task is inferred from the input it was provided with to kickstart the agentic workflow, while the entire execution process is used to determine the degree of completion of such task.

```python
from deepeval.test_case import LLMTestCase
from deepeval.metrics import TaskCompletionMetric

metric = TaskCompletionMetric(
    threshold=0.7,
    model="gpt-4o",
    include_reason=True
)
test_case = LLMTestCase(
    input="Plan a 3-day itinerary for Paris with cultural landmarks and local cuisine.",
    actual_output=(
        "Day 1: Eiffel Tower, dinner at Le Jules Verne. "
        "Day 2: Louvre Museum, lunch at Angelina Paris. "
        "Day 3: Montmartre, evening at a wine bar."
    ),
    tools_called=[
        ToolCall(
            name="Itinerary Generator",
            description="Creates travel plans based on destination and duration.",
            input_parameters={"destination": "Paris", "days": 3},
            output=[
                "Day 1: Eiffel Tower, Le Jules Verne.",
                "Day 2: Louvre Museum, Angelina Paris.",
                "Day 3: Montmartre, wine bar.",
            ],
        ),
        ToolCall(
            name="Restaurant Finder",
            description="Finds top restaurants in a city.",
            input_parameters={"city": "Paris"},
            output=["Le Jules Verne", "Angelina Paris", "local wine bars"],
        ),
    ],
)

metric.measure(test_case)
print(metric.score, metric.reason)
```

## Tool Correctness

Tool correctness is a component-level agentic metric that assesses the quality of your agentic systems, and is the most unusual metric here because it is based on exact matching and not any LLM-as-a-judge. A common misconception here, similar to the argument correctness metric, is that it assesses tools called.

While this is true to some degree, it actually assess an LLM's ability to pick the right tools and actually call it, instead of the tool calling itself. It is computed by comparing the tools called for a given input to the expected tools that should be called:
```python
from deepeval.test_case import LLMTestCase, ToolCall
from deepeval.metrics import ToolCorrectnessMetric

test_case = LLMTestCase(
    input="What if these shoes don't fit?",
    actual_output="We offer a 30-day full refund at no extra cost.",
    # Replace this with the tools that was actually used by your LLM agent
    tools_called=[ToolCall(name="WebSearch"), ToolCall(name="ToolQuery")],
    expected_tools=[ToolCall(name="WebSearch")],
)
metric = ToolCorrectnessMetric()

metric.measure(test_case)
print(metric.score, metric.reason)
```
## G-Eval for Custom Agent
Sometimes, you’ll want to evaluate something specific about your LLM agent. G-Eval is a framework that leverages LLMs with chain-of-thought (CoT) reasoning to evaluate outputs based on ANY custom criteria.

This means you can define custom metrics in natural language to assess your agent’s workflow. Because G-Eval is a custom metric, its role is equally important at all autonomy Levels—from basic assistants to the most autonomous ones.

```python
from typing import List
from deepeval.tracing import observe, update_current_span
from deepeval.metrics import GEval
from deepeval.test_case import LLMTestCase, ToolCall, LLMTestCaseParams
from deepeval.evaluation import evaluate
from deepeval.golden import Golden

@observe(
    type="agent",
    metrics=[
        GEval(
            name="Transparency",
            criteria="Determine whether the tool invocation information is captured in the actual output.",
            evaluation_params=[
                LLMTestCaseParams.ACTUAL_OUTPUT,
                LLMTestCaseParams.TOOLS_CALLED
            ]
        )
    ]
)
def agent(input: str):
    tools_called = [
        ToolCall(name="WebSearchTool"),
        ToolCall(name="QueryTool")
    ]
    result = (
        "We offer a 30-day full refund at no extra cost. "
        "(Invoked tools: WebSearchTool, QueryTool)"
    )
    update_current_span(
        test_case=LLMTestCase(
            input=input,
            actual_output=result,
            tools_called=tools_called
        )
    )
    return result

evaluate(
    goldens=Golden(input="What if these shoes don't fit?"),
    observed_callback=agent
)
```

# My suggestions for evaluations

## 1. General G-Eval

**G-Eval**

*In some sense it is G-Eval for Custom Agent*

For a qualitative assessment of the answer, we use G-Eval (LLM-as-judge, GPT-4/other strong reviewer). Let's give it: context (request + tool log + final answer) and criteria (e.g., factuality, relevance, actionability). It will return a normalized score (0–1) or a short CoT with a total.

1. Input
- `user_query`
- `tool_log` (structured): sequence {tool_name, params, response_status, response_summary} 
- `assistant_final_answer` 
- optional: `context_history` 

2. Criteria
- Coherence: the collective quality of all sentences in the actual output
- Relevance: how much the answer corresponds to `user_query` and `restrictions` (budget, dates).
- Factuality / Groundedness: whether  the statements in the answer are supported by logs/tools or well-known facts.
- Actionability / Tool correctness: whether specific actions (links, parameters) are proposed and whether they are consistent with `tool_log`. 

So here basically one LLM-as-a-judge call will evaluate the quality of the answer, its relevance and factual correctness of the tools called. This variant is easy and fast to implement, the only here is writing really good prompt. Though the task is extensive and hard, such models as GPT4 and bigger and better models have to handle it.

## 2. G-Eval + Task Completion

**G-Eval**

For a qualitative assessment of the answer, we use G-Eval (LLM-as-judge, GPT-4/other strong reviewer). Let's give it: context (request + tool log + final answer) and criteria (e.g., factuality, relevance, actionability). It will return a normalized score (0–1) or a short CoT with a total.

1. Input
- `user_query`
- `assistant_final_answer` 
- optional: `context_history` 

2. Criteria
- Coherence: the collective quality of all sentences in the actual output
- Relevance: how much the answer corresponds to `user_query` and `restrictions` (budget, dates).
- Factuality / Groundedness: whether  the statements in the answer are supported by logs/tools or well-known facts. ?

Here G-Eval will evaluate only the quality and relevance of the output.

**Task Completion**

1. Input
- `user_query`
- `tools_called` 
- `actual_output`

2. Criteria
- TaskCompletionMetric

Here we can divide different aspects of evaluation to 2 different methods and make evaluation more reliable. But here is a lot of concerns: 
- a lot of not-certainty on the implementation of task completion
- task completion should be better implemented as LLM as a judge -> +1 call -> more resources

# Final words

So basically we can make evaluation more reliable using two-stage evaluation (maybe not :) ), but I think we will loose more then we will gain: time to implement and debug and refactor task completion to work correctly, +1 call to LLM - time, money etc. 

That`s why I would suggest to start with General G-Eval.