# CLI lab

## Installation check
- The installation did work
- the command fubar -- version confirmed it was available

## Fubar Theory
- Based on the help output, I think fubar is probably used for smart home controls

## what commands Fubar cares about
fubar cares about these nouns/objects:
- Homes
- Rooms
- Devices
- Sensors
- Automations
- Occupancy
- Events
- System status
- Persisted state

## Information commands
- fubar --help
- fubar COMMAND --help
- fubar home list
- fubar home status
- fubar room list
- fubar room status <room>
- fubar device list
- fubar device status <device>
- fubar sensor list
- fubar sensor status <sensor>
- fubar automation list
- fubar occupancy status
- fubar events list
- fubar status

## Commands that create, update, or delete
- I figured it out by doing
- fubar home --help
- fubar room --help
- fubar device --help
- fubar sensor --help
- fubar automation --help
- fubar occupancy --help

- I got:
- fubar home create <name>
- fubar home remove <home>
- fubar room add <name>
- fubar room remove <room>
- fubar device add <room> <type> <name>
- fubar device remove <device>
- fubar device on <device>
- fubar device off <device>
- fubar sensor add <room> <type> <name>
- fubar sensor trigger <sensor> [value]
- fubar automation create [name]
- fubar automation remove <rule>
- fubar automation run [rule]
- fubar occupancy set <room> <state>
- fubar occupancy clear <room>
- fubar clear

## Are there global options or flags?
- How I figured it out:
- I ran fubar --help
- In the help output, there is an Options: section. That section listed the global flags:
- -h, --help
- --json
- --jsonl
- -V, --version
- --verbose

## CLI mentions
- --json
- --jsonl
- --verbose
- State is stored in ~/.fubar/fubar.db unless FUBAR_DB_PATH is set.

## Command Map

- `fubar home --help`
- `fubar room --help`
- `fubar status --help`
- `fubar device --help`

- The safest command to run first is to be `fubar status`, because its help says it shows a full smart home overview grouped by room.
-  It only displays information, and it also supports `--json`, which would definently make the output easier for software to inspect.

- The most important command is for sure `fubar home`, because it manages the top-level smart home environments. Its subcommands include `create`, `list`, `remove`, and `status`, so homes go on the main container for the rest of the data.

- The commands that I actually think might change data are `fubar home create`, `fubar home remove`, `fubar room add`, `fubar room remove`, `fubar device add`, `fubar device remove`, `fubar device on`, and `fubar device off`.

- The stuff that helped me decide was the wording in the help output. Commands like `list`, `status`, and "show" sound really read-only, when commands like `create`, `add`, `remove`, `on`, and `off` sound like they change stored smart home data or device state.

## Read-Only commands
- I ran:
- fubar home list
- fubar room list
- fubar status --json
- Then showed me that there are no rooms or homes right now and the system statis is empty

## Careful change prediction
- I made 1 change:
- fubar home create "Manual Test Home"
- I predicted that it would create one new home only. this actually matched the result
- I verified my change with:
- fubar home list
- fubar status --json

## Outputs
- The normal fubar home list table's output is better/easier for a human to read because it has clear collums like ID, Name, and Created
- The fubar home list --json is easier for software to read becuase it uses predictable fields and structure
- A ai coding agent will probably prefer JSON becuase it reads exact values without table spacing, colors, and formatting
- Fubar does actually support structured output for this command. I found that out from fubar-- help which said --json and --jsonl
- after that I confirmed it by doing fubar home list --json

## All about Fubar
- Fubar is for managing/simulating a smart house from terminal/command line
- its most important commands are definently home, room, device, sensor, automation, occupancy, events, status, and clear
- It manages homes, rooms, devices, sensors, automations, occupancy state, and event history
- I found out that reading fubar --help and command help like fubar home --help, fubar room --help, and fubar device --help
- I would tell a classmate to run fubar --help first
- I would tell a classmate to make sure to be careful with fubar clear, because it clears all states

# Creating rooms/objects
- You can create homes, romms, devices, sensors, and automation rules with Fubar
- If you want to make a house with 3 rooms you have to run:
- fubar home create "My Home"
- fubar room add kitchen --home "My Home"
- fubar room add bathroom --home "My Home"
- fubar room add bedroom --home "My Home"
- and then you can verify with:
- fubar room list --home "My Home"

## Creating a home with Fubar and Codex
- It ran fubar home create "My Home"
- It ran fubar room add kitchen --home "My Home"
- It ran fubar room add bedroom --home "My Home"
- It ran fubar room list --home "My Home" to verify the result
- It didn't ask for clairafication because the request was specific enough: create a kitchen, bathroom, and bedroom, and a house called my home
-  Yes, it created the house and rooms correctly
- I could verify becuase each add command printed a sucsess message and fubar room list --home "My Home" showed the created rooms

## Codex inspection
-  It used fubar room list --home "My Home" to see the state
- Yes, the result matched what it made earlier. it showed the created rooms
- Vefification is important because when a agent changes something becuase it confirms the command worked instead of assuming, it also helps catch mistakes like creating the wrong room, using the wrong home, or missing one of the changes that it was prompted to do


