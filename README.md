# TDS Bob Demos

Demo hub site for the [TDS-Bob-Demos](https://github.com/TDS-Bob-Demos) GitHub organization.

**Live site:** [https://tds-bob-demos.github.io](https://tds-bob-demos.github.io)

## Adding a demo

1. Create a new `.md` file in `_demos/` (e.g. `_demos/my-demo.md`)
2. Add front matter:

   ```yaml
   ---
   title: My Demo
   description: Short description of the demo
   repo: my-demo-repo          # optional - links to GitHub repo
   tags: [python, api]         # optional
   ---
   ```

3. Write demo content below the front matter
4. Commit and push to `main` -- GitHub Pages deploys automatically

## Local development

```bash
bundle install
bundle exec jekyll serve
```

Then open [http://localhost:4000](http://localhost:4000).
