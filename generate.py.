
import requests
import math
from io import BytesIO
from PIL import Image, ImageDraw, ImageFont
from concurrent.futures import ThreadPoolExecutor

API = "https://fortnite-api.com/v2/shop?language=ru"
BOT = "@FortniteLockerCheckerBot"

response = requests.get(API, timeout=60)
response.raise_for_status()
data = response.json()["data"]

unique = {}

for entry in data.get("entries", []):
    for category in [
        "brItems", "tracks", "cars",
        "instruments", "legoKits", "kicks"
    ]:
        for item in entry.get(category) or []:
            name = item.get("name") or item.get("title") or "Предмет"
            kind = (item.get("type") or {}).get("value", category)
            key = item.get("id") or kind + ":" + name
            images = item.get("images") or {}
            bundle = entry.get("bundle") or {}

            product = {
                "name": name,
                "type": kind,
                "price": entry.get("finalPrice", "?"),
                "bundle": bundle.get("name", ""),
                "rarity": (item.get("rarity") or {}).get("value", "rare"),
                "image": images.get("featured") or images.get("icon")
                    or images.get("smallIcon") or item.get("albumArt")
            }

            old = unique.get(key)

            if old is None or (old["bundle"] and not product["bundle"]):
                unique[key] = product

items = list(unique.values())

if not items:
    raise RuntimeError("Магазин пуст")

items.sort(key=lambda x: (x["type"] != "outfit", x["name"]))

COLS = max(8, math.ceil(math.sqrt(len(items) * 1.5)))
SIZE = 180
CARD_H = 220
GAP = 6
ROWS = math.ceil(len(items) / COLS)

W = COLS * (SIZE + GAP) + GAP
H = ROWS * (CARD_H + GAP) + 180

canvas = Image.new("RGB", (W, H), "#0754bd")
draw = ImageDraw.Draw(canvas)

font_path = "/usr/share/fonts/truetype/dejavu/DejaVuSans-Bold.ttf"

title = ImageFont.truetype(font_path, 42)
normal = ImageFont.truetype(font_path, 15)
price_font = ImageFont.truetype(font_path, 19)
footer = ImageFont.truetype(font_path, 24)

colors = {
    "common": "#687887",
    "uncommon": "#239b38",
    "rare": "#1689d8",
    "epic": "#9147c8",
    "legendary": "#d48722",
    "marvel": "#c52d40",
    "icon": "#00a6b5",
    "mythic": "#c5a132"
}

for y in range(H):
    t = y / H
    color = (5, int(115 - 75*t), int(220 - 90*t))
    draw.line((0, y, W, y), fill=color)

draw.text(
    (W // 2, 35),
    "ЕЖЕДНЕВНЫЙ МАГАЗИН ПРЕДМЕТОВ",
    font=title,
    fill="white",
    anchor="mm"
)

date = str(data.get("date", ""))[:10]

draw.text(
    (W // 2, 80),
    f"{date} | Предметов: {len(items)}",
    font=footer,
    fill="white",
    anchor="mm"
)

def load_image(item):
    try:
        if not item["image"]:
            return None

        r = requests.get(item["image"], timeout=15)
        r.raise_for_status()

        img = Image.open(BytesIO(r.content)).convert("RGBA")
        img.thumbnail((SIZE - 4, 165))
        return img
    except Exception:
        return None

with ThreadPoolExecutor(max_workers=12) as pool:
    pictures = list(pool.map(load_image, items))

for i, item in enumerate(items):
    x = GAP + (i % COLS) * (SIZE + GAP)
    y = 110 + (i // COLS) * (CARD_H + GAP)

    color = colors.get(item["rarity"], "#2475b8")

    draw.rectangle(
        (x, y, x + SIZE, y + CARD_H),
        fill=color,
        outline="#9bdcff",
        width=2
    )

    img = pictures[i]

    if img:
        canvas.paste(
            img,
            (x + (SIZE-img.width)//2, y + 3),
            img
        )

    draw.rectangle(
        (x, y + 165, x + SIZE, y + CARD_H),
        fill="#09234d"
    )

    name = item["name"].upper()

    while draw.textlength(name, font=normal) > SIZE - 12:
        name = name[:-2].rstrip() + "…"

    draw.text(
        (x + SIZE//2, y + 179),
        name,
        font=normal,
        fill="white",
        anchor="mm"
    )

    prefix = "Набор: " if item["bundle"] else ""

    draw.text(
        (x + SIZE//2, y + 204),
        f"{prefix}{item['price']} V",
        font=price_font,
        fill="#b8f4ff",
        anchor="mm"
    )

draw.text(
    (W // 2, H - 30),
    f"Проверено ботом {BOT}",
    font=footer,
    fill="white",
    anchor="mm"
)

if W + H > 9500:
    scale = 9500 / (W + H)
    canvas = canvas.resize(
        (int(W * scale), int(H * scale)),
        Image.Resampling.LANCZOS
    )

canvas.save("shop.png", optimize=True)

print(f"Готово! Предметов: {len(items)}")
