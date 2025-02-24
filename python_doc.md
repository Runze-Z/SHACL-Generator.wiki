# Python Script: SHACL-Generator Technical Documentation
## Core Functionality Overview

This script implements a three-stage workflow for automated SHACL constraint generation, combining natural language processing with semantic web technologies. The system guides users through an interactive GUI built with Tkinter, converting unstructured descriptions into standardized SHACL-Turtle documents. At its core lies the integration of OpenAI's GPT model with Schema.org ontology, enabling contextual understanding of domain-specific requirements.

The OpenAI interaction module maintains conversational continuity through a structured history mechanism. When processing input like "A hospital must have emergency departments with at least 5 doctors per department," the system constructs multi-layered prompts containing Schema.org examples and validation rules. The OpenAIClient class implements intelligent retry logic, automatically reattempting failed API calls up to 3 times with 5-second intervals, ensuring reliable operation under network instability.

## Technical Implementation Details

### Phase-Driven Processing Architecture

The system employs state-controlled progression through three critical stages:

- Entity Recognition Phase: Analyzes input text through carefully engineered prompts containing Schema.org class hierarchies. For example, the term "medical staff" gets mapped to schema:MedicalStaff through GPT-4's contextual analysis, using regular expressions (r'- (\w+):') to extract normalized class names.
- Property Association Phase: Generates secondary queries based on identified entities, deriving Schema.org properties like schema:numberOfEmployees through template-based prompts. The system enforces strict ontology compliance by cross-referencing Schema.org's official definitions.
- Constraint Synthesis Phase: Constructs SHACL documents with automated namespace management, ensuring proper prefix declarations (@prefix schema:) and Turtle syntax compliance through multiple validation layers.

### Adaptive Validation System

The dual-layer validation pipeline combines syntactic and semantic checks:

- Preprocessing Cleanse: Removes non-Turtle characters using regex patterns (re.sub(r'[^@;\w\s:...]') and standardizes document formatting
- Semantic Verification: Leverages rdflib.Graph for RDF parsing and pyshacl.validate() for SHACL rule enforcement
- Autocorrect Mechanism: Generates baseline SHACL templates through auto_correct_shacl() when validation fails, maintaining minimum functional constraints like sh:minCount

## User Interface Dynamics

The Tkinter-based GUI implements responsive design principles:

- Multi-stage Navigation: Uses current_step state tracking to manage transitions between input, entity selection, and SHACL generation interfaces
- Contextual Feedback: The "Give Feedback" button activates a dialog (simpledialog.askstring()) for iterative prompt refinement, creating closed-loop optimization
- Content Management: Implements dynamic widget handling through clear_window() to ensure clean state transitions between processing phases

