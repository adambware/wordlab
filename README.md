# Metrics Branch

This orphan branch stores AI agent system metrics as append-only JSONL files.

## Files

- `metrics/llm_calls.jsonl` - LLM API call metrics (tokens, latency, cost)
- `metrics/runs.jsonl` - Workflow execution metrics

## Structure

Each line is a valid JSON object. The first line in each file documents the schema.

## Updates

Metrics are appended by automated workflows and merged to main weekly.
