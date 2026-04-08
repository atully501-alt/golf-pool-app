from flask import Flask, jsonify, send_from_directory
import requests, re, unicodedata
from collections import Counter

app = Flask(__name__, static_folder="static", static_url_path="/static")

TOURNAMENT_ID = "401811937"
ESPN_URL = f"https://www.espn.com/golf/leaderboard/_/tournamentId/{TOURNAMENT_ID}"
TEXT_MIRROR_URL = f"https://r.jina.ai/http://www.espn.com/golf/leaderboard/_/tournamentId/{TOURNAMENT_ID}"

PLAYERS = [
  {
    "player": "Player 1",
    "golfers": [
      "Wyndham Clark",
      "Rico Hoey",
      "Matti Schmid",
      "Brooks Koepka",
      "Sam Burns",
      "Steven Fisk",
      "Ricky Castillo",
      "A.J. Ewart",
      "Taylor Pendrith",
      "Tom Hoge"
    ]
  },
  {
    "player": "Player 2",
    "golfers": [
      "Ludvig Åberg",
      "Cam Davis",
      "Cameron Young",
      "Rickie Fowler",
      "Nicolai Højgaard",
      "Rico Hoey",
      "Karl Vilips",
      "Kristoffer Reitan",
      "Rory McIlroy",
      "Min Woo Lee"
    ]
  },
  {
    "player": "Player 3",
    "golfers": [
      "Daniel Berger",
      "A.J. Ewart",
      "Patrick Cantlay",
      "Taylor Pendrith",
      "Taylor Moore",
      "Stephan Jaeger",
      "Ricky Castillo",
      "Akshay Bhatia",
      "Danny Walker",
      "Matt McCarty"
    ]
  },
  {
    "player": "Player 4",
    "golfers": [
      "Austin Smotherman",
      "Si Woo Kim",
      "Maverick McNealy",
      "Haotong Li",
      "Alex Noren",
      "Ryo Hisatsune",
      "Karl Vilips",
      "Eric Cole",
      "Adam Scott",
      "Daniel Berger"
    ]
  },
  {
    "player": "Player 5",
    "golfers": [
      "Takumi Kanaya",
      "Sami Välimäki",
      "Nick Taylor",
      "Séamus Power",
      "Corey Conners",
      "Jordan Spieth",
      "Rasmus Højgaard",
      "Justin Rose",
      "Kristoffer Reitan",
      "Bud Cauley"
    ]
  },
  {
    "player": "Player 6",
    "golfers": [
      "Viktor Hovland",
      "Kevin Roy",
      "Patrick Rodgers",
      "Taylor Pendrith",
      "Taylor Moore",
      "Michael Kim",
      "Si Woo Kim",
      "Marco Penge",
      "Takumi Kanaya",
      "Min Woo Lee"
    ]
  },
  {
    "player": "Player 7",
    "golfers": [
      "Justin Thomas",
      "Nico Echavarria",
      "Sepp Straka",
      "Steven Fisk",
      "Viktor Hovland",
      "Max McGreevy",
      "Zecheng Dou",
      "Garrick Higgo",
      "Andrew Putnam",
      "Hideki Matsuyama"
    ]
  },
  {
    "player": "Player 8",
    "golfers": [
      "Vince Whaley",
      "Nicolai Højgaard",
      "Sam Stevens",
      "Takumi Kanaya",
      "Max Homa",
      "Adam Scott",
      "Harry Hall",
      "Rory McIlroy",
      "William Mouw",
      "Tony Finau"
    ]
  },
  {
    "player": "Player 9",
    "golfers": [
      "Hideki Matsuyama",
      "Justin Rose",
      "Emiliano Grillo",
      "J.T. Poston",
      "Corey Conners",
      "Kevin Yu",
      "Bud Cauley",
      "Lee Hodges",
      "Taylor Moore",
      "Nico Echavarria"
    ]
  },
  {
    "player": "Player 10",
    "golfers": [
      "Jason Day",
      "Justin Rose",
      "Vince Whaley",
      "Bud Cauley",
      "Cam Davis",
      "Sam Stevens",
      "Matti Schmid",
      "Rory McIlroy",
      "Michael Brennan",
      "Keegan Bradley"
    ]
  },
  {
    "player": "Player 11",
    "golfers": [
      "Patrick Cantlay",
      "Alex Noren",
      "Sudarshan Yellamaraju",
      "Justin Thomas",
      "S.H. Kim",
      "Davis Riley",
      "Jacob Bridgeman",
      "Kevin Roy",
      "Takumi Kanaya",
      "Taylor Moore"
    ]
  },
  {
    "player": "Player 12",
    "golfers": [
      "Chris Gotterup",
      "Justin Rose",
      "Sami Välimäki",
      "Sudarshan Yellamaraju",
      "Taylor Pendrith",
      "Sepp Straka",
      "Matthieu Pavon",
      "Akshay Bhatia",
      "Matt Fitzpatrick",
      "Rickie Fowler"
    ]
  },
  {
    "player": "Player 13",
    "golfers": [
      "Jacob Bridgeman",
      "J.J. Spaun",
      "Jordan Spieth",
      "Max Greyserman",
      "Maverick McNealy",
      "Matt Fitzpatrick",
      "Ricky Castillo",
      "Mackenzie Hughes",
      "Chad Ramey",
      "Max Homa"
    ]
  },
  {
    "player": "Player 14",
    "golfers": [
      "Tony Finau",
      "Kurt Kitayama",
      "Sudarshan Yellamaraju",
      "Kristoffer Reitan",
      "Cameron Young",
      "Chris Gotterup",
      "Chad Ramey",
      "Matt Fitzpatrick",
      "Chandler Phillips",
      "Sahith Theegala"
    ]
  },
  {
    "player": "Player 15",
    "golfers": [
      "Taylor Pendrith",
      "Denny McCarthy",
      "Kevin Yu",
      "Jacob Bridgeman",
      "J.J. Spaun",
      "Nico Echavarria",
      "Austin Smotherman",
      "Tommy Fleetwood",
      "Chris Kirk",
      "Russell Henley"
    ]
  },
  {
    "player": "Player 16",
    "golfers": [
      "Nicolai Højgaard",
      "Davis Thompson",
      "Ludvig Åberg",
      "Sepp Straka",
      "Si Woo Kim",
      "Taylor Pendrith",
      "Davis Riley",
      "Nick Taylor",
      "Bud Cauley",
      "Max McGreevy"
    ]
  },
  {
    "player": "Player 17",
    "golfers": [
      "Scottie Scheffler",
      "Chad Ramey",
      "Matt Fitzpatrick",
      "Aldrich Potgieter",
      "J.J. Spaun",
      "Chris Kirk",
      "Takumi Kanaya",
      "Eric Cole",
      "Kevin Yu",
      "Brooks Koepka"
    ]
  },
  {
    "player": "Player 18",
    "golfers": [
      "Ryo Hisatsune",
      "Si Woo Kim",
      "Max Homa",
      "Taylor Moore",
      "Keegan Bradley",
      "Chris Gotterup",
      "Jake Knapp",
      "Taylor Pendrith",
      "Alex Noren",
      "Emiliano Grillo"
    ]
  },
  {
    "player": "Player 19",
    "golfers": [
      "Taylor Pendrith",
      "Sudarshan Yellamaraju",
      "Mackenzie Hughes",
      "Zach Bauchou",
      "Matti Schmid",
      "Justin Thomas",
      "Mac Meissner",
      "Corey Conners",
      "Andrew Putnam",
      "Michael Brennan"
    ]
  },
  {
    "player": "Player 20",
    "golfers": [
      "Jake Knapp",
      "Sahith Theegala",
      "Scottie Scheffler",
      "Zecheng Dou",
      "Bud Cauley",
      "Takumi Kanaya",
      "Cameron Young",
      "Rickie Fowler",
      "Stephan Jaeger",
      "Zach Bauchou"
    ]
  }
]

COUNTRY_WORDS = [
    "United States", "England", "Canada", "Australia", "Japan", "South Korea", "Sweden",
    "Norway", "Austria", "Scotland", "Germany", "Ireland", "China", "Philippines",
    "South Africa", "Finland", "Chinese Taipei", "Denmark", "France", "Northern Ireland",
    "Argentina", "Venezuela", "Colombia"
]

def normalize_name(name: str) -> str:
    if not name:
        return ""
    text = unicodedata.normalize("NFKD", name)
    text = "".join(ch for ch in text if not unicodedata.combining(ch))
    text = text.replace("’", "'").replace("‘", "'").replace("`", "'")
    text = text.replace(".", "").replace("-", " ")
    text = re.sub(r"\bjt\b", "j t", text, flags=re.I)
    text = re.sub(r"\bjj\b", "j j", text, flags=re.I)
    text = re.sub(r"\baj\b", "a j", text, flags=re.I)
    text = re.sub(r"[^A-Za-z0-9' ]+", " ", text)
    text = re.sub(r"\s+", " ", text).strip().lower()
    return text

def score_to_int(score_str: str):
    if score_str is None:
        return None
    score_str = score_str.strip().upper()
    if score_str in {"", "-", "--"}:
        return None
    if score_str == "E":
        return 0
    m = re.fullmatch(r"([+-])(\d+)", score_str)
    if m:
        value = int(m.group(2))
        return -value if m.group(1) == "-" else value
    if re.fullmatch(r"-?\d+", score_str):
        return int(score_str)
    return None

def cut_score(r1, r2, par):
    if r1 is None or r2 is None:
        return None
    return ((r1 + r2) - (par * 2)) * 2 + 10

def get_text(url: str):
    headers = {
        "User-Agent": "Mozilla/5.0",
        "Accept-Language": "en-US,en;q=0.9",
        "Cache-Control": "no-cache",
        "Pragma": "no-cache",
    }
    resp = requests.get(url, headers=headers, timeout=25)
    resp.raise_for_status()
    return resp.text

def extract_par(text: str):
    m = re.search(r"\bPar\s+(\d+)\b", text)
    return int(m.group(1)) if m else 72

def clean_name(raw: str) -> str:
    raw = re.sub(r"【\d+†[^】]*】", "", raw)
    for country in COUNTRY_WORDS:
        raw = raw.replace(country, " ")
    raw = re.sub(r"\s+", " ", raw).strip(" -")
    return raw

def parse_text_leaderboard(text: str):
    par = extract_par(text)
    rows = []
    for raw_line in text.splitlines():
        line = re.sub(r"\s+", " ", raw_line).strip()
        if not line:
            continue
        line = re.sub(r"【\d+†[^】]*】", "", line).strip()
        line = line.replace("Image:", "").strip()

        made_cut = re.match(
            r"^(?:T?\d+|-)\s*(.+?)\s+([+-]\d+|E)\s+(\d{2})\s+(\d{2})\s+(\d{2})\s+(\d{2})\s+(\d{3})\b",
            line
        )
        if made_cut:
            name, score, r1, r2, r3, r4, total = made_cut.groups()
            name = clean_name(name)
            rows.append({
                "name": name,
                "display_score": score,
                "score": score_to_int(score),
                "status": "OK",
                "r1": int(r1),
                "r2": int(r2),
                "r3": int(r3),
                "r4": int(r4),
                "total": int(total),
                "par": par,
                "source_line": line,
            })
            continue

        cut_or_other = re.match(
            r"^(?:T?\d+|-)\s*(.+?)\s+(CUT|WD|DQ)\s+(\d{2}|--)\s+(\d{2}|--)",
            line
        )
        if cut_or_other:
            name, status, r1, r2 = cut_or_other.groups()
            name = clean_name(name)
            r1v = int(r1) if r1.isdigit() else None
            r2v = int(r2) if r2.isdigit() else None
            rows.append({
                "name": name,
                "display_score": status,
                "score": cut_score(r1v, r2v, par) if status == "CUT" else None,
                "status": status,
                "r1": r1v,
                "r2": r2v,
                "r3": None,
                "r4": None,
                "total": None,
                "par": par,
                "source_line": line,
            })
    return par, rows

def fetch_leaderboard():
    errors = []
    for label, url in [("mirror", TEXT_MIRROR_URL), ("espn", ESPN_URL)]:
        try:
            text = get_text(url)
            par, rows = parse_text_leaderboard(text)
            if rows:
                return {
                    "source": label,
                    "url": url,
                    "par": par,
                    "rows": rows,
                    "row_count": len(rows),
                    "errors": errors,
                }
            errors.append(f"{label}: parsed 0 rows")
        except Exception as e:
            errors.append(f"{label}: {e}")
    return {
        "source": "none",
        "url": None,
        "par": 72,
        "rows": [],
        "row_count": 0,
        "errors": errors,
    }

def build_name_index(rows):
    return {normalize_name(row["name"]): row for row in rows}

def compute_pool():
    lb = fetch_leaderboard()
    rows = lb["rows"]
    name_index = build_name_index(rows)
    pick_counts = Counter(g for player in PLAYERS for g in player["golfers"])

    players_detail = []
    scoreboard = []

    for player in PLAYERS:
        golfer_rows = []
        for golfer in player["golfers"]:
            match = name_index.get(normalize_name(golfer))
            golfer_rows.append({
                "name": golfer,
                "picked_by": pick_counts[golfer],
                "display_score": match["display_score"] if match else "-",
                "score": match["score"] if match else None,
                "status": match["status"] if match else "MISSING",
                "r1": match["r1"] if match else None,
                "r2": match["r2"] if match else None,
                "par": match["par"] if match else lb["par"],
                "matched_name": match["name"] if match else None,
                "is_counted": False,
            })

        sortable = [g for g in golfer_rows if g["score"] is not None]
        counted_names = set(id(g) for g in sorted(sortable, key=lambda x: x["score"])[:7])
        total_score = 0
        counted_count = 0
        for g in golfer_rows:
            if id(g) in counted_names:
                g["is_counted"] = True
                total_score += g["score"]
                counted_count += 1

        entry = {
            "player": player["player"],
            "total_score": total_score if counted_count == 7 else None,
            "counted_golfers": counted_count,
            "golfers": golfer_rows,
        }
        players_detail.append(entry)
        scoreboard.append({
            "player": player["player"],
            "total_score": entry["total_score"],
            "counted_golfers": counted_count,
        })

    scoreboard.sort(key=lambda x: (x["total_score"] is None, x["total_score"] if x["total_score"] is not None else 999999, x["player"]))
    return {
        "tournament_id": TOURNAMENT_ID,
        "leaderboard_source": lb["source"],
        "leaderboard_url": lb["url"],
        "par": lb["par"],
        "leaderboard_rows": lb["row_count"],
        "errors": lb.get("errors", []),
        "scoreboard": scoreboard,
        "players": players_detail,
    }

@app.get("/api/leaderboard")
def api_leaderboard():
    return jsonify(fetch_leaderboard())

@app.get("/api/pool")
def api_pool():
    return jsonify(compute_pool())

@app.get("/")
def index():
    return send_from_directory("static", "index.html")

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8000, debug=True)
