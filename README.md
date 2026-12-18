# catcher-songs

Official song database for catcher.

### Adding New Songs
---
#### Before submitting a new song, please make sure it follows these rules:

- No **NSFW**, **explicit**, or otherwise **inappropriate** content.
- Make sure all submitted assets are **relevant** to the song.
- Do not include **malicious files** or **misleading metadata**.

---

To add a new song, fork this repository, add your song under `list/`, then submit a pull request.

**Do not modify or remove existing songs, including their IDs, metadata, charts, or assets, unless necessary.
If any modifications to existing songs are made, clearly state the reason in your pull request.**

Make sure your song follows the existing directory structure and includes a valid `chart.json` and `audio.ogg`.

All files must be smaller than 100 MiB to comply with GitHub's file size limit.

Include downloadable files in the `.files` metadata.

#### Updating the Index

Every new song must also be registered in `index.json` so that catcher can discover it.

Add the song ID to the `songs` array:

```json
{
    "songs": [
        "...",
        "your-song-id"
    ]
}
```

The song ID must match the name of its directory under `list/`.