**Create New Session:** \
`tmux`

_(start long-running-process in session -> after running `tmux` you are already in the new session)_

**Leave Session: (without closing it)**
1. `ctrl + b`
2. `d`

***

**List All Running Sessions:** \
`tmux list-sessions`

**Access Running Session:** \
`tmux attach-session -t <session-name>`

**Terminate Session (in Session):**
1. `ctrl + b`
2. `x`
3. `y`