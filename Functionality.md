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
    > 
    > `?` - If you are using an integration, you can use the `{identifier}` of the placeholder to reference it.

  - ### Examples:
    ```
    say Hello, {0}!
    ```
    ```
    give "{player}" diamond {1}
    ```
***