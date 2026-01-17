CGS provides a Play Area that works as a virtual tabletop.

To play a game, you interact with cards, stacks, dice, and counters as if they were objects on a table.

# Getting Started

## Starting a Game

1. **Select a Game** - From the main menu, browse available games and select your desired game
2. **Choose Game Mode** - Click "Start Game" for single-player/local play or "Join Game" for online multiplayer
3. **Scene Transition** - CGS transitions from the MainMenu scene to the PlayMode scene
4. **Initialize Play Area** - The game controller sets up the play area with proper sizing, card zones, and UI components

## Multiplayer Setup

If you chose "Join Game", CGS will open the Lobby Menu where you can:
- **Host a Game** - Create a new session for others to join
- **Join Existing Game** - Connect to an available session
- **Choose Connection Type** - Select between LAN (local network) or Internet (Unity Relay) connections

# Interacting with the Play Area

## Deck Loading

When you first start playing a game, CGS will prompt you with the Deck Load Menu:

### Automatic Start Decks
If the game specifies start decks in its configuration, CGS will ask:
```
Load '[DeckName1]', '[DeckName2]', ...?
```
- Click **Yes** to automatically load the predefined starting decks
- Click **No** to proceed to manual deck loading

### Manual Deck Loading
The Deck Load Menu allows you to:
- Browse local deck files in the game's decks directory
- Load custom decks for your play session
- Create multiple deck stacks and extra card groups

### Deck Downloading
If start decks are not locally available, CGS will automatically:
- Download decks from configured URLs
- Save them to the local decks directory
- Load them into the play area

## The Play Area Interface

### Main Components
- **Play Mat** - The virtual tabletop surface with the game's background image
- **Card Zones** - Designated areas for different types of card placement
- **CardViewer** - Card inspection system with three viewing modes
- **Scoreboard** - Player management showing names, points, and hand counts
- **CardDrawer** - Hand management system at the bottom of the screen
- **Play Menu** - In-game menu with settings and game options

### Camera Controls
- **Zoom** - Use mouse scroll wheel or zoom controls to adjust view
- **Pan** - Click and drag to move around the play area
- **Rotation** - Rotate the play mat view (if supported by the game)

## Card Interactions

### Basic Card Operations
- **Select Card** - Click on any card to select it and view details
- **Drag & Drop** - Click and drag cards to move them between zones, stacks, or the play area
- **Double-Click** - Perform quick actions based on game settings

### Card Actions Menu
When a card is selected, you can access these actions:
- **Rotate** - Rotate the card by the configured degrees (default: 90°)
- **Tap** - Toggle between tapped and untapped orientations
- **Flip** - Turn cards face up or face down
- **Discard** - Remove the card from play
- **Move** - (Coming soon) Advanced card positioning

### Card Viewing Modes
The CardViewer provides three levels of detail:
- **Minimal Mode** - Basic card view with name and image
- **Expanded Mode** - Card details with properties and actions
- **Maximal Mode** - Full card information with scrolling text

### Input Controls
- **Left Click** - Select cards and perform primary actions
- **Right Click** - Secondary actions (typically rotation)
- **Middle Click** - Alternative actions
- **Double Click** - Quick actions based on settings

## Hand Management

### CardDrawer System
The CardDrawer at the bottom of the screen manages your hand:
- **Multiple Tabs** - Support for multiple hands/drawers (click + to add new tabs)
- **Drag Out** - Pull cards from your hand to the play area
- **Drag In** - Accept cards from the play area back to your hand
- **Auto-arrange** - Cards automatically position themselves in the hand

### Dealing and Drawing
- **Action0 Key** - Open the dealer dialog to deal multiple cards to your hand
- **Action1 Key** - Draw a single card from the top of your deck
- **Dealer Dialog** - Configure hand size and choose between deal/draw options

### Hand Privacy
In multiplayer games, each player's hand is hidden from other players to maintain game privacy.

## Stacks and Decks

### CardStack Operations
- **Click to View** - Double-click a stack to open the StackViewer and browse contents
- **Drag Top Card** - Short drag pulls only the top card from the stack
- **Drag Entire Stack** - Long drag moves the whole stack to a new position
- **Drop Target** - Stacks accept cards dropped onto them

### Stack Actions
Right-click or use the action menu on stacks to:
- **Shuffle** - Randomize the order of cards in the stack
- **Save Deck** - Export the current stack contents as a deck file
- **Flip Top Card** - Reveal or hide the top card of the stack

### Visual Feedback
Stacks display:
- **Top Card** - Shows the face of the top card (if face-up)
- **Card Count** - Number of cards in the stack
- **Action Labels** - Available actions for the stack

## Game Objects

### Dice
- **Create Die** - Use the Play Menu or press the die key to create a default 6-sided die
- **Roll Dice** - Double-click dice or use the action menu to roll them
- **Customize** - Configure the number of faces and color of dice
- **Roll Animation** - Visual feedback shows the rolling process

### Counters
- **Create Counter** - Use the Play Menu or press the counter key to create a counter
- **Increment/Decrement** - Click on counters to modify their values
- **Stack Counters** - Drop counters on each other to combine their values
- **Visual Display** - Show either logo or numeric value based on settings

# Playing Online / Multi-player

## Connection Methods

### LAN (Local Area Network)
- **Network Discovery** - CGS automatically finds games on your local network
- **Direct IP** - Connect directly using the host's IP address
- **No Internet Required** - Play locally without an internet connection

### Internet (Unity Relay)
- **Unity Gaming Services** - Uses Unity's matchmaking infrastructure
- **Lobby System** - Browse and join public lobbies or create private rooms
- **Room Codes** - Share lobby codes with friends for private games
- **Password Protection** - Optional passwords for private games (8-64 characters)

## Multiplayer Features

### Real-time Synchronization
- **Instant Updates** - All card movements, rotations, and flips sync immediately
- **Ownership System** - Players can take control of unowned objects
- **Network Authority** - Host controls game state and can restart sessions

### Player Management
- **Scoreboard** - Shows all connected players, their points, and hand counts
- **Name Editing** - Players can customize their display names
- **Room Sharing** - Easy sharing of Room ID/IP for others to join

### Game Controls
- **Host Privileges** - Game host can restart games and manage the session
- **Player Limits** - Supports up to 10 players per session
- **Cross-Platform** - Play with others on different devices

## Lobby Menu Navigation

### Connection Types
- **LAN Toggle** - Switch between Local Area Network and Internet connections
- **Server List** - Browse available games or lobbies
- **Direct Connect** - Enter Room ID/IP manually

### Hosting Options
- **Host Button** - Start a new game session
- **Password Field** - Set optional password for private games
- **Auto-Update** - Warning if game may need manual .zip updates for all players

## Input Controls Summary

### Keyboard Shortcuts
- **Escape** - Cancel current action or go back
- **Tab** - Navigate between UI elements
- **Space/Enter** - Confirm selections and primary actions
- **Arrow Keys/WASD** - Navigate menus and move selection
- **Number Keys** - Quick actions and menu selections

### Mouse Controls
- **Left Click** - Select and primary actions
- **Right Click** - Secondary actions (rotation, context menus)
- **Middle Click** - Alternative actions
- **Scroll Wheel** - Zoom in/out
- **Click & Drag** - Move cards and objects

### Gamepad Support
- **Full Controller Support** - All game functions accessible via gamepad
- **Mapped Actions** - Consistent button mapping across different games
- **Navigation** - D-pad and analog stick for menu navigation

## Game Management

### In-Game Menu
Press the game menu key to access:
- **Settings** - Adjust gameplay preferences and UI options
- **Deck Loading** - Load additional decks during play
- **Card Search** - Find specific cards in your collection
- **Create Objects** - Add dice, counters, and other game elements

### Game Controls
- **Restart** - Clear the play area and reload starting configuration
- **Main Menu** - Return to game selection screen
- **Quit** - Exit the application

### Settings and Preferences
- **Auto-Stack Cards** - Toggle automatic card stacking
- **Double-Click Behavior** - Configure what double-click does
- **UI Display Options** - Adjust tooltips, previews, and visual feedback
- **Default Zoom Levels** - Set preferred camera zoom

## Tips and Best Practices

### Performance
- **Close Stack Viewers** - Press Escape to close stack viewers and focus on play area
- **Manage UI Overlap** - Adjust settings for optimal viewing of multiple elements
- **Use Keyboard Shortcuts** - Faster navigation using hotkeys

### Multiplayer Etiquette
- **Communicate** - Use chat or voice to coordinate with other players
- **Respect Turns** - Wait for appropriate timing when taking actions
- **Share Room Codes** - Provide Room ID/IP to friends for easy joining

### Troubleshooting
- **Connection Issues** - Check network settings and try alternative connection methods
- **Missing Decks** - Ensure all players have the same game version and deck files
- **Performance** - Reduce UI elements and close unnecessary viewers for better performance