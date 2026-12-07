# Data of the model-based testing experiments for LLM-based systems

Final collected data of the experiments of a master thesis on model-based testing (MBT) of LLM-based systems: prompts,
test suites, model settings, recorded traces, and the labels of the Judge LLM and of manual review.

Three systems: `vending MCP/`, `vending chat/` and `doc assistant/`. Each has a reference prompt and five faulty
prompts, `fault01` to `fault05`.

Licensed under [CC BY 4.0](LICENSE).

## Layout

```
collection.json              settings of the final collection: Ollama version, model and digest, runs, setups
settings/                    model definition (Modelfile), sampling settings, Ollama version lock, context-window test
baseline judge/              instructions of the Judge LLM for the prompt inspection answers
human review/                human labels and their comparison with the Judge LLM, one folder per review
<system>/                    vending MCP, vending chat, doc assistant:
  experiment.json            settings of the experiment
  lts_model.json             model of the system (states and transitions) the test suite is generated from
  environment/               tools and fixed inputs (doc assistant: scenarios)
  prompts/                   reference system prompt and Faulty/ fault01 to fault05
  test suite/                planned traces (GraphWalker model and generated traces)
  judge/                     Judge LLM instructions (vending chat, doc assistant; doc assistant also the value check)
  results/                   MBT experiment
    conversations/             one JSON file per execution
    test outcomes/outcomes.csv one row per execution
    settings/                  settings in force during the run (Modelfile, runtime, prompts, suite, seeds)
    assessment/thinking-on/    Judge LLM labels of the chat messages (vending chat, doc assistant)
  baseline/                  prompt inspection
    templates/                 the two instructions given to the model
    results/records/           one JSON file per request
    results/outcomes.csv, scored.csv   the answers and their scoring
    results/judge/thinking-on/ Judge LLM labels of the problems that the prompt inspection found
  side experiment/           (vending MCP only) the six prompt variants of the fault wording experiment:
                             prompts/ and results/ (conversations, test outcomes, settings)
```
