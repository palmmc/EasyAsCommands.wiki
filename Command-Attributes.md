***
# Commands
Every command consists of a few properties that define its appearance and how it can be used.
<br>These properties are called **Attributes**.

Understanding how attributes work will allow you to create commands that work as you intend them to.
***
# Attributes
Here is a list of each currently supported attribute, and how it can be used.
- ## Name
     > Defines the functional name of the command.

  - #### Format:
    `str | string`
  - #### Example:
    `helloworld`
- ## Description
     > Defines the command that shows in autocomplete for the command.

  - #### Format:
    `str | string`
  - #### Example:
    `Example command.`
- ## Usages
     > Argument structures that the command can have, which decide how it can be used.
  - #### Format:
    `/command ...args`
    <br>For available argument types, see [Endstone Built-In Types](https://endstone.dev/latest/tutorials/register-commands/#built-in-types).
  - #### Example:
    `/helloworld <message: str> <amount: int>`
- ## Aliases
     > Names that can be substituted for the command.
  - #### Format:
    `str | string`
  - #### Example:
    `hello`
- ## Permissions
     > Permission ids that define who can use the command.
  - #### Format:
    **Available:**
    > - `easyas.command.all` - All players can use this.
    > - `easyas.command.op` - Only operators can use this.
  - #### Example:
    `easyas.command.all`
***