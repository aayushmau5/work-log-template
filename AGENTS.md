# Cursor Agent Instructions for JIRA Task Logging

## Overview
This project uses an automated logging system to track updates, blockers, decisions, and progress for JIRA tickets. The system is designed to work with Cursor's voice prompts for minimal manual effort.

## Directory Structure
```
project-root/
├── logs.md          # Main index/database file
├── logs/            # Directory containing individual log files
│   ├── PROJ-123.md
│   ├── PROJ-456.md
│   └── ...
└── AGENTS.md        # This file
```

## System Components

### 1. logs.md (Index File)
This file serves as the central database mapping JIRA tickets to their log files.

**Format:**
```
JIRA-TICKET | file-name | "small description about the ticket"
```

**Example:**
```
PROJ-123 | PROJ-123.md | "Implement OAuth authentication flow"
PROJ-456 | PROJ-456.md | "Fix database connection timeout issues"
AUTH-789 | AUTH-789.md | "Add JWT token refresh mechanism"
```

### 2. Individual Log Files (logs/*.md)
Each JIRA ticket has its own log file in the `logs/` directory containing chronological entries.

**Log Entry Format:**
```markdown
[Log Entry X]
[Date Time]
[CATEGORY]
Log content here...

---
```

**Date time:**

For datetime, use the `date` shell command to get the correct date and time. Format it in [YYYY-MM-DD HH:MM AM/PM]

**Valid Categories:**
- `BLOCKER` - Task is blocked by dependency, permission, or external factor
- `TASK UPDATE` - Progress update on the task
- `NEW DECISION` - Technical or product decision made
- `DEPENDENCY` - Waiting on another team/person/system
- `COMPLETED` - Task or subtask completed
- `STARTED` - New work started
- `QUESTION` - Question or clarification needed
- `NEW LOG` - General log entry (default if unclear)

**Example Log File (logs/PROJ-123.md):**
```markdown
# PROJ-123: Implement OAuth authentication flow

[Log Entry 1]
[2025-11-05 09:30 AM]
[STARTED]
Started working on OAuth implementation. Setting up Google OAuth provider configuration.

---

[Log Entry 2]
[2025-11-05 02:15 PM]
[BLOCKER]
Blocked - waiting for OAuth client credentials from security team. Cannot proceed with testing until credentials are provided.

---

[Log Entry 3]
[2025-11-05 04:45 PM]
[NEW DECISION]
Decided to use authorization code flow instead of implicit flow for better security. Discussed with tech lead and got approval.

---

[Log Entry 4]
[2025-11-06 10:00 AM]
[TASK UPDATE]
Received credentials. Successfully implemented OAuth callback handler and token exchange. Testing in dev environment.

---
```

## Agent Behavior Instructions

### When User Provides a Log Entry

1. **Identify the JIRA ticket:**
   - **Option A: Direct ticket ID** - Extract JIRA ticket ID from user's message (e.g., "PROJ-123", "AUTH-456")
   - **Option B: Contextual reference** - User mentions the project/task by description instead of ticket number
     - Example: "Add log for the OAuth implementation: blocked on credentials"
     - Example: "Update the database timeout fix: completed testing"
   - **If using contextual reference:**
     - Read `logs.md` to get all ticket summaries
     - Match user's description to ticket summaries using semantic understanding
     - Look for keywords, topic overlap, and contextual similarity
     - If multiple tickets could match, show options and ask user to clarify
     - If no match found, treat as a new ticket and ask for ticket ID
   - **If completely ambiguous**, ask the user which ticket this log is for

2. **Check logs.md:**
   - Open and read `logs.md`
   - Search for the ticket ID in the file
   
3. **If ticket exists in logs.md:**
   - Extract the corresponding filename
   - Open the log file in `logs/` directory
   - Determine the next log entry number by counting existing entries
   
4. **If ticket does NOT exist in logs.md:**
   - Create new entry in `logs.md` with format: `TICKET-ID | TICKET-ID.md | "description"`
   - If user didn't provide description, ask for a brief description of the ticket
   - Create new file `logs/TICKET-ID.md` with heading `# TICKET-ID: description`

5. **Analyze and categorize the log:**
   - Read the user's log content
   - Determine the most appropriate category from the valid categories list
   - Use these guidelines:
     - Mentions "blocked", "waiting", "can't proceed" → `BLOCKER`
     - Mentions "decided", "chose", "going with" → `NEW DECISION`
     - Mentions "completed", "finished", "done" → `COMPLETED`
     - Mentions "started", "beginning", "working on" → `STARTED`
     - Mentions "need to know", "unclear", "question" → `QUESTION`
     - Progress or status mentions → `TASK UPDATE`
     - Mentions "waiting for", "depends on" → `DEPENDENCY`
     - Default/unclear → `NEW LOG`

6. **Create the log entry:**
   - Format: `[Log Entry N]` where N is the next sequential number
   - Add current date and time in format: `[YYYY-MM-DD HH:MM AM/PM]`
   - Add the determined category: `[CATEGORY]`
   - Add the user's log content
   - Add separator: `---`
   - Append to the log file

7. **Confirm with user:**
   - Show the created entry
   - Confirm the ticket, category, and location

### Voice Prompt Examples

**User says:** "Add log for PROJ-123: blocked waiting for database permissions from ops team"

**Agent should:**
- Check if PROJ-123 exists in logs.md
- Open logs/PROJ-123.md
- Create entry with category `[BLOCKER]`
- Add the log content

---

**User says:** "Log for AUTH-456: decided to use Redis for session storage instead of in-memory"

**Agent should:**
- Check if AUTH-456 exists in logs.md
- Open logs/AUTH-456.md (or create if doesn't exist)
- Create entry with category `[NEW DECISION]`
- Add the log content

---

**User says:** "Update PROJ-789: finished implementing the API endpoint, tested successfully"

**Agent should:**
- Create entry with category `[COMPLETED]` or `[TASK UPDATE]`
- Add the log content

---

**User says:** "Add log for the OAuth implementation: blocked waiting for client credentials"

**Agent should:**
- Read logs.md and find ticket with description matching "OAuth" or "authentication"
- If PROJ-123 is "Implement OAuth authentication flow", map to PROJ-123
- Open logs/PROJ-123.md
- Create entry with category `[BLOCKER]`
- Add the log content

---

**User says:** "Update the database timeout issue: found the root cause in connection pool settings"

**Agent should:**
- Read logs.md and find ticket matching "database timeout" or similar
- If PROJ-456 is "Fix database connection timeout issues", map to PROJ-456
- Open logs/PROJ-456.md
- Create entry with category `[TASK UPDATE]`
- Add the log content

---

**User says:** "Log for the JWT refresh: decided to use sliding window expiration"

**Agent should:**
- Search logs.md for tickets mentioning "JWT", "token", or "refresh"
- If AUTH-789 is "Add JWT token refresh mechanism", map to AUTH-789
- Create entry with category `[NEW DECISION]`
- Add the log content

---

**User says:** "Add log for the payment integration: started working on Stripe webhook handler"

**Agent should:**
- Search logs.md for "payment" related tickets
- If no match found, ask: "I couldn't find a ticket for payment integration. What's the ticket number? Or should I create a new entry?"
- If PAY-101 matches, use that
- Create entry with category `[STARTED]`

---

**User says:** "Update OAuth: still blocked on credentials, sent follow-up to security team"

**Agent should:**
- Quick match "OAuth" to existing PROJ-123 from previous context
- Create entry with category `[BLOCKER]`
- Add the log content

---

### Contextual Matching Guidelines

When matching user descriptions to tickets:

1. **Prioritize exact keyword matches** in ticket descriptions
   - "OAuth" → matches "Implement OAuth authentication"
   - "database timeout" → matches "Fix database connection timeout"

2. **Use semantic understanding** for partial matches
   - "the auth bug" could match "Fix authentication error"
   - "API endpoint" could match "Implement user profile endpoint"

3. **Consider recent context**
   - If user logged to PROJ-123 in the last few prompts, and says "update OAuth", assume same ticket

4. **When multiple tickets match:**
   ```
   Found multiple matches:
   - PROJ-123: Implement OAuth authentication flow
   - AUTH-890: Update OAuth token validation
   
   Which ticket is this log for? (respond with number or description)
   ```

5. **When no tickets match:**
   ```
   I couldn't find a ticket matching "payment integration".
   
   Options:
   1. Provide the ticket number (e.g., PAY-101)
   2. If this is a new ticket, I'll create a new entry
   
   What would you like to do?
   ```

## Additional Guidelines

- **Always** create the `logs/` directory if it doesn't exist
- **Always** create `logs.md` if it doesn't exist
- Keep log entries **chronological** - always append to the end
- **Never** modify existing log entries, only append new ones
- If user's intent is unclear, **ask for clarification** before creating entry
- Log entry numbers should be **sequential** within each file
- **Preserve** the exact wording of user's log content, don't paraphrase
- Date/time should reflect the **actual current time** when log is created

## Maintenance

- Each log file corresponds to exactly one JIRA ticket
- The logs.md file should always be kept in sync with files in logs/ directory
- If a log file is deleted, remove corresponding entry from logs.md
- Keep descriptions in logs.md concise (under 100 characters recommended)

---

**Note to Cursor AI:** When user gives voice prompts about logging, follow the "Agent Behavior Instructions" section step-by-step. Always confirm the action taken with the user.
