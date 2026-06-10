# 🐯 Vagh Bakari Game — Django Project
![Game Screenshot](image.png)

## File Structure
```
vagh_bakari_project/
├── manage.py
├── db.sqlite3                    ← Auto-created after migrate
├── README.md
│
├── vagh_bakari_project/          ← Django project settings
│   ├── settings.py
│   ├── urls.py
│   ├── wsgi.py
│   └── asgi.py
│
└── game/                         ← Main app
    ├── models.py                 ← LeaderboardEntry model
    ├── views.py                  ← All views + API endpoints
    ├── urls.py                   ← URL routing
    ├── admin.py                  ← Admin panel config
    ├── ai.py                     ← Board logic + Minimax AI
    │
    ├── migrations/
    │   └── 0001_initial.py
    │
    ├── templates/game/
    │   ├── base.html             ← Base layout with nav
    │   ├── index.html            ← Game page
    │   └── leaderboard.html      ← Leaderboard page
    │
    └── static/game/
        ├── css/style.css         ← Full dark theme styling
        └── js/game.js            ← Canvas game + API calls
```

## Setup & Run
```bash
# 1. Install Django
pip install django

# 2. Run migrations
python manage.py migrate

# 3. (Optional) Create admin user
python manage.py createsuperuser

# 4. Start server
python manage.py runserver

# 5. Open browser
http://127.0.0.1:8000/
```

## API Endpoints
| Method | URL | Description |
|--------|-----|-------------|
| POST | `/api/new-game/` | Start new game |
| POST | `/api/goat-move/` | Player goat move + AI response |
| POST | `/api/save-score/` | Save result to leaderboard |
| POST | `/api/tiger-moves/` | Get valid tiger moves (debug) |

## Game Rules
- **Tame = Bakari** (9 goats, pre-placed in top inverted triangle)
- **AI = Vagh** (tiger, starts at top of bottom triangle)
- **Bakari jeet:** Vaghne gher lo — no moves available
- **Vagh jeet:** 4 bakari capture karo by jumping over them
- AI uses **Minimax algorithm** with alpha-beta pruning (depth=4)
