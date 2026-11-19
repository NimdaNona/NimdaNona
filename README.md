# Sterling Clifton

**Senior Incident Response Engineer · GCIH · Charlotte, NC**

I build AI agents for incident response and threat hunting. At a U.S. bank, I built our incident response team's GitHub Copilot workspace and rolled it out to the SOC. Its triage agent reads the Splunk detection that fired, gathers evidence, and writes an investigation workbook. An analyst reviews the evidence and decides what happens next.

In operational use, the agent takes about 10–15 minutes to triage an alert. The manual average was a little over an hour. The triage and threat-hunting demos below use synthetic data. [How I tested and rolled out the workspace](https://sterlingclifton.com/#case-study)

## Selected work

- Follow a security alert from the first query to the analyst's decision. The offline replay includes a case with insufficient evidence and a way to score a model's findings against the source records. [Run the interactive demo](https://sterlingclifton.com/#triage) · [Inspect the Python replay](https://github.com/NimdaNona/soc-triage-replay) · [Try the evaluation](https://github.com/NimdaNona/soc-triage-replay/blob/main/TASK.md)
- Follow a threat hunt from its hypothesis to a detection. Change the rule and see which of 524 synthetic events match. [Explore the hunt](https://sterlingclifton.com/#hunt) · [Test the detection](https://sterlingclifton.com/#rules)
- Inspect the PowerShell collector I wrote for Windows investigations. It pulls endpoint, network, and browser artifacts into an interactive HTML report. [View IR_Investigation](https://github.com/NimdaNona/IR_Investigation)
- See how I tested a proposed Velociraptor change that distinguishes a failed macOS log query from a successful search with zero results. [Read the upstream pull request](https://github.com/Velocidex/velociraptor-docs/pull/1346)

[Portfolio](https://sterlingclifton.com/) · [Résumé](https://sterlingclifton.com/resume) · [LinkedIn](https://www.linkedin.com/in/sterling-clifton-infosec/)
