# Browser Automation & Agentic Browser

When asked to interact with or test web pages in a browser:

1. **Check if the browser is running**:
   Check if port 9222 is active (e.g. `curl -s http://localhost:9222/json/version`).
2. **If NOT running**:
   Ask the operator to start it by running `agentic-browser` in their terminal in the project directory. Do not try to start GUI applications directly inside the sandbox.
3. **If running**:
   Control the browser using `bremote`:
   - `bremote --snapshot`: Print accessibility tree with numeric element IDs.
   - `bremote --classes --snapshot`: Include element class names in snapshot.
   - `bremote --click <ID or SELECTOR>`: Click element by ID or CSS selector.
   - `bremote --type <ID or SELECTOR> "TEXT"`: Type text into element.
   - `bremote --press <KEY>`: Press key (e.g. `Enter`, `Tab`).
   - `bremote --js "EXPR"`: Evaluate JavaScript expression.
   - `bremote --dump`: Dump raw innerText of page.
   - `bremote --pw '.some_chained_command(...)'`: Playwright chained command.
   - Inspect `.dev-browser.log` in the current working directory to view browser console messages and errors.

# User Notifications

Use `notify-user [message]` to send progress updates to the operator.

- Send brief updates at key milestones or before long-running tasks.
- Notify when tasks complete or when operator intervention is needed.
- Keep notification messages concise and informative.
- Never include sensitive information (secrets, passwords, API tokens).

Example usage:
```bash
notify-user "Starting test suite execution"
notify-user "Finished refactoring auth module; all tests pass"
```
