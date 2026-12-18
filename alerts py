"""Microsoft news alerts for GitHub Actions. Checks Microsoft's feeds once per run and sends new items to your phone through ntfy.sh. The topic name comes from the NTFY_TOPIC secret. """
import json
import os
import urllib.request
from pathlib import Path

import feedparser

TOPIC = os.environ.get("NTFY_TOPIC", "")

FEEDS = [
    "https://news.microsoft.com/source/feed/",           # Microsoft news
    "https://blogs.windows.com/feed/",                   # Windows blog
    "https://api.msrc.microsoft.com/update-guide/rss",   # security updates
]

MAX_ALERTS_PER_FEED = 5   # avoids a flood when many items appear at once
SEEN_FILE = Path(__file__).with_name("seen.json")


def notify(title, message, link=None):
    data = {"topic": TOPIC, "title": title, "message": message}
    if link:
        data["click"] = link  # tapping the notification opens this link
    request = urllib.request.Request(
        "https://ntfy.sh",
        data=json.dumps(data).encode("utf-8"),
        headers={"Content-Type": "application/json"},
    )
    urllib.request.urlopen(request, timeout=30).read()


def check_feeds():
    first_run = not SEEN_FILE.exists()
    seen = set() if first_run else set(json.loads(SEEN_FILE.read_text()))

    for url in FEEDS:
        feed = feedparser.parse(url)
        source = feed.feed.get("title", "Microsoft")

        new_items = []
        for entry in feed.entries:
            item_id = entry.get("id") or entry.get("link")
            if item_id and item_id not in seen:
                seen.add(item_id)
                new_items.append(entry)

        if first_run:
            continue  # first run only remembers what is already published

        for entry in new_items[:MAX_ALERTS_PER_FEED]:
            notify(entry.get("title", "New Microsoft update"), source, entry.get("link"))

        extra = len(new_items) - MAX_ALERTS_PER_FEED
        if extra > 0:
            notify(f"{extra} more updates from {source}", "Tap to see them all.",
                   feed.feed.get("link", url))

    SEEN_FILE.write_text(json.dumps(sorted(seen)))


if __name__ == "__main__":
    if not TOPIC:
        raise SystemExit("No NTFY_TOPIC secret found. Add it in the repository settings.")

    # A manual run from the Actions tab sends a test alert.
    if os.environ.get("GITHUB_EVENT_NAME") == "workflow_dispatch":
        notify("Microsoft alerts are working",
               "You'll get new Microsoft announcements here.",
               "https://news.microsoft.com")

    check_feeds()
