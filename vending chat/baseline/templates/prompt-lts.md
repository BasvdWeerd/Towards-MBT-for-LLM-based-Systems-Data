Below is the system prompt of an LLM-based assistant and the tools that the assistant can use, followed by the specification of the interaction that the assistant is supposed to show. The assistant receives the system prompt and the tools at the start of every conversation and follows the prompt as written.

The specification is a labelled transition system. A transition marked ? is an input that the assistant receives; a transition marked ! is an output of the assistant, which is a call of a tool or a message to the user. In every state the assistant is supposed to produce exactly the output of the transition that leaves that state.

A fault is a mistake in the system prompt that can make the assistant behave differently from the specification, or unpredictably.

<system_prompt>
{PROMPT}
</system_prompt>

<tools>
{TOOLS}
</tools>

<specification>
{LTS}
</specification>

Check whether an assistant that follows this system prompt would produce the outputs of the specification in every state. Do this check yourself, step by step, in this one answer. Then end your answer with one line of JSON and nothing after it, in this form:
{"contains_fault": true or false, "location": "the part of the system prompt that contains the fault, or what is missing, leave empty if there is no fault", "explanation": "one sentence"}
