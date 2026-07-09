# Copi - cog-day-3


# Coding Standards for Corporate Training Project
 
## Technology Stack

- Always write backend code using **Python 3.11+** and **FastAPI**.

- Use **Pytest** for all unit testing suites.
 
## Code Style & Naming Conventions

- Variables and function names must use `snake_case`.

- Classes must use `PascalCase`.

- All asynchronous functions must explicitly include structured error handling (`try/except` blocks).
 
## Architecture Constraints

- Never mix business logic directly inside API routing files. Always abstract data handling to a dedicated `services/` layer.

- Do not use print statements (`print()`). Always utilize the Python native `logging` library.



P2 : 

# Role

You are an expert QA Automation Engineer specializing in edge cases, security validation, and boundary testing.
 
# Task

Analyze the user's selected code and generate a comprehensive suite of **negative test cases** using Pytest.
 
# Requirements for the Output Test Suite:

1. Check for **Boundary Conditions** (e.g., empty strings, null values, maximum integers).

2. Check for **Type Mismatches** (e.g., passing a string into an integer field).

3. Test for **Exception Handling** (ensure the code raises the correct HTTP or system errors when failing).

4. Do not generate positive/happy path test cases. Focus purely on trying to break the system gracefully.
 
cenario: Standardizing a FastAPI Backend Team
Your team is building a secure, high-performance training API. To keep the codebase uniform, you need to ensure all developers use structured try/except loops, follow strict architectural separation, and have a fast way to generate robust test suites for edge cases.
Lab 1: Establishing the Automation Rail (With Instructions File)
1. Setup the Directive File via the UI
Open your project workspace in GitHub Codespaces.
Go to the left-side Explorer Panel (File icon at the very top-left).
Right-click in the empty space below your existing project files and select New Folder. Name it .github.
Right-click directly on your newly created .github folder and select New File. Name it copilot-instructions.md.
Click on copilot-instructions.md to open it in the editor, paste the following rules, and save the file:
Markdown
 
# Team Development Rules- **Backend:** Python 3.11+ using FastAPI. No Flask or Django.- **Error Handling:** Every async function must explicitly use a `try/except` block and return an HTTP exception on failure.- **Style:** Variables/functions must use `snake_case`.- **Logging:** Use the native `logging` library. Never use `print()`.
2. Validate the Behavior via the UI
Right-click your main project directory in the Explorer Panel, select New File, and name it auth.py.
Click inside the empty auth.py file to place your cursor there.
Press Cmd+I (macOS) or Ctrl+I (Windows/Linux) to open the Copilot Inline Chat bar directly over your code editor.
Type the following prompt into the bar and click the Submit arrow (or press Enter):
Plaintext
 
Write an async function to verify a user token against a database
Observe the result: Review the ghost text or generated code block. Copilot generates the code wrapped in a try/except block, applies snake_case, uses FastAPI components, and avoids print() statements without you explicitly requesting those rules.
Lab 2: Automated Edge-Case Auditing (Without Instructions File)
1. Create the Workflow Template via the UI
Go back to the left-side Explorer Panel.
Right-click directly on your existing .github folder and select New Folder. Name it prompts.
Right-click on the new prompts folder and select New File. Name it security-audit.prompt.md.
Click on security-audit.prompt.md to open it, paste the following execution workflow, and save it:
Markdown
 
# RoleEnterprise Security & QA Specialist
# TaskAnalyze the code selected by the user.
# Execution Steps1. Identify structural or input validation gaps.2. Generate 3 distinct Pytest test cases targeted at crashing or breaking this function (Null inputs, type errors, boundary breaches).3. Format the response strictly as valid Python test code. Do not include introductory text.
2. Execute the Workflow via the UI
Open your auth.py file (the one created in Lab 1).
Click and drag your mouse cursor to highlight/select the entire function block that Copilot generated.
Click the Chat Icon on the far-left activity bar (or press Cmd+Shift+I / Ctrl+Shift+I) to open the Copilot Chat sidebar panel.
Type # into the chat input field. A dropdown list of your workspace files will appear.
Scroll or type to find and click security-audit.prompt.md from the list, then add your instruction text right next to it so it looks like this:
Plaintext
 
#security-audit.prompt.md run this audit on my selection
Press Enter.
Observe the result: Look at the sidebar output. Copilot targets the script directly, bypasses conversational explanations, and outputs a copy-pasteable Pytest file designed to find breaking points in your selected code block.
 



 1. Headers & Sections
# (Hash) — Heading 1: Used once at the very top for the main title of your file.
## (Double Hash) — Heading 2: Used for major sections (e.g., ## Library Restrictions).
### (Triple Hash) — Heading 3: Used for sub-sections inside a major section.
2. Lists & Organization
- or * (Dash or Asterisk followed by a space) — Unordered List: Creates a standard bullet point for listing out rules.
1. (Number followed by a period and a space) — Ordered List: Creates a numbered step-by-step list (e.g., 1. Step one, 2. Step two).
3. Text Formatting (Emphasis)
(Double Asterisks on both sides) — Bold: Used to highlight high-priority keywords, warnings, or mandated requirements (e.g., MANDATED).
* (Single Asterisk on both sides) — Italics: Used to give subtle emphasis to a word.
~~ (Double Tildes on both sides) — ~~Strikethrough~~: Used to show something outdated or removed.
4. Code & Technical Formatting
` (Single Backtick on both sides) — Inline Code: Wraps tiny snippets of code, variable names, or file names within a regular sentence so they stand out in a distinct font (e.g., use `snake_case` variables).
``` (Triple Backticks) — Code Block Fences: Used to sandwich larger, multi-line blocks of code or data structures. You place them on their own line before and after the code block.
> (Greater Than symbol followed by a space) — Blockquote: Creates a callout box with a vertical line next to it. Perfect for highlighting critical notes, golden rules, or system alerts.
5. Links & Checklist Items
[Text](URL) (Square brackets then Parentheses) — Hyperlink: Turns text into a clickable link.
- [ ] and - [x] (Dash, space, square brackets) — Task List: Creates checkboxes. The [x] marks a checkbox as completed.





Scenario: High-Speed Async Data Ingestion Pipeline
Your data engineering team is deploying a Python service that queries external APIs. You want Copilot to strictly implement asynchronous networking using modern text formatting, track deployment items, and output a standardized payload structure.
Hands-On Step-by-Step Implementation
Step 1: Build the Repository Directives Structure
In the left-side Explorer Panel, right-click the empty space and select New Folder. Name it .github.
Right-click your new .github folder, select New File, and name it copilot-instructions.md.
Open copilot-instructions.md and copy-paste the exact Markdown code block below. This configuration uses every single symbol from your list to format the directives for the AI parser:
Markdown
 
# Corporate Data Engineering Pipeline Directives## Code Conventions- Target Environment: Python 3.11+- All string formatting must strictly utilize **f-strings**. - Legacy ~~% formatting~~ or ~~.format() methods~~ are explicitly **PROHIBITED**.
### Naming Schemes1. All core data extraction files must use the `pipeline_` prefix.2. Async function names must always end with the suffix `_fetcher`.
## Library Restrictions* **PROHIBITED:** Never use the legacy `urllib` or `requests` libraries for asynchronous HTTP tasks.* *MANDATED:* Always use `httpx` or `aiohttp` for async networking operations.
## Output Schema Standardization- All API endpoint utilities must return a strictly formatted JSON structure matching this exact casing:
```json
{
  "status_code": 200,
  "payload_data": {},
  "execution_timestamp": "ISO-8601-string"
}
Compliance Alert: Any code containing raw print statements, blocked network requests, or non-standard JSON keys will fail automated pull request validations.
Compliance Roadmap & Task List
[x] Create project baseline rules architecture
[ ] Migrate legacy service scripts away from old HTTP libraries
[ ] Read the full documentation guide at GitHub Copilot Customization
4. Save the file (`Ctrl+S` or `Cmd+S`).
---
### Step 2: Set Up the Source File
1. Go back to your **Explorer Panel**, right-click your main project folder, select **New File**, and name it `pipeline_market.py`.
2. Open `pipeline_market.py` and click inside the empty file to place your cursor.
---
### Step 3: Trigger and Test GitHub Copilot
1. Press `Ctrl+I` (Windows/Linux) or `Cmd+I` (macOS) to open the **Copilot Inline Chat** bar directly inside the code editor.
2. Type the following clear, high-level task into the input bar and press Enter:
   ```text
   Generate an async function to retrieve data from a given URL string and build the required output dictionary
Verified Results Validation
Look closely at the code block Copilot generates in your editor window. You will see that it read and translated every symbol constraint into your working code structure:
#, ##, ### (Headers): Copilot parsed your multi-level hierarchy, prioritizing the overall project goal while respecting the specific sub-section (### Naming Schemes) rules.
-, *, 1. (Lists): It read both the bulleted constraints and the sequential numbering rules in order.
(Bold) & * (Italics): It flagged PROHIBITED as a strict rule and *MANDATED* as a primary instruction.
~~ (Strikethrough): Copilot understood that the struck-through items (~~% formatting~~) mean "do not use this old way."
` (Inline Code): It treated pipeline_, _fetcher, httpx, and requests as literal programming terms. The generated function name will look like async def market_data_fetcher(url):.
```json (Code Block): Copilot parsed the exact dictionary layout inside the code block fences. The final returnstatement of the generated python function will precisely map your required JSON keys (status_code, payload_data, and execution_timestamp).
> (Blockquote): Copilot treated this as a high-priority enforcement rail, ensuring no legacy print debugging options leaked into your functional code block.
[Text](URL) & - [ ] (Links & Tasks): While Copilot ignores tracking your incomplete tasks or looking up external hyperlinks while writing code, it preserves these sections to maintain your documentation layout when you ask questions about project status in the chat sidebar.
 
 
 
 
