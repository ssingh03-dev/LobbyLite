
**Core Problem & Goal**
- Small games with small-scale lobbies and modes meant for local play often rely on heavy external dependencies and distributed infrastructure that is overkill when concurrency is low.
- To build a reusable matchmaking lobby system with low overhead for local play in small niche games.
- A single-node, in-memory FIFO queue.

**MVP Scope**
*(Least needed to make it workable, aka v1)*
- Single Node, meaning one server handling all the players.
- In-memory, meaning all the states are in RAM, not in dedicated databases; hence no saves.
- (Clients should be able to add their own saves if needed, but entirely optional.)
- FIFO, meaning the players are matched quickly as it fills up.
- Reusable, meaning making it into a template or Docker image where everything above is locked down with a config for adjustable values. (Basically an interface in their game class so it becomes as easy as plug-and-play.)
- Core WebSocket Protocol (Contract): JSON terminology the server recognizes as actionable items; hence, the game client should use it for specific needs.

**Parking Lot**
*(Out of scope; cool ideas for next non-lite versions)*
- Accounts & State Persistence in databases
- Matchmaking based on skill level, or even segregated FIFO queues for different ranks
- Dynamic / Auto Scaling to match clients' demand for each instance

**Edge Cases**
*(Extreme cases that push the boundries of the MVP scope; scenerio and expected outcomes)*
- Scenerio: A Player disconnects mid-match.
	- Expected: The player next in queue joins within a set period defined by the client, and depending on type of game, no new player joins in.
- Scenerio: Single Node reaches max capacity.
	- Expected: New players are put on a waiting list, which frees up once a game is finished. Players in that game go to the back of the waiting list. Use ticket + event listener pattern so a fixed amount of space is used no matter number of people on waitlist.

**Tech & Constraints**
*(My tech & skills and any limits to it)*
- Languages: Java, Python, and C/C++ at an intermediate to high level; JS at an advanced beginner level and HTML/CSS at a working proficiency
- Tools: Spring API, MySQL and PostgreSQL at an intermediate level; React at a working proficiency;

**Tech Stack**
*(Got from AI, need to research all this)*
- Language: Python
- Tool: FastAPI (Uvicorn ASGI server)
- Validation: Pydantic v2 (in FastAPI)
- Data Structure: collections.deque + asyncio.Lock
- Testing: pytest + pytest-asyncio + TestClient (in FastAPI)
- Packaging: Docker
- CI/CD: Github Actions
