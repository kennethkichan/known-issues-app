# Known Issues support + privacy site

Static pages for App Store Connect's **Support URL** (`index.html`) and **Privacy Policy URL** (`privacy.html`).
No build step and no third-party requests. The game links to both from Settings (`App/Core/AppLinks.swift`).

- Support: `https://kennethkichan.github.io/known-issues-app/`
- Privacy: `https://kennethkichan.github.io/known-issues-app/privacy.html`

Contact address: hello@yeastoneast.com, the same one as Spinner's site.

**If version 1.0 ships without ads:** delete everything between `ADS:START` and `ADS:END` in both pages.

## Publish (its own small public repo)

Copy the folder out first, so the game's own repo never gets a nested one:

```bash
cp -R site ~/Developer/known-issues-app && cd ~/Developer/known-issues-app && git init && git symbolic-ref HEAD refs/heads/main && git add . && git commit -m "Known Issues support and privacy pages"
gh repo create known-issues-app --public --source . --push
gh api -X POST repos/kennethkichan/known-issues-app/pages -f "source[branch]=main" -f "source[path]=/"
```
