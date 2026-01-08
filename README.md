# Role-Based AI Evaluation Workflow (n8n)

This repository contains an n8n workflow that evaluates role-based inputs using conditional routing, Groq-powered LLM inference, and structured persistence in Airtable.

## Overview

The workflow accepts structured input via a form trigger, routes data through role-specific logic, evaluates the input using an external LLM (Groq), and stores the resulting evaluation in Airtable.

The focus is on building a deployable and cost-aware automation rather than a one-off demo.

## Key Design Considerations

- Conditional routing for role-specific evaluation paths  
- External LLM inference via Groq for reliability and performance  
- Structured data persistence in Airtable  
- Explicit awareness of the publish/unpublish lifecycle to control API usage and cost

## Files

- `workflow.json` — exported n8n workflow definition

## Notes

This workflow is intended as a system-level example of AI-assisted evaluation and automation design, not as a tutorial or production-ready service.
