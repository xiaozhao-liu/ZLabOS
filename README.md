# ZLabOS

ZLabOS is modular software for an autonomous materials laboratory. It is
designed to connect planning, synthesis, characterization and data analysis in
an iterative plan–make–measure–analyze loop. ZLabOS follows a human-on-the-loop
strategy [1]: automation and AI carry out the routine work, while researchers
oversee the process, contribute domain knowledge and step in when needed.

## Status

ZLabOS is in development.

## Architecture

| Layer | Role |
|---|---|
| Planning | Turns a research objective and prior knowledge into an experiment plan |
| Orchestration | Coordinates samples, instruments and researchers across the workflow |
| Device control | Provides a common interface to synthesis, sample-handling and characterization instruments |
| Data | Links samples, methods, measurements and results |
| Analysis | Interprets measurements and evaluates data quality and uncertainty |
| AI | Supports literature mining, prediction and data interpretation |
| Agentic discovery | Uses AI agents to propose experiments, run approved ones through the orchestration layer and learn from the results |

## Design principles

- **Modular:** each module runs on its own or as part of a workflow.
- **Human on the loop:** instruments and researchers share one workflow, so
  expert judgment and manual steps are part of the design.
- **Reconfigurable:** instruments can be added or replaced without redesigning
  the workflow.
- **Robust:** errors are detected and reported, and the sample and instrument
  state is checked before work resumes.
- **Traceable:** every result stays linked to its sample, method and original
  data.

## Versions

- [2026-12-23] First draft created.

## Reference

[1] Liu, X., Ouyang, B. & Zeng, Y. Balancing autonomy and expertise in
autonomous synthesis laboratories. *Nature Computational Science* **5**, 92–94
(2025). https://doi.org/10.1038/s43588-025-00769-x

## Credits

Developed and maintained by Xiaozhao Liu | https://github.com/xiaozhao-liu/ZLabOS
Zeng Group: https://www.yan-zeng.com/ (PI: Dr. Yan Zeng)
