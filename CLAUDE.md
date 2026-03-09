# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Purpose 
This repository is a central repository of all dbt model contracts for different projects. It should only contain YAML files detailing model definitions

## Repository Structure

Sub-folders within the project represent different projects

- `project_apollo/` — A common data model that rationalizes and standardizes client ERP data into a standard set of objects.

## Languages 
- Jinja-yml
- YAML
- YML

## Standards
All models must contain the following completed properties:
    - name
    - description
    - data_type
    - A unique test on either the top-level model or on a column representing the business key
    - Relationship tests for any columns suffixed with "_key" that isn't the business key
    