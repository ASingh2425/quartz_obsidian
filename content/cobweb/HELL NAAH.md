

hell_nah_meme.py
A tiny utility to represent the "Hell Nah" meme description and
produce captions / optional image renders.

Usage examples:
    from hell_nah_meme import get_description, make_caption, render_caption_image
    print(get_description())
    print(make_caption(style='tweet'))
    render_caption_image("hellnah_output.png", caption=make_caption())
"""

from datetime import datetime

DESCRIPTION = (
    "The “Hell Nah” meme is a popular reaction meme used to express extreme disbelief, "
    "disgust, or rejection — usually when something creepy, weird, or absurd happens. "
    "It often features people (or characters) saying or captioned with “HELL NAH” "
    "followed by “man…” or “that’s wild”, paired with dramatic images, zoom-ins, or reaction clips. "
    "It became especially viral on TikTok and Twitter (X) around 2023–2024, where users combined "
    "the phrase with eerie or unexpected videos, turning it into a mix of horror-comedy reaction "
    "and relatable online slang. The meme basically means: “Nope, I’m not dealing with that.”"
)


def get_description(short: bool = False) -> str:
    """
    Return the meme description.
    :param short: If True, return a one-line summary.
    """
    if short:
        return "“Hell Nah” — a reaction meme meaning ‘Nope, I’m not dealing with that.’ Used to reject or express disbelief."
    return DESCRIPTION


def make_caption(context: str = None, style: str = "short") -> str:
    """
    Construct a meme caption.
    :param context: Optional text describing the situation to react to.
    :param style: 'short', 'tweet', or 'dramatic'
    :return: caption string
    """
    base_phrases = {
        "short": "HELL NAH — not today, not ever.",
        "tweet": "HELL NAH. I can't with this.",
        "dramatic": "HELL NAH. That energy is canceled. Man… that's wild."
    }
    base = base_phrases.get(style, base_phrases["short"])
    if context:
        return f"{base} — {context}"
    return base


def format_for_platform(caption: str, platform: str = "twitter") -> str:
    """
    Simple formatter for different platforms (trims length for Twitter/X).
    :param caption: Caption text
    :param platform: 'twitter', 'instagram', 'reddit'
    """
    if platform == "twitter":
        # conservative 240 char trim (safer than 280)
        return caption if len(caption) <= 240 else caption[:237] + "..."
    if platform == "instagram":
        return caption  # IG supports long captions
    if platform == "reddit":
        return caption  # no special formatting here
    return caption


def render_caption_image(output_path: str, caption: str = None, width: int = 800, height: int = 400) -> str:
    """
    Render a basic image with the caption using Pillow (if installed).
    Returns the path to the saved image.
    If Pillow is not installed, raises ImportError.
    """
    caption = caption or make_caption()
    try:
        from PIL import Image, ImageDraw, ImageFont
    except ImportError as e:
        raise ImportError(
            "Pillow required to render images. Install with: pip install pillow"
        ) from e

    # Create canvas
    img = Image.new("RGB", (width, height), color=(30, 30, 30))
    draw = ImageDraw.Draw(img)

    # Choose a font (default fallback)
    try:
        font = ImageFont.truetype("arial.ttf", size=42)
    except Exception:
        font = ImageFont.load_default()

    # Simple centered text wrapping
    max_width = width - 40
    words = caption.split()
    lines = []
    line = ""
    for w in words:
        test = f"{line} {w}".strip()
        if draw.textsize(test, font=font)[0] <= max_width:
            line = test
        else:
            lines.append(line)
            line = w
    if line:
        lines.append(line)

    # Draw lines centered
    total_text_h = sum(draw.textsize(l, font=font)[1] + 10 for l in lines)
    y = (height - total_text_h) // 2
    for l in lines:
        w, h = draw.textsize(l, font=font)
        x = (width - w) // 2
        # white text with a slight black shadow for readability
        draw.text((x + 2, y + 2), l, font=font, fill=(0, 0, 0))
        draw.text((x, y), l, font=font, fill=(255, 255, 255))
        y += h + 10

    # small footer timestamp
    footer = f"Generated {datetime.utcnow().isoformat(timespec='seconds')}Z"
    f_w, f_h = draw.textsize(footer, font=ImageFont.load_default())
    draw.text((width - f_w - 8, height - f_h - 6), footer, font=ImageFont.load_default(), fill=(180, 180, 180))

    img.save(output_path)
    return output_path


if __name__ == "__main__":
    # Quick demo when run as a script
    print("One-line:", get_description(short=True))
    print()
    print("Full desc:\n", get_description())
    print()
    print("Caption (tweet):", format_for_platform(make_caption("When the group chat starts drama"), "twitter"))

    # Attempt to render an image (wrap in try to avoid crash if Pillow missing)
    try:
        path = render_caption_image("hellnah_demo.png", caption=make_caption(style="dramatic"))
        print(f"Saved demo image to {path}")
    except ImportError:
        print("Pillow not installed; skipping image render demo. Install pillow to enable image output.")

[[WHY ARE YOU RUNNIN]][[AWW SHHH HERE WE GO AGAIN]]