# Login Alarm 🚨

A beginner Python project that reads a login log, counts failed logins for each IP, and flags possible password attacks.

*The log is made up for practice.*

## Example output
- 🔴 ALERT 203.0.113.50 5 failed logins
- 🟢 OK 10.0.0.23 1 failed logins
- 🟡 WATCH 10.0.0.31 2 failed logins
- 🚨 BREACH: 203.0.113.50 got into mlopez after 5 failures
- 🟣 SPRAY: 198.51.100.7 tried 4 different users

## What it misses
- An attacker who uses a different IP for each try
- Real people sharing one IP, like a computer lab, could set off a false alarm. I'd check the timing, whether they got in after, and whether the users have something in common.


## Next steps
- Run it on a Raspberry Pi with real lights

*Built while learning Python, with an AI tutor.*
