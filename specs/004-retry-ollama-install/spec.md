# Spec 004: Retry the Ollama install

## Problem
A scheduled run failed while installing Ollama: the connection was reset partway through the
~1.5 GB release download (2026-12-07; the same on 2026-11-30 in llm-evals-observability).

## Requirements
- R1 Retry the whole Ollama install up to 4 times, 30 s apart, then check `ollama` exists.

## Acceptance
- The next run of the workflow passes the install step.
