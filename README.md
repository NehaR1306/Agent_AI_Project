Agentic AI Report Generation System

An Agentic Multi-Agent AI framework that transforms natural language questions into SQL queries, performs automated data analysis, generates visualizations, and produces professional PDF reports.

This project demonstrates how AI agents collaborating in a workflow can automate complex data analysis and reporting tasks.

Project Description

The system allows users to ask questions in natural language such as:

“Show the top 5 customers with the highest account balance.”

After receiving the query, the system automatically performs the following tasks:

Converts the question into a SQL query

Executes the query on the database

Processes and analyzes the retrieved data

Generates charts for better visualization

Creates a structured PDF report

Displays the results through an interactive dashboard

System Architecture

The application follows a multi-agent workflow architecture, where each agent performs a specific task in the pipeline.

User Question
      ↓
Planner Agent
      ↓
Query Agent
      ↓
SQL Validator Agent
      ↓
Analysis Agent
      ↓
Chart Generation Agent
      ↓
PDF Report Agent

Each agent collaborates with the others to complete the full analysis and reporting process.

Agents Used in the System
Planner Agent

Determines the sequence of steps required to answer the user’s query.

Query Agent

Transforms natural language queries into executable SQL statements.

SQL Validator Agent

Validates and corrects SQL queries to ensure they are safe and executable.

Analysis Agent

Processes query results and extracts meaningful insights from the data.

Chart Agent

Creates visual charts and graphs from the analyzed results.

PDF Agent

Generates a comprehensive PDF report that includes:

User query

Data insights

Visual charts

Summary of findings

Technology Stack

The project is built using the following technologies:

Python

LangGraph

Groq LLM API

Streamlit

SQLite

Pandas

Matplotlib

ReportLab

Project Directory Structure
Report Generation Agent
│
├── agents
│   ├── base_agent.py
│   ├── planner_agent.py
│   ├── query_agent.py
│   ├── sql_validator_agent.py
│   ├── analysis_agent.py
│   ├── chart_agent.py
│   ├── pdf_agent.py
│   └── workflow_graph.py
│
├── streamlit_app.py
├── requirements.txt
├── README.md
└── .gitignore
