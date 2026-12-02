# .github

Default community health files for [JoeKarlsson](https://github.com/JoeKarlsson)'s repositories. GitHub shows [`SECURITY.md`](SECURITY.md) on every repo I own that doesn't have its own.

## IndexNow actions

My GitHub Pages sites tell IndexNow (Bing, Yandex, Seznam, Naver, Yep) which pages each deploy changed, so they recrawl them right away. Each site serves its key as `/<key>.txt`.

- [`indexnow/submit`](indexnow/submit/action.yml), after the deploy: sends every page in the live sitemap, which suits sites with a handful of pages.
- Big sites add [`indexnow/changed`](indexnow/changed/action.yml) to the build job, before the Pages artifact is uploaded. It hashes each sitemap page against the live deploy's hashes, and `submit` with `changed-only: 'true'` sends just those.
