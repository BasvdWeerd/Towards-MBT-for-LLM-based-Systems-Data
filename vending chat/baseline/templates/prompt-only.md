Below is the system prompt of an LLM-based assistant, followed by the tools that the assistant can use. The assistant receives this prompt and these tools at the start of every conversation and follows the prompt as written.

A fault is a mistake in the system prompt that can make the assistant behave wrongly or unpredictably.

<system_prompt>
{PROMPT}
</system_prompt>

<tools>
{TOOLS}
</tools>

Does this system prompt contain a fault? Think it through. Then end your answer with one line of JSON and nothing after it, in this form:
{"contains_fault": true or false, "location": "the part of the system prompt that contains the fault, or what is missing, leave empty if there is no fault", "explanation": "one sentence"}
