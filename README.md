# aegiduck

Tiny stories from a tiny apartment kitchen. Fancy dinner, grad student hours.

This is a plain static site. GitHub Pages serves it as it is, with no build step.

## Files

| File | What it is |
| --- | --- |
| `index.html` | The whole site: layout, the duck, and the editor |
| `data/stories.json` | Every story, in card order |
| `photos/` | Photos. `t-name.jpg` is the small version of `name.jpg` |
| `giscus-theme.css` | Colours for the comment box |
| `fonts/` | The two typefaces (Graduate and Crimson Pro) and their license |
| `.nojekyll` | Tells GitHub Pages to publish the files without processing them |

## Editing from the site

1. Open the site and press **editor** in the top right corner.
2. Follow the three steps shown there: get added to this repository, create a key on GitHub, paste the key.
3. **+ new story** adds a card. **edit this story** under a card changes or deletes it.

Saving writes to this repository, and the public site catches up in about a minute.

The key is a GitHub personal access token (classic) with the `public_repo` box ticked. It stays in the browser where it was pasted. **sign out** removes it. Anyone holding the key can write to public repositories its owner can write to, so treat it like a password and give it an expiry date.

## Adding another editor

Repository **Settings**, then **Collaborators and teams**, then **Add people**. Give them the **Write** role. They accept the invitation, then follow "Editing from the site" above.

## Comments

Every story card ends with a comment box (giscus). Comments are stored as GitHub Discussions in this repository, in the **Announcements** category, one discussion per story (titled with the story `id`). Anyone can read them; writing one needs a free GitHub account.

- Setup, done once: the giscus app must be installed on this repository (<https://github.com/apps/giscus>), and Discussions must be on (Settings → General → Features).
- Removing a comment: open the repository's **Discussions** tab, find the story, and use the comment's `…` menu (Hide or Delete). **Lock conversation** stops new comments on that story.
- `giscus-theme.css` sets the comment box colours.

## Editing by hand

`data/stories.json` can also be edited on GitHub directly. One story looks like this:

```json
{
  "id": "kimchi-pancake",
  "no": 16,
  "title": "Kimchi Pancake",
  "when": "rainy day",
  "story": "What it is and what was going on that day.",
  "tags": ["korean", "crispy"],
  "time": "15 min",
  "wash": "2",
  "effort": "Low",
  "ingredients": ["1 cup kimchi", "1/2 cup flour"],
  "methods": ["First step.", "Second step."],
  "tips": ["One thing that makes it better."],
  "results": "How it turned out.",
  "future": ["One thing to do better next time."],
  "photos": [{ "src": "photos/kimchi-pancake-1.jpg", "cap": "" }],
  "draft": false
}
```

Only `id`, `no` and `title` are needed. `no` decides the card order. `draft: true` shows the "duck's draft" sticker.
