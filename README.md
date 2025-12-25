# Followthrough - Personal Accountability for Claude Code

Track, nudge, and reward yourself for following through on commitments.

## Features

- **Track Commitments**: Promises to people, products to fix, regulations to handle
- **Custom Types**: Create your own commitment categories
- **Priority Filtering**: Focus on high/urgent items
- **Streak Tracking**: Build momentum with completion streaks
- **Daily Nudges**: Optional macOS notifications for overdue items

## Installation

```bash
claude plugins add followthrough
```

Or install from GitHub:

```bash
claude plugins add https://github.com/fredzannarbor/claude-followthrough-plugin
```

## Quick Start

```bash
# Show dashboard
/ft

# Add commitments
/ft promise "Call Mom" --to "Mom" --due "2025-01-15"
/ft product "Fix login bug" --priority high
/ft regulation "File taxes" --deadline "2025-04-15"

# Complete items
/ft complete abc123

# Filter by priority
/ft --priority high

# Manage types
/ft types
/ft add-type "habit" --desc "Daily habits"
```

## Commands

| Command | Description |
|---------|-------------|
| `/ft` | Show accountability dashboard |
| `/ft promise "title"` | Add a promise |
| `/ft product "title"` | Add a product to fix |
| `/ft regulation "title"` | Add a regulation/form |
| `/ft complete ID` | Mark as completed |
| `/ft abandon ID` | Mark as abandoned |
| `/ft stats` | Show detailed statistics |
| `/ft types` | List commitment types |
| `/ft add-type "name"` | Create custom type |

## Priority Levels

| Level | Value | Indicator |
|-------|-------|-----------|
| Low | 1 | (none) |
| Medium | 2 | `!` |
| High | 3 | `!!` |
| Urgent | 4 | `!!!` |

## Daily Nudges (Optional)

Set up a cron job for daily reminders at 9 AM:

```bash
crontab -e

# Add this line:
0 9 * * * cd ~/.claude-followthrough && python3 nudge.py
```

## License

MIT - Nimble Books LLC
