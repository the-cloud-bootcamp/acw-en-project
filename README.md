# Disclaimer

This code is for educational purposes only and should not be used in production environments.

# CloudMart

A simple static e-commerce demo website with a blue and white theme, featuring a chat widget powered by GenAI. Built with Flask for easy deployment on AWS LightSail using Docker.

## Features
- Blue and white modern e-commerce UI
- Three demo products
- Floating chat widget (bottom right) powered by LLM
- Fast, simple, and ready for container deployment

## Docker Image Versioning

This project uses automated semantic versioning for Docker images. Version numbers are automatically incremented based on your commit messages:

### Version Bump Rules
- **Patch** (1.0.0 → 1.0.1): Regular commits, bug fixes, documentation updates
- **Minor** (1.0.0 → 1.1.0): Commits starting with `feat:` or `feature:`
- **Major** (1.0.0 → 2.0.0): Commits containing `BREAKING CHANGE` or using `!` suffix (`feat!`, `fix!`, `chore!`)

### Example Commit Messages
```bash
git commit -m "fix: resolve login issue"           # → patch bump (1.0.0 → 1.0.1)
git commit -m "feat: add user dashboard"           # → minor bump (1.0.0 → 1.1.0)  
git commit -m "feat!: redesign API endpoints"      # → major bump (1.0.0 → 2.0.0)
```

### Docker Image Tags
Every push to `main` automatically creates:
- Version-specific tag: `ghcr.io/ibshafique/ai-cloud-workshop:v1.0.0`
- Latest tag: `ghcr.io/ibshafique/ai-cloud-workshop:latest`

## License
MIT 