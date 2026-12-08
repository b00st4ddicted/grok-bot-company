# Stall check format

One text file lists every job handed out and every card waiting on me. One line per job, four fields separated by a pipe:

```
who | what | sent (time) | expected by (time)
```

Example lines (made up for this repo):

```
Strategist bot | Pull views, clicks and sales for each live listing | Dec 8 8:14 AM | Dec 8 2:00 PM
Side hustle scout | Compile a wide product-idea list and pick the top 3, each with a traffic plan | Dec 8 8:15 AM | Dec 8 8:00 PM
```

Rules:
1. "Expected by" is when the real window opens, with a clock time. It is never "on my next wake".
2. A bot that cannot start now replies BLOCKED and names the time it can start.
3. A check runs five times a day. At 60 minutes past expected, the late bot gets one nudge.
4. At 2 hours past, the job becomes a card for me.
5. When the result arrives, the line is deleted.
