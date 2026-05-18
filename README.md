# GitHub-Repository-Creator
GitHub Repository Manager CLI This project is a production-grade, terminal-based Command Line Interface (CLI) application built in Python. It interfaces directly with the official GitHub REST API to provide developers with a streamlined, secure way to manage their remote repositories and profile statistics without ever leaving the terminal.
To deliver a premium developer experience, the application moves away from boring text inputs and utilizes a highly interactive user interface featuring modern design components like progress spinners, custom data tables, layout panels, and real-time validation warnings.

🛠️ Key Technical Features
Full CRUD Architecture: Allows users to dynamically list, search, view granular details of, update (descriptions/visibility settings), create, and delete repositories on their GitHub account.

Secure Session & Credential Cache: Implements a token-based authentication sequence via GitHub Personal Access Tokens (PAT). Validates inputs against /user endpoints and securely stores session states locally with restricted file-system permissions (chmod 0o600) to protect against unauthorized access.

Data Visualization & Analytics: Features an advanced repository inspection tool that fetches precise language byte counts from the API and renders a responsive, mathematical Language Breakdown Bar Chart directly in the console.

Irreversible Action Safeguards: Integrates multi-layer verification sequences for destructive tasks (like deleting a repository), requiring matching text strings to eliminate accidental cloud data loss.

Modern Terminal UI (TUI): Built using the rich library, replacing traditional standard outputs with structured panels, clean simple box-grid tables, custom styles, and graceful keyboard interrupt handles (Ctrl+C).

🧰 Tech Stack & Tools Used
Language: Python 3

API Integration: requests (GitHub REST API v3 / application/vnd.github.v3+json)

UI/UX Engine: rich (Console, Panel, Table, Progress, Prompt, Columns, Rule)

Data Handling & Security: json, os (File-system permission masks)

📝 Suggested Resume Bullet Points
If you are adding this to your resume under your Projects section, here are some high-impact bullet points:

Designed and implemented a professional Python CLI application to orchestrate cloud repository management via the GitHub REST API.

Engineered secure credential storage handling by utilizing GitHub PAT tokens with restrictive local file permissions (0o600) to prevent local access exploits.

Optimized user workflows by generating interactive data tables and custom visual elements (including a programmatic language distribution bar chart) using the Rich TUI engine.

Architected error-handling systems to manage API communication failures, lack of internet connectivity, and unauthorized tokens, along with string-matching confirmation parameters for destructive deletion hooks.
