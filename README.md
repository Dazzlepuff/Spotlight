# Spotlight

Spotlight is a C++17 prototype for a turn-based board game on a hex grid. Players use a command console to manage resources, companies and cards while SFML renders the board.

## Explore the implementation

| Question | Starting point |
| --- | --- |
| How are hex tiles addressed? | [Cube coordinates](src/CubeCoord.cpp) and [board](src/Board.cpp) |
| How does a command affect play? | [Console](src/CommandConsole.cpp) and [game state](src/Game.cpp) |
| How is the board displayed? | [SFML renderer](src/Renderer.cpp) |

[Design](docs/DesignDocument.pdf) · [Test document](docs/TestDocument.pdf) · [User manual](docs/UserManual.pdf)

## Build from source

Use a Windows MSYS2 / MinGW UCRT64 shell with a C++17 compiler, Git, CMake 3.15 or newer and Ninja. Configuration fetches SFML from the 2.6.x branch. Start from a clean checkout so the local build creates the executable.

```sh
git clone https://github.com/Dazzlepuff/Spotlight.git
cd Spotlight
cmake -S . -B build -G Ninja
cmake --build build --clean-first
./bin/Spotlight.exe
```

Keep the assets and config directories in place. The [CMake configuration](CMakeLists.txt) puts the executable under `bin/`.

## Gameplay

### Main Menu

Choose a menu option when the application starts.

1. **Start Game** – Begin gameplay with current configuration
2. **Settings** – Configure players, companies, and game parameters
3. **Exit** – Close the application

### Settings Configuration

Set up 2–6 players. Each player chooses a company name and symbol.

```
Enter number of players (2-6): 6
Player 1 name: Lena
Company name: Orion Dynamics
Company symbol: $
```

Configuration is automatically saved to `config/settings.txt`.

### Console Commands

Control gameplay through text commands in the terminal. Type `help` to display all available commands.

**Example commands**

```
set_color <x> <y> <z> <color>          # Set tile color
set_owner <x> <y> <z> <company_index>  # Assign tile ownership
build <x> <y> <z> <color> [player]     # Construct building
show_resources [player_index]          # Display player resources
draw_card <deck> <amount> [player]     # Draw cards
end_turn                               # End current turn
```

## Reference

- [Doxygen PDF](docs/doxygen/latex/refman.pdf)
- For offline HTML documentation, open `docs/doxygen/html/index.html` after cloning.

## Author

[Owen Chilson](https://github.com/Dazzlepuff)

## License

This project is available for educational and reference purposes.
