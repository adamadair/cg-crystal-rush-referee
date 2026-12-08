CLI referee for the CodinGame contest [Unleash The Geek](https://www.codingame.com/contests/unleash-the-geek-amadeus) (2019, also known as Crystal Rush). It works with [cg-brutaltester](https://github.com/dreignier/cg-brutaltester) and [cgarena](https://github.com/adamadair/cgarena).

This is a fork of [fala13/UnleashTheGeek](https://github.com/fala13/UnleashTheGeek).

# Changes in this fork

- **cgarena support.** The referee now accepts `-seed <n>`, the seed argument cgarena sends. The old `-d <n>` / `-d seed=<n>` form still works for Brutaltester.
- **Runs on modern Java.** The engine's old Guice library failed on Java 16 and newer. The jar manifest now includes `Add-Opens: java.base/java.lang`, so plain `java -jar` works on newer Java. It has been tested on Java 17, 21 and 24.
- **Clean stdout.** The bundled log4j 2.10 printed `WARNING: sun.reflect.Reflection.getCallerClass is not supported` to stdout before the scores, which broke score parsing. log4j is now overridden to 2.24.3. That version also fixes the Log4Shell vulnerabilities.
- **New jar name.** The jar is now `crystal-rush-referee-1.0.jar`. It used to be `unleash-the-geek-2019-gold-1.0-SNAPSHOT.jar`.
- **Release zip.** [Release 1.0](https://github.com/adamadair/cg-crystal-rush-referee/releases/tag/1.0) includes `crystal-rush-referee-1.0.zip`, which contains the jar and a ReadMe with usage instructions.

# Compiled

Download `crystal-rush-referee-1.0.zip` from [release 1.0](https://github.com/adamadair/cg-crystal-rush-referee/releases/tag/1.0). It contains the jar and a ReadMe.

# To compile

```sh
mvn package
```

This builds `target/crystal-rush-referee-1.0.jar`, a self-contained jar. It needs Java 8 or newer.

# Example use

```sh
java -jar target/crystal-rush-referee-1.0.jar -p1 "python3 -u bot1.py" -p2 "python3 -u bot2.py" -seed 42 -l gamelog1.json
```

Here `"python3 -u bot1.py"` is the command that starts a player's bot. Use `-u` with Python so the bot's output is not buffered.

| Option | Description |
|--------|-------------|
| `-p1 <cmd>`, `-p2 <cmd>` | Required. Commands for player 1 and player 2. |
| `-seed <n>` or `-d <n>` | Map seed. `-d` also accepts `seed=<n>`. Without a seed, the map is random. |
| `-l <file>` | Writes the game's JSON log. |
| `-s` | Starts the web viewer instead of running headless. |

In headless mode the referee prints one score per line, player 1 first, then `seed=<n>`. A score is the ore delivered, or -1 if the bot timed out or crashed.

# With cg-brutaltester

```sh
java -jar cg-brutaltester/target/cg-brutaltester-1.0.0-SNAPSHOT.jar -r "java -jar UnleashTheGeek/target/crystal-rush-referee-1.0.jar" -p1 "python3 -u unleash.py" -p2 "python3 -u bronze171.py" -t 1 -n 10 -l "./logs/" -v
```

# With cgarena

Install cgarena (`go install github.com/adamadair/cgarena@latest`, or `go build -o cgarena .` in a clone of it), then:

```sh
cgarena \
  -r "java -jar target/crystal-rush-referee-1.0.jar" \
  -p1 "python3 -u bot1.py" -pn1 MyBot \
  -p2 "python3 -u bot2.py" -pn2 OldBot \
  -n 100 -t 4 -s -i 1000 -l logs/run1 -md summary.md
```

- `-n` is the number of games and `-t` the number of games run in parallel.
- `-s` swaps seats between games, so every map is played from both sides. `-n` must then be even.
- `-i` is the base seed. Each game passes `-seed <n>` to the referee, so a run can be repeated exactly.
- `-l` saves each game's JSON log and stderr. cgarena checks the scores in the JSON log against stdout, and this referee passes that check, so you don't need `-json-check=false`.
- `-md` writes a Markdown summary with wins, losses, draws and a win-rate confidence interval.
- cgarena splits the `-r` command on spaces and doesn't support quoting. If the jar's path contains spaces, call it from a small wrapper script.

The same run as a config file:

```json
{
  "referee": "java -jar target/crystal-rush-referee-1.0.jar",
  "players": [
    { "name": "MyBot",  "cmd": "python3 -u bot1.py" },
    { "name": "OldBot", "cmd": "python3 -u bot2.py" }
  ],
  "games": 100,
  "threads": 4,
  "seed": 1000,
  "swap": true,
  "log_output": "logs/run1"
}
```

```sh
cgarena -config config.json -md summary.md
```

# Game parameters

The rule parameters are documented in [GameParameters.md](GameParameters.md). Headless runs use the contest defaults and cannot change these parameters.
