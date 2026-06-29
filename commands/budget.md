# Weekly Budget Report

Run the budget tracker to see weekly token usage, cost estimates, and budget status.

## Steps

1. Run the budget tracker script:
   ```bash
   python ~/.claude/scripts/budget-tracker.py
   ```

2. Analyze the output and provide recommendations based on:
   - **Under 60%**: "Pace is healthy. Continue normally."
   - **60-80%**: "Past halfway. Consider using Sonnet for routine tasks, and leaving headroom for other team members."
   - **Over 80%**: "Near limit. Switch to Sonnet, reduce extended thinking, use /clear aggressively, and prioritize only essential tasks for the rest of the week."

3. If the user asks to adjust the budget, tell them to set these environment variables:
   - `CLAUDE_WEEKLY_BUDGET` — weekly budget in USD (default: 50)
   - `CLAUDE_BUDGET_WARN` — warning threshold as decimal (default: 0.6 = 60%)
   - `CLAUDE_BUDGET_ALERT` — alert threshold as decimal (default: 0.8 = 80%)

## Context
This tracks YOUR usage only (from local session files). It cannot see other users' usage on the same subscription. For shared subscriptions, coordinate a daily/weekly limit per person manually.
