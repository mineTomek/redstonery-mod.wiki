## The `circuit` command

The circuit command can be broken down into 6 subcommands:

- `add <name>`\
  The `add` subcommand will create a new circuit. It requires the name as an argument.\
  The circuit can be later accessed with other subcommands.
- `list [clear]`\
  This subcommand will list all the circuit showing their names.\
  It also has a subcommand:
  - `clear`\
  The `clear` subcommand, as the name implies, clears the circuit list. **This is permanent deletion, be careful!**
- `see <name> [withBlocks]`\
  Using the `see` subcommand you can see some information about the circuit by name.\
  It obviously takes the circuit's name, but you can add `withBlocks` so it additionally lists all blocks that are saved in a contraption, but they might fill up the entire chat space for larger circuits.
- `save to <name>`\
  The `save` subcommand is used to save the currently selected blocks from the world to a contraption. It's syntax looks like this: `/circuit save to <name>` with name being the name of the circuit you want to save the blocks to. For this command to work the player needs to have the `Redstone Selector` item **with an active selection** in the main hand.
- `descriptions <name> (list|add|clear)`\
  `descriptions` is a subcommand used to manipulate the attached descriptions of a circuit. After providing the circuit's name it has 3 subcommands:
  - `list`\
    This subcommand lists all the descriptions of the circuit
  - `add <description>`\
    This subcommand adds a description to the circuit. Description string **can** contain spaces.
  - `clear`\
    This subcommand clears the circuit's description list. **This is permanent deletion, be careful!**
- `export <set name> (all|only)`\
  The `export` subcommand allows the player to export all the circuits or only one to a file. After a `set name` argument is provided it has 2 subcommands:
  - `all`\
    This subcommand exports all the currently saved circuits
  - `only <name>`\
    This subcommand exports only the circuit with the given name
