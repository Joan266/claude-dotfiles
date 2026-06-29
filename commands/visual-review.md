Run an automated visual review of the frontend.

Steps:
1. Check if a `review` script exists in `package.json`. If not, tell the user they need to set up Playwright screenshots first.
2. Run `npm run review` to capture screenshots via Playwright.
3. Find all `.png` files in the `screenshots/` directory.
4. Read ALL screenshots using the Read tool.
5. Analyze each screenshot for visual issues. Check for:
   - Text overlap, truncation, or illegible labels
   - Contrast issues (text too faint against background)
   - Alignment problems (grid, labels, indicators)
   - Data correctness (wrong status, inconsistent info)
   - Spacing and layout consistency across views
   - Color semantics and accessibility
   - Hover/interaction states showing correct data
   - Grammar and i18n issues in labels
   - Edge cases (long text, empty states, extreme values)
6. Report findings in a table: | # | Severity (Bug/Visual/Minor) | Issue | Screenshot |
7. If there are bugs or visual issues, offer to fix them immediately.
