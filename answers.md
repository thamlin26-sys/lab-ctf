# Login investigation

## Password-box attack

Write after each label. For "Input tested," copy exactly what you typed in the password box. For "First flag," copy the whole `CTF{...}` message, including the braces.

Input tested: ' OR '1'='1

Why it worked: Closing the password string with `'` and adding `OR '1'='1'` made the `WHERE` condition evaluate to true even with an incorrect password, returning a matching user row.

First flag: CTF{single_quotes_are_a_skeleton_key}

## Admin attack

Paste just the username on the empty line between the triple backticks.

```text
admin'--
```

Why it worked: The single quote closed the username string literal after admin, and -- turned the remainder of the SQL statement (including the AND password='...' check) into a comment so SQLite logged in as admin without matching the password.



Admin flag: CTF{a_dash_dash_walked_past_the_password}

## Repair

What changed in ctf_target.py, and why does it stop both attacks?

In login, string was replaced with parameterized ? placeholders and (username, password) passed as the second argument to db.execute(). SQLite now compiles the query structure first and binds user input strictly as data values rather than SQL syntax, so quotes, OR, and -- cannot break out of a string

