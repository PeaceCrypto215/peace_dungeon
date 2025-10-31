A modular, procedural top down dungeon game with a C++ client, Python (FastAPI) backend, and a Game Master control panel though a website.
Supports dynamic dungeon generation, live GM control, and multi-player expansion in the future.

I split the game into two main parts:
Client (C++) - C++17 / CMake- The actual game: rendering, input, combat, local player logic
Backend (Python) - FastAPI - Authoritative world server: generates rooms, stores player/dungeon state, handles saves
GM Panel (Web) - Jinja2 + HTMX - Web dashboard for the Game Master to monitor players, edit dungeons, summon entities, and manage saves

Key Features:
    Procedural Generation
    - Python handles all room, boss, weapon, and loot generation.
    - Supports hidden tunnels, one-way doors, secret rooms, and boss unlocks.
    - Rooms can be generated on-the-fly while players explore.

    Live Backend:
    - The Python server is the source of truth for the game world.
    - C++ clients simply request and display it.
    - Exposes RESTful and (optionally) WebSocket APIs.
    - Multi-player-ready: multiple clients can connect to the same dungeon.

    Game Master (GM) Panel:
    - Web interface showing:
        - Full dungeon map and room links
        - Real-time player positions (via htmx / SSE)
        - Player HP, equipment, and inventory
    - Actions:
        - Summon or remove enemies
        - Modify chests or doors
        - Save / Load previous dungeon states
    
    Save System
    - Saves entire dungeon + player states as JSON snapshots.
    - Load or branch from old saves directly in the GM panel.