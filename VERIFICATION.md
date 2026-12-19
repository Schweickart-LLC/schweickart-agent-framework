# Verify agent handoffs

Use fictional data. Start from a fresh copy and record the version tested.

## Baseline

Score the same fictional review task three times. Define a pass in advance. For example, require the correct total, a source for every line and escalation of missing evidence.

## Expected result

Paste the following rows into the lab.

```text
1,Reviewer,pass,5,0.01
2,Reviewer,fail,7,0.02
3,Reviewer,error,9,0.03
```

Expect 50% accuracy, 66.7% reliability, seven seconds on average and $0.06 per pass.

## Change one assumption

Change error to fail. Reliability rises to 100% while accuracy falls to 33.3%. A model can finish a task and still get it wrong. Record the reviewer decision separately. These are synthetic scores, not live agent telemetry.

[Open agent performance lab](https://davidschweickart.github.io/schweickartequipment/projects/agent-performance-lab/)
