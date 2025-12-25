Show detailed completion statistics and streak information.

## Usage

`/ft stats`

## Instructions

1. **Calculate Stats**:
   - Current streak (consecutive days with completions)
   - Longest streak ever
   - Completions in last 30 days
   - On-time completion rate
   - Counts by status (pending, in_progress, completed, abandoned)
   - Counts by type

2. **Display**:
   ```
   FOLLOWTHROUGH STATISTICS
   ========================

   STREAKS
   -------
   Current streak:  7 days
   Longest streak:  14 days
   Best day:        2025-01-10 (5 completions)

   COMPLETIONS (Last 30 Days)
   --------------------------
   Total completed: 23
   On-time:         19 (83%)
   Late:            4 (17%)

   BY STATUS
   ---------
   Pending:      8
   In Progress:  2
   Completed:    45
   Abandoned:    3

   BY TYPE
   -------
   Promises:     12 pending, 20 completed
   Products:     5 pending, 15 completed
   Regulations:  3 pending, 10 completed

   TIPS
   ----
   - Complete 1 more today to extend your streak!
   - You have 2 items overdue - prioritize these
   ```

## Streak Rules

- A day counts toward streak if at least 1 commitment completed
- Streak breaks if a day passes with 0 completions
- Weekends and holidays count (no skip days)
