# Login Alarm 🚨

A beginner Python project that reads a login log, counts failed logins for each IP, and flags possible password attacks.

*The log is made up for practice.*

## Example output
- 🔴 ALERT 203.0.113.50 5 failed logins
- 🟢 OK 10.0.0.23 1 failed logins
- 🟡 WATCH 10.0.0.31 2 failed logins

## What it misses
- Slow password spraying, which stays under the limit
- Whether the attacker eventually got in

## Next steps
- Catch password spraying
- Run it on a Raspberry Pi with real lights

*Built while learning Python, with an AI tutor.*
