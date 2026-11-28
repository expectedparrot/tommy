# Tommy workflow guide

Define the sales skill to practice, a scorecard with observable behaviors and the buyer’s role. Decide whether a specific deal supplies context. Keep coaching criteria fixed when comparing a learner’s attempts.

For an enterprise pricing practice, initialize the workspace and import the example scorecard.

```bash
tommy init demo --name "Sales practice"
cd demo
tommy scorecard add ../examples/enterprise-pricing/scorecard.json
tommy agent next
```

Prepare and preview the practice before delivery. After each attempt, retain its transcript and scorecard. Require a transcript passage for each coaching point, then compare the same behavior across attempts.

[Package setup and reference](README.md)
