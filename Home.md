Welcome to the Safety-Steve wiki!


# Func Documentation:

Funcs are external files that can be edited and executed without needing to restart the bot.
Funcs can also be executed in the dates.json file through the `"Func":` entry.


funcs are stored in files. Func files have the extension `.func`.
A func file consists of commands. Each line contains one command.
The commands are run, in order, from top to bottom.

### Commands:
Currently, the supported commands are `subreddit`, `say`, `sayAscii`, `readScores`, `react`, and `botScoreDecay`. Commands are added easily and more are to come.
Their parameters are listed below:
`say`: [`message context`] [`string to say`] returns message sent
`subreddit`: [`message context`] [`subreddit as string`]
`botScoreDecay`: No parameters
`sayAscii`: [`message context`] [`string to say`]
`readScores`: [`guildID (optional)`] [`userID (optional)`] returns score list entry for specified user, or all users if none specified
`react`: [`message context to react to`] [`emoji name`]

Parameters are space-separated.
Examples:
`say msg "hello"`
`subreddit msg "funny"`
`readScores 10293847561234 01928374654321`

Func files have built-in local variables, as well as user-created local variables.
the built-in local variables are listed below:
message context: `msg`

User-created local variables can be created by using the arrow operator, with the variable name pointing to the value that will be assigned to it.
Examples:
`foo->5`
`7<-bar`
`baz->msg.id`

User-created local variables can be accessed by using the pipe operator, with the variable name flanked by two pipes.
Examples:
`|foo|`
`|bar|`
`|baz|`

### Parameter-commands:
Funcs can be pretty limiting using just one command per line. Luckily, we can use commands in the parameters of other commands: Parameter-commands!
To do so isn't as simple as using spaces. Commands, when used as parameters, must surround their arguments in parentheses and separate their arguments using commas. Parameter commands are also used when setting a user-created local variable to the return value of a command.
(Note: funcs are space-sensitive. Do not use spaces when delimitating parameters in parameter-commands)
Examples:
`say msg readScores(msg.guild.id,msg.author.id)`
`returnValue<-say(msg,"hello")`

### Executing Funcs:
Funcs can executed in a couple ways:
Funcs can be run on a certain date using the `"Func": ` tag in the `dates.json` file.
Funcs can be manually executed using the `func [filename]` command built-in to Safety-Steve (pending permanency).
Funcs can be run through Python code in Safety-Steve.py using the `handleFunc(msg, filename, channel=None)` function.

# Directory hierarchy
```
SafetySteve
├── config
|   ├── commands.json
|   ├── config.json
|   ├── dates.json
|   ├── fonts.json
|   └── user-info.json
├── res
|   ├── lib
|   |   ├── ffmpeg
|   |   |   ├── ffmpeg.exe
|   |   |   ├── ffplay.exe
|   |   |   └── ffprobe.exe
|   |   └── opus
|   |       ├── linux
|   |       |   ├── x86
|   |       |   |   └── libopus-0.x86.dll
|   |       |   └── x64
|   |       |       └── libopus-0.x64.dll
|   |       └── win
|   |           ├── x86
|   |           |   └── libopus.so
|   |           └── x64
|   |               └── libopus.so
|   ├── data
|   |   ├── botScores.txt
|   |   ├── clock.txt
|   |   └── usernames.txt
|   ├── func
|   |   └── {func files here}
|   └── sound
|       └── {sound files here}
├── README.md
├── RUN.bat
├── requirements.txt
└── SafetySteve.py
```
 