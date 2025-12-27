# Obsidian Note Structurer (n8n + LLM)

## Overview

This project contains an n8n workflow that automatically converts unstructured Obsidian notes into well structured, readable Markdown notes using a large language model.

The workflow watches a folder containing raw notes, processes newly created or modified files, and produces structured output suitable for long term knowledge management in Obsidian.

The focus of this project is on workflow design, LLM prompt usage, and automation reliability rather than UI or plugin development.

## Purpose

The goal is to reduce friction between capturing rough ideas and maintaining a clean, structured Obsidian knowledge base.

Specifically, the workflow aims to:

- Generate meaningful note titles from unstructured text
- Rewrite raw notes into clear, logically structured Markdown
- Improve readability using headings, lists, and formatting
- Optionally expand or clarify ideas present in the original note
- Persist the processed note in a target Obsidian folder

This is intended for personal knowledge management, research notes, and technical note taking.

---

## High Level Architecture

The workflow follows a simple, linear architecture:

1. **Trigger**  
   Detects file creation or modification in a designated notes folder.

2. **Preprocessing**  
   Reads the raw note content and prepares the prompt input.

3. **LLM Processing**  
   Sends the note content to a configurable LLM with an instruction prompt that:
   - Infers a suitable title
   - Structures the content
   - Preserves original meaning while improving clarity

4. **Postprocessing**  
   Extracts title and formatted Markdown from the LLM response.

5. **Storage**  
   Writes the processed note to the target Obsidian directory.

The workflow is intentionally minimal and easy to extend.

---

## LLM Usage

- **Model**: User configurable via n8n credentials and node settings
- **Prompting**: Instruction based prompting with explicit formatting constraints
- **Input**: Full raw note text
- **Output**: Markdown formatted note with inferred title

No fine tuning or retrieval augmentation is used in the current version. The workflow is model agnostic and works with any chat style LLM supported by n8n.

---

## How to Use

1. Import the workflow JSON into n8n.
2. Configure the file trigger node to point to your raw Obsidian notes folder.
3. Configure LLM credentials and select a model.
4. Adjust the prompt if desired.
5. Activate the workflow.

Once active, new or modified notes will be processed automatically.

---

## Limitations

- No Retrieval Augmented Generation. The LLM has no access to existing notes.
- Output quality depends strongly on prompt design and model choice.
- Long notes may exceed token limits depending on the selected model.
- No semantic deduplication or cross note linking is performed.
- Error handling is minimal and intended for personal use.

---

## Possible Improvements

- Add retrieval from existing Obsidian notes (RAG)
- Add structured logging and execution metadata
- Add optional dry run mode
- Add prompt versioning
- Add example inputs and outputs

---

## Motivation

This project exists as a practical demonstration of:

- LLM powered automation
- Workflow orchestration using n8n
- Prompt driven text transformation
- Designing small, focused systems with clear boundaries

It is intentionally small, readable, and extensible.
