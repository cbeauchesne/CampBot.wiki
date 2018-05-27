This script will add limestone rock type ("calcaire in french") on all routes associated to waypoint `107702` (Verdon in France, which is actually a limestone area) :

```python
from campbot import bot

bot = CampBot()
bot.login("bot_login", "bot_password")

filters = {"w": 107702}

for route in bot.wiki.get_routes(filters):
    route["rock_types"] = route.get("rock_types", []) or []
    if "calcaire" not in route["rock_types"]:
        route["rock_types"].append("calcaire")
        route.save("Only limestone in Verdon")
```