---
title: Dependency Review
model: claude-sonnet-5-6
include: ["**/requirements*.txt"]
maxBudgetPerRun: 0.30
---

These package versions are blocked in our company:

- num2words 0.5.15
- ctx 0.2.6

Report every requirements file that pins a blocked version, with the file and the line. If there is none, report success.
