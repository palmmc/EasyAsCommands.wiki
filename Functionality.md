***
# Functionality
For a command to actually *do* something when it is executed, it needs functionality added to it.
<br>By adding **Functionality**, you can have your command do pretty much whatever you want when it is executed.
***
# Executions
Here is a list of each currently supported execution type, and how it can be used.
- ## Command
     > Executes a set command as the server.

  - ### Format:
    `str | string`
  - ### Placeholders:
    > **`{player}`** - Player name.
    > 
    > **`{score:ID}`** - Player scoreboard score.
    > 
    > **`{0..}`** - Player input command arguments.

  - ### Example:
    ```
    say Hello, {0} {1}!
    ```
    ```
    give "{player}" diamond {0}
    ```
***