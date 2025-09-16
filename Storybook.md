# Setup

```bash
cd src/SIL.XForge.Scripture/ClientApp
npm install
```

If you get an error on missing dependencies, run:

```bash
cd src/SIL.XForge.Scripture/ClientApp
sudo npx playwright install-deps
```

# Usage

Run:

```bash
cd src/SIL.XForge.Scripture/ClientApp
npm run storybook
```

Or to start storybook without opening your web browser:

```bash
cd src/SIL.XForge.Scripture/ClientApp
npm run storybook -- --no-open
```


Run Storybook stories/tests headlessly (you must run storybook first):

```bash
cd src/SIL.XForge.Scripture/ClientApp
npm run test-storybook
```

# Accessing Storybook

After running Storybook, you can view it via http://localhost:6006/
