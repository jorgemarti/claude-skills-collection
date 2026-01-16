# Claude Skills Collection

A curated collection of Claude Code skills for cloud infrastructure and security engineering.

## 🎯 What Are Skills?

Skills are modular packages that extend Claude's capabilities with specialized knowledge, workflows, and tools. They transform Claude from a general-purpose assistant into a domain expert equipped with procedural knowledge for specific tasks.

## Awesome skills by other people

Don't forget checking official [Antrophic skills](https://github.com/anthropics/skills/tree/main#try-in-claude-code-claudeai-and-the-api) for awesome skills that work with xslx, pdf, docx etc.

## 📦 Available Skills in my repo

| Skill | Description | Use Cases |
|-------|-------------|-----------|
| [drawio-cloud-architect](skills/drawio-cloud-architect/) | Generate professional draw.io architecture diagrams using official cloud provider shapes (AWS, Azure, GCP, Kubernetes) | Infrastructure diagrams, security architecture, network topology |

## 🚀 Installation

### Option 1: Clone Entire Repository (Recommended for Teams)

```bash
# Clone to your Claude Code skills directory
git clone https://github.com/YOUR_USERNAME/claude-skills-collection.git ~/.claude/skills-repo

# Symlink specific skills you want to use
ln -s ~/.claude/skills-repo/skills/drawio-cloud-architect ~/.claude/skills/drawio-cloud-architect
```

### Option 2: Download Individual Skill

```bash
# Download and extract a specific skill
cd ~/.claude/skills
curl -L https://github.com/YOUR_USERNAME/claude-skills-collection/archive/main.tar.gz | tar -xz --strip-components=2 claude-skills-collection-main/skills/drawio-cloud-architect
```

### Option 3: Project-Specific Installation

For project-specific skills, place them in your project's `.claude/skills/` directory:

```bash
# From your project root
mkdir -p .claude/skills
cp -r /path/to/drawio-cloud-architect .claude/skills/
```

## 📁 Repository Structure

```
claude-skills-collection/
├── README.md                 # This file
├── LICENSE                   # MIT License
├── CONTRIBUTING.md           # How to contribute
└── skills/
    └── drawio-cloud-architect/
        ├── SKILL.md          # Main skill definition
        ├── references/       # Shape libraries and styling guides
        └── examples/         # Working diagram examples
```

## 🔧 Skill Anatomy

Each skill follows this structure:

```
skill-name/
├── SKILL.md              # Required: Main instructions + YAML frontmatter
├── references/           # Optional: Documentation loaded on-demand
├── scripts/              # Optional: Executable code
├── assets/               # Optional: Templates, images, fonts
└── examples/             # Optional: Working examples
```

### SKILL.md Format

```yaml
---
name: skill-name
description: Clear description of what the skill does and when to use it
---

# Skill Name

Instructions for Claude to follow when this skill is activated.
```

## 🤝 Contributing

We welcome contributions! See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

### Adding a New Skill

1. Create a new directory under `skills/`
2. Add a `SKILL.md` with proper frontmatter
3. Include relevant references, scripts, or assets
4. Update this README's skill table
5. Submit a pull request

## 📋 Skill Ideas for Future Development

- [ ] `terraform-security-reviewer` - Review Terraform plans for security issues
- [ ] `kubernetes-manifest-generator` - Generate K8s manifests with security best practices
- [ ] `aws-well-architected` - Evaluate architectures against AWS Well-Architected Framework
- [ ] `incident-response-runbook` - Generate incident response documentation

## 📚 Resources

- [Claude Skills Documentation](https://support.claude.com/en/articles/12512198-how-to-create-custom-skills)
- [Anthropic Official Skills Repository](https://github.com/anthropics/skills)
- [Awesome Claude Skills](https://github.com/travisvn/awesome-claude-skills)

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

---

**Note**: These skills are designed for use with [Claude Code](https://docs.anthropic.com/claude-code) and may also work with other Claude interfaces that support the skills system.
