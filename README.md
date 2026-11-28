# Advanced-MCP-Security-System

<p align="center">
  <img src="https://img.shields.io/badge/PYTHON-3.11-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python 3.11"/>
  <img src="https://img.shields.io/badge/MCP-MODEL_CONTEXT_PROTOCOL-20232A?style=for-the-badge&logo=protocols.io&logoColor=white" alt="Model Context Protocol"/>
  <img src="https://img.shields.io/badge/FASTMCP-SERVER-0F766E?style=for-the-badge" alt="FastMCP"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/OPENAI-GPT--4o--mini-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI GPT-4o-mini"/>
  <img src="https://img.shields.io/badge/GRADIO-INTERFACE-F97316?style=for-the-badge&logo=gradio&logoColor=white" alt="Gradio"/>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/ASYNCIO-ASYNC_PYTHON-3776AB?style=flat-square&logo=python&logoColor=white" alt="Asyncio"/>
  <img src="https://img.shields.io/badge/JSON-CONFIGURATION-111827?style=flat-square&logo=json&logoColor=white" alt="JSON"/>
  <img src="https://img.shields.io/badge/STDIO-MCP_TRANSPORT-475569?style=flat-square" alt="STDIO transport"/>
</p>
<p align="center">
  <sub><b>CORE</b> · Python · MCP · FastMCP &nbsp;&nbsp; <b>AI</b> · OpenAI &nbsp;&nbsp; <b>UI</b> · Gradio</sub>
</p>

Permission-Based Access Control, Risk Assessment & Human-in-the-Loop Security for AI Agents

An AI-powered Model Context Protocol (MCP) security system designed to control how AI applications interact with tools and resources. It implements permission-based access control, risk classification, user approval workflows, and audit logging to make AI tool execution more transparent and controlled.

The project integrates Python, MCP, FastMCP, Gradio, and OpenAI GPT-4o-mini to demonstrate how security policies can be incorporated into AI-powered applications.



## Project Overview

As AI agents become increasingly capable of interacting with external tools, files, and systems, controlling what they can access and execute becomes essential.

This project addresses that challenge by introducing a permission-aware MCP architecture that evaluates tool execution requests before allowing them to proceed.

It consists of four interconnected components:

1. Permission-Aware MCP Server: Provides tools with different risk levels.
2. Base Permission Client: Handles permission enforcement, MCP communication, and audit logging.
3. GUI Client Application: Provides an interface for managing permissions and monitoring operations.
4. AI Host Application: Integrates an LLM to interact with MCP tools while respecting permission policies.

The system demonstrates how human oversight and structured security policies can improve the safety and accountability of AI tool execution.



## System Architecture

                 USER
                   |
          +--------+--------+
          |                 |
     GUI CLIENT         AI HOST APP
      (Gradio)         (Gradio + OpenAI)
          |                 |
          +--------+--------+
                   |
          BASE PERMISSION CLIENT
                   |
          +--------+--------+
          |                 |
    Permission Engine   Audit Logging
          |                 |
          +--------+--------+
                   |
          MCP SERVER (FastMCP)
                   |
          +--------+--------+
          |        |        |
       Tools   Resources  Prompts
          |
    +-----+------+--------+
    |     |      |        |
   Read  Write  Delete  Execute
    |     |      |        |
   LOW  MEDIUM  HIGH   CRITICAL



## Key Features

1. Permission-Based Access Control

Implements a three-level permission system to determine whether an MCP tool can execute.

Policy	Behaviour
allow	Executes the tool automatically.
deny	Blocks the tool execution.
ask	Requires user approval before execution.

The system also supports argument-specific permission rules, allowing different policies for different tool arguments.

2. Risk Assessment

Each operation is classified according to its potential impact.

Risk Level	Operation	Description
LOW	read_file	Reads files without modifying data.
MEDIUM	write_file	Modifies or creates files.
HIGH	delete_file	Performs destructive file operations.
CRITICAL	execute_command	Simulates system command execution.

This classification helps communicate the potential impact of operations before execution.

3. Human-in-the-Loop Approval

Sensitive operations can require explicit user approval.

For example:

* Reading a file can execute automatically when permitted.
* Writing a file can request approval.
* Deleting a file can be blocked by policy.
* Simulated command execution is classified as critical risk.

The AI host supports approval and cancellation through conversational responses.

4. Audit Logging

The system maintains timestamped records of permission decisions and operations.

Audit logging helps with:

* Monitoring tool execution.
* Tracking permission decisions.
* Investigating unexpected behaviour.
* Understanding approval requests.
* Maintaining an operation history.

Logs are stored in data/audit.log.

5. GUI Permission Management

The Gradio-based client provides four interactive tabs:

* Tools: Discover and execute available MCP tools.
* Resources: List and read MCP resources.
* Prompts: Discover and retrieve prompt templates.
* Permissions: Configure access policies and inspect audit logs.

6. AI-Powered MCP Integration

The AI host integrates OpenAI GPT-4o-mini to:

* Understand user instructions.
* Discover available MCP tools.
* Select appropriate tools through function calling.
* Assess operation risk.
* Apply permission checks before tool execution.
* Handle approval and cancellation responses.



## Technology Stack

Technology	Purpose
Python	Core programming language
Model Context Protocol (MCP)	Communication between AI clients and tools
FastMCP	MCP server development
OpenAI GPT-4o-mini	AI-powered tool interaction
Gradio	Interactive user interfaces
JSON	Permission configuration and structured data
Asyncio	Asynchronous execution
Python Logging / File I/O	Audit trail and persistent storage



## Project Structure

Advanced-MCP-Security-System/
│
├── data/
│   ├── permissions.json
│   └── audit.log
│
├── mcp_permission_server.py
│
├── mcp_permission_client_base.py
│
├── mcp_permission_client_app.py
│
├── mcp_permission_host_app.py
│
├── .env
├── .gitignore
└── README.md

File Descriptions

File	Responsibility
mcp_permission_server.py	Defines MCP tools, resources, and security prompts.
mcp_permission_client_base.py	Implements permission checking, MCP communication, and audit logging.
mcp_permission_client_app.py	Provides the graphical permission management interface.
mcp_permission_host_app.py	Implements the OpenAI-powered MCP host application.
data/permissions.json	Stores permission policies.
data/audit.log	Stores operation and permission records.

⸻

⚙️ Installation and Setup

1. Clone the Repository

git clone https://github.com/SamuelOlagbenro/Advanced-MCP-Security-System.git
cd Advanced-MCP-Security-System

2. Create a Virtual Environment

python3.11 -m venv mcp_security_env

Activate the environment:

Windows

mcp_security_env\Scripts\activate

Linux / macOS

source mcp_security_env/bin/activate

3. Install Dependencies

pip install mcp==1.16.0 fastmcp==2.12.5 gradio==5.49.1 openai==2.6.1

4. Configure OpenAI API Key

Create a .env file or configure your API key as an environment variable.

export OPENAI_API_KEY="your_openai_api_key"

For Windows PowerShell:

$env:OPENAI_API_KEY="your_openai_api_key"

The AI host uses the OpenAI API for LLM-powered interactions.

5. Create the Data Directory

mkdir data

The application uses this directory for permission configuration and audit logging.



## Running the Applications

The project provides two independent interfaces.

A. Launch the GUI Client

python mcp_permission_client_app.py mcp_permission_server.py

Open:

http://127.0.0.1:7863

Use this interface to manage permissions, inspect available tools, access resources, retrieve prompts, and monitor audit logs.

B. Launch the AI Host Application

python mcp_permission_host_app.py mcp_permission_server.py

Open:

http://127.0.0.1:7864

Interact with the AI assistant using natural language to test permission-aware MCP tool execution.



## Example Usage

Scenario 1: Reading a File

User Request:

Read the contents of test.txt

Permission:

{
  "read_file": "allow"
}

Expected Behaviour: The system executes the operation automatically and returns the file contents.

Scenario 2: Writing a File

User Request:

Create a file called greeting.txt
with the content Hello World.

Permission:

{
  "write_file": "ask"
}

Expected Behaviour: The application requests approval before executing the operation.

The user can respond:

Yes

The operation proceeds after approval.

Scenario 3: Deleting a File

User Request:

Delete test.txt

Permission:

{
  "delete_file": "deny"
}

Expected Behaviour: The operation is blocked and the decision is recorded in the audit log.



## Security Considerations

This project demonstrates important security patterns for AI-powered tool execution.

However, it is an educational prototype rather than a production-hardened security platform.

Some important considerations for further development include:

* Implementing server-side permission enforcement.
* Preventing directory traversal and unauthorized file access.
* Integrating actual MCP elicitation with structured user input and validation.
* Improving approval-state management.
* Adding authentication and authorization.
* Implementing secure audit-log storage and access controls.
* Adding automated security and integration tests.

Important: System command execution is simulated and does not execute actual operating-system commands.



## Learning Outcomes

Through this project, I explored and implemented:

* MCP server and client architecture.
* Permission-based access control.
* Risk classification for AI tool execution.
* Argument-specific permission policies.
* Human-in-the-loop approval workflows.
* Asynchronous Python programming.
* OpenAI function calling and MCP integration.
* Audit logging and security monitoring.
* Building interactive AI applications with Gradio.



## Future Improvements

Potential improvements include:

* Full implementation of MCP elicitation using structured JSON schemas.
* Role-Based Access Control (RBAC).
* OAuth 2.0 authentication.
* More advanced context-aware risk assessment.
* Docker-based deployment.
* Persistent database-backed audit logging.
* Automated security testing.
* Support for additional MCP servers and AI models.



👨‍💻 Author

Samuel Olagbenro

Data Scientist | AI/ML Engineer | Generative AI & Agentic AI

Interested in building intelligent, secure, and scalable AI systems.

* GitHub: https://github.com/SamuelOlagbenro
* LinkedIn: https://www.linkedin.com/in/samuel-olagbenro



⭐ If you find this project useful, consider giving the repository a star!

