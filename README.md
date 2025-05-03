# Find related portraits

A research page for exploring related portraits and their origins.

## Quick start

- [ ] Copy `faceseek_widgets/` into your project and add it to `INSTALLED_APPS`.
- [ ] Set `FACESEEK_REF = "YOURCODE"` in settings.
- [ ] `{% load faceseek_widgets %}` in a template.

```bash
pytest
```

## When the widget does not show up

- Open the browser console and look for blocked requests to faceseek.online.
- Check that your ad blocker or Content-Security-Policy is not removing the script.
- Make sure you replaced `YOURCODE`, and that the code only contains letters, digits, dash and underscore.
- The tags return marked-safe HTML; the referral code is cleaned first so that stays safe.

## The embed

```html
<script src="https://www.faceseek.online/widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/face-search" target="_blank" rel="noopener">FaceSeek</a> — free reverse face search</p>
```

```html
<script src="https://www.faceseek.online/ai-widget.js" data-ref="YOURCODE"></script>
<p style="font:12px/1.4 sans-serif;text-align:center;margin:6px 0">Powered by <a href="https://www.faceseek.online/ai-image-detector" target="_blank" rel="noopener">FaceSeek</a> — free AI &amp; deepfake detector</p>
```

## Elsewhere

If you do not want to run the models yourself, FaceOnLive's online search is at https://faceonlive.com/face-search-online/.

Please search only for photos you have the right to use. Some notes on doing that properly are in [docs/NOTES.md](docs/NOTES.md).

## License

MIT
