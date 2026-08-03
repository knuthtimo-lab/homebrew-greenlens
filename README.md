# Homebrew Tap for GreenLens

Install the GreenLens CLI with Homebrew:

```bash
brew install knuthtimo-lab/greenlens/greenlens
```

The command automatically adds this tap. Alternatively:

```bash
brew tap knuthtimo-lab/greenlens
brew install greenlens
```

## What it installs

[`greenlenspro-cli`](https://www.npmjs.com/package/greenlenspro-cli) provides offline houseplant care guidance, common symptom diagnosis, plant-name matching, and room-light interpretation.

```bash
greenlens care Monstera
greenlens diagnose "yellow leaves"
greenlens light-meter 1500
```

For camera-based identification and care tracking, visit [GreenLens Pro](https://greenlenspro.com).

## Maintaining the formula

When a new CLI version is published to npm, update `Formula/greenlens.rb` with the npm tarball URL and its SHA-256 checksum:

```bash
node -e "fetch('https://registry.npmjs.org/greenlenspro-cli/-/greenlenspro-cli-VERSION.tgz').then(async r => console.log(require('crypto').createHash('sha256').update(Buffer.from(await r.arrayBuffer())).digest('hex')))"
```

Then validate on macOS or Linux:

```bash
brew install --build-from-source knuthtimo-lab/greenlens/greenlens
brew test greenlens
```
