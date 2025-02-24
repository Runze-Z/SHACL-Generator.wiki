# Project Overview
This application is an interactive Python program built with Tkinter that automatically generates SHACL (Shapes Constraint Language) constraints in Turtle syntax from a natural language use case description. It leverages Large Language Models (LLMs) such as GPT-4o, along with online resources (e.g., Schema.org), to extract types, properties, relationships, and constraints. The process is divided into three phases with integrated user feedback to refine the final output.

## Introduction
Creating SHACL constraints manually can be both challenging and time-consuming. Manual modeling is error-prone, especially for developers and students. This project aims to automate the generation of SHACL constraints by:
- Extracting relevant entities (e.g., Person, Organization, Car) from natural language use cases,
- Identifying appropriate properties and relationships,
- Converting the extracted information into valid SHACL constraints in Turtle syntax.

The approach employs a step-by-step process using GPT-4o for high precision and stability, and integrates user feedback at each phase to further improve the results.
