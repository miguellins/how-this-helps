<div align="center">

# how-this-helps

**Understand how a repository or software tool fits your stack, role, and professional goals.**

[How it works](#how-it-works) | [Customize your profile](#customize-your-profile) | [Usage examples](#usage-examples)

</div>

`how-this-helps` is an AI Agent skill for producing hyper-personalized, evidence-based technical evaluations of GitHub repositories and software tools. It replaces generic feature summaries with practical explanations tied directly to your experience level, technologies, current work, and learning goals.

The skill inspects real project material before answering and keeps the result concise, objective, and free of marketing fluff.

## How It Works

1. **Profile validation**
   Read the embedded `USER PROFILE` block and verify that `Profession`, `Stack`, and `Professional Goal` are populated. If required values still contain placeholders, stop and ask for the missing details before analyzing the link.

2. **Repository and tool inspection**
   Fetch the actual repository or product documentation. Prioritize sources such as `README.md`, dependency manifests (`package.json`, `Cargo.toml`, `requirements.txt`, or `go.mod`), the primary directory layout, relevant source files, and official technical documentation. Do not infer capabilities from a project name or landing-page slogan.

3. **Personalized value mapping**
   Connect verified features and implementation details to your role, seniority, stack, professional goal, and current context. Include practical caveats when the tool is incompatible, redundant, immature, or excessive for your needs.

The final response follows a predictable format:

```text
Overall Purpose: ...

What It Is
...

How it can help you:
- ...

Caveats / When to Skip:
- ...
```

## Getting Started

Place the skill directory in your AI Agent skills folder:

```text
<YOUR_SKILLS_DIR>/how-this-helps/
|-- README.md
|-- SKILL.md
`-- agents/
    `-- openai.yaml
```

Then configure your profile in `SKILL.md` and invoke the skill with a repository or tool URL:

```text
Use $how-this-helps to evaluate https://github.com/fastify/fastify
```

> [!IMPORTANT]
> Complete the required profile fields before first use. The skill deliberately refuses to evaluate a link while `Profession`, `Stack`, or `Professional Goal` still contains an installation placeholder.

## Customize Your Profile

### Method 1: Permanent File Edit

Open `SKILL.md` and replace the bracketed values in the `USER PROFILE` section:

```markdown
# USER PROFILE (EDIT THIS SECTION UPON INSTALLATION)
- Profession: Senior Backend Engineer
- Stack: Go, Kubernetes, PostgreSQL, TypeScript
- Professional Goal: Design reliable distributed systems
- Current Context (Optional): Migrating a modular monolith to services
```

Changes made here become the default profile for future conversations.

### Method 2: Temporary In-Chat Override

Use `/profile` to inspect or update the effective profile for the current chat:

```text
/profile
```

```text
/profile Senior Backend Engineer, Go, Kubernetes
```

You can also provide a focused update directly in your prompt:

```text
/profile Switching focus to Rust and microservices.
```

Chat updates apply only to the current conversation. Edit `SKILL.md` to make them permanent.

## Usage Examples

### Standard Analysis

```text
https://github.com/prisma/prisma - How does this fit into my workflow?
```

The skill inspects Prisma's repository materials, identifies verified capabilities and constraints, and maps them to the database technologies, responsibilities, and goals in your profile.

### Update the Profile in Chat

```text
/profile Switching focus to Rust and microservices.
```

Then analyze a tool using that temporary context:

```text
https://github.com/tokio-rs/axum - Would this support my new focus?
```

### First Run with Missing Profile Fields

If the required fields still contain placeholders and you send:

```text
https://github.com/fastify/fastify
```

The skill pauses instead of generating a generic evaluation and asks for:

```text
- Profession and seniority
- Current technology stack
- Professional goal
- Current project or learning focus (optional)
```

Provide those details in chat to continue for the current session, or update `SKILL.md` for permanent use.

## Guardrails

- Base recommendations on inspected project files or official technical documentation.
- Request a pasted `README.md` or technical description when a URL is private, blocked, missing, or returns `404`.
- Reject links that do not identify a software repository, developer tool, or technical product.
- Scale the response to the project's actual scope instead of padding it with generic benefits.
