# Premium Frontend Designer

**Research first. Design with intention. Build distinctive websites.**

A reusable Agent Skill for **OpenAI Codex** and **Google Antigravity** that makes frontend development follow a professional UI/UX design process instead of falling back on predictable AI-generated templates.

[View the skill](./premium-frontend-designer/SKILL.md) · [Quick start](#quick-start) · [Manual installation](#manual-installation-no-terminal-required) · [Usage](#usage)

## Why this skill?

A short prompt such as “Create a professional website” can produce a familiar combination of generic typography, purple-blue gradients, identical feature cards and decorative animations. This skill directs the agent to research the project's industry, compare design directions, establish a purposeful visual system and test the implementation before calling it complete.

### What it does

- Researches relevant websites, typography, CSS palettes, icon libraries and motion techniques before implementation.
- Chooses fonts and color combinations that suit the brand, audience, accessibility needs and licensing constraints.
- Designs original layouts, navigation systems, iconography and SVG symbols where appropriate.
- Avoids automatic use of generic gradients, three-card sections, floating navigation, excessive rounding, glassmorphism and fade-up effects.
- Evaluates CSS, Motion, GSAP, Three.js and other suitable approaches for requested scroll effects and 3D experiences.
- Requires honest content, responsive layouts, keyboard accessibility, reduced-motion alternatives and performance checks.
- Preserves existing application functionality and reports what was actually tested.

## Quick start

### Option 1 — One-command installation (recommended)

**Requirements:** [Node.js](https://nodejs.org/) with `npx`, Git, an internet connection, and Codex or Antigravity installed. On Windows, open **Command Prompt (CMD)** by pressing `Win + R`, typing `cmd`, and pressing Enter. On macOS or Linux, open Terminal.

```bash
npx skills add mishramritunjai8-max/my-agent-skills --skill premium-frontend-designer -g
```

Review the installer prompts, select Codex and/or Antigravity, and confirm the installation. If `npx` asks to download the Skills CLI package, review and confirm that prompt too. The `-g` flag makes the skill available across projects. No PowerShell is required.

To target the two agents directly:

```bash
npx skills add mishramritunjai8-max/my-agent-skills --skill premium-frontend-designer -g -a codex -a antigravity
```

To install for only the current project, run this from the project directory instead:

```bash
npx skills add mishramritunjai8-max/my-agent-skills --skill premium-frontend-designer -a codex -a antigravity
```

Verify a global CLI installation:

```bash
npx skills list -g
```

Then start a new conversation in your coding agent. If the skill is not visible, restart the application and check its skill selector. For standalone Antigravity IDE, see the global directory fallback below if the installer does not register it.

### Option 2 — Install directly inside Codex

If your Codex installation includes the built-in skill installer, enter the following **in the Codex chat**, not in CMD:

```text
$skill-installer Install the premium-frontend-designer skill from https://github.com/mishramritunjai8-max/my-agent-skills/tree/main/premium-frontend-designer
```

Review the download/install request. Start a new conversation or restart Codex if necessary. Select the newly installed skill using `$` or `/skills` in supported Codex interfaces.

## Manual installation (no terminal required)

1. Open this [GitHub repository](https://github.com/mishramritunjai8-max/my-agent-skills).
2. Click **Code → Download ZIP** and extract the downloaded ZIP file.
3. Copy the entire `premium-frontend-designer` folder, including its `SKILL.md` file.
4. Open the appropriate skills directory below. Create any missing folders.
5. Paste the copied folder into that directory, keeping the name `premium-frontend-designer`.
6. Restart the coding agent or open a new conversation.

| Agent | Windows global directory (paste into File Explorer address bar) | macOS / Linux global directory |
| --- | --- | --- |
| Codex | `%USERPROFILE%\.agents\skills` | `~/.agents/skills/` |
| Antigravity App / CLI | `%USERPROFILE%\.agents\skills` | `~/.agents/skills/` |
| Standalone Antigravity IDE | `%USERPROFILE%\.gemini\config\skills` | `~/.gemini/config/skills/` |

Antigravity also supports its `.gemini/config/skills` global directory across surfaces. Skills in that directory take priority over same-name skills in the shared directory in the App/CLI. Avoid keeping conflicting versions. For older Antigravity IDE versions, the documented legacy directory is `~/.gemini/antigravity/skills/`.

For project-only manual installation in either agent, copy the folder into your project's `.agents/skills/` directory.

The installed structure must look like this:

```text
skills/
└── premium-frontend-designer/
    └── SKILL.md
```

Do not paste a loose `SKILL.md` into the main `skills` directory. On Windows, enable **View → Show → File name extensions** to make sure the file is not named `SKILL.md.txt`.

## Usage

These prompts are entered in the **agent chat box**, not the operating system terminal.

### OpenAI Codex

```text
$premium-frontend-designer Create a professional landing page for my business.
```

In Codex CLI or IDE extensions, type `$` or open `/skills` to find the skill. In the ChatGPT desktop skill picker, use `@` where applicable.

### Google Antigravity

```text
/premium-frontend-designer Create a professional landing page for my business.
```

Select the skill from the slash menu where supported, or explicitly ask the agent to use `premium-frontend-designer`. Check **Customizations** in the agent side panel if it is not visible. In Antigravity CLI, `/skills reload` refreshes the skill list.

### Example prompts

Prefix any of the following with the appropriate activation command above:

**Portfolio**

```text
Design a distinctive developer portfolio with expressive typography, an original navigation system and responsive project showcases. Research first and explain your visual direction before coding.
```

**Landing page**

```text
Build a premium website for an engineering training institution. Use industry-specific visual research, licensed assets and a clear conversion journey. Avoid generic AI design patterns.
```

**3D and motion**

```text
Create a scroll-driven product landing page with purposeful 3D animation. Research suitable motion libraries, provide mobile and reduced-motion fallbacks, and test the animation under rapid and reverse scrolling.
```

**Redesign**

```text
Audit my existing frontend and redesign it using a deliberate visual system. Preserve working routes, forms, backend integrations and accessibility. Verify the result in the browser.
```

### Verify that the skill is active

```text
Use the premium-frontend-designer skill. Identify the skill file you loaded and summarize its mandatory research process, anti-template rules and quality gates. Do not write code yet.
```

Confirm that the agent actually loaded the skill from the installed location; a plausible summary alone is not proof. Check the skill picker or the loaded-skill indicator when available.

## Design workflow

| Stage | Expected output |
| --- | --- |
| 1. Understand | Audience, purpose, content and existing project constraints |
| 2. Research | Relevant reference sites, real source URLs and licensed design assets |
| 3. Design | Compared visual directions, typography, color tokens, layout and motion decisions |
| 4. Implement | Original, responsive frontend using the appropriate project stack |
| 5. Validate | Browser checks, accessibility, functional testing and performance observations |
| 6. Report | Actual results, remaining limitations and source references |

## Research starting points

| Design area | Resources |
| --- | --- |
| Typography | [Fontshare](https://www.fontshare.com/), [Typewolf](https://www.typewolf.com/), [Fonts In Use](https://fontsinuse.com/) |
| Color systems | [Coolors](https://coolors.co/), [Radix Colors](https://www.radix-ui.com/colors), [Open Props](https://open-props.style/) |
| Icons | [Material Symbols](https://fonts.google.com/icons), [Phosphor](https://phosphoricons.com/), [Tabler](https://tabler.io/icons) |
| Design inspiration | [Awwwards](https://www.awwwards.com/), [Land-book](https://land-book.com/), [Lapa Ninja](https://www.lapa.ninja/) |
| UI components | [21st.dev](https://21st.dev/), [Aceternity UI](https://ui.aceternity.com/), [Magic UI](https://magicui.design/) |
| Motion and 3D | [Motion](https://motion.dev/), [GSAP](https://gsap.com/), [Three.js](https://threejs.org/), [React Three Fiber](https://r3f.docs.pmnd.rs/) |
| Quality assurance | [Playwright](https://playwright.dev/), [web.dev](https://web.dev/) |

These are starting points, not mandatory dependencies or endorsements. Research relevant alternatives and verify the licenses of any assets or code used.

## Update or remove the skill

If installed using Skills CLI, check for updates and update the named global skill:

```bash
npx skills check
npx skills update premium-frontend-designer -g
```

To uninstall the global skill:

```bash
npx skills remove --global premium-frontend-designer
```

For manual installs, replace or remove only the `premium-frontend-designer` folder in the chosen skills directory. Avoid deleting other skills.

## Troubleshooting

| Problem | What to do |
| --- | --- |
| `npx` is not recognized | Install Node.js LTS, then reopen CMD or Terminal. |
| Repository or skill not found | Verify the repository URL, access permissions, folder name and `name` in the YAML frontmatter. |
| Skill not visible in Codex | Check the global/project directory and restart Codex. |
| Skill not visible in Antigravity IDE | Copy the folder into `.gemini/config/skills/` and check Customizations. |
| Agent cannot browse | Enable supported web/browser access if available; ask it to report the research limitation instead of inventing sources. |
| Animation or browser tests unavailable | Require the agent to report untested behavior and provide a verification checklist. |

## Repository structure

```text
my-agent-skills/
├── README.md
└── premium-frontend-designer/
    └── SKILL.md
```

## Requirements and limitations

The skill itself is instruction-only and requires no paid API key. The coding agent, web access, development dependencies and any third-party assets or services may have their own requirements, pricing and licenses. A skill guides an agent; it does not guarantee original design, bug-free code, universal browser compatibility or successful tests. Verify the generated frontend before deployment.

## Documentation

- [Agent Skills open standard](https://agentskills.io/)
- [Codex skills documentation](https://developers.openai.com/codex/skills)
- [Antigravity skills documentation](https://antigravity.google/docs/skills/)
- [Skills CLI commands](https://github.com/vercel-labs/skills/blob/main/docs/commands.md)

## Contributing

Suggestions, bug reports and improvements to the research workflow, accessibility checks and design guidance are welcome through GitHub issues or pull requests. Include a reproducible prompt or example when reporting a problem. Check the repository's license and permissions before redistributing modified copies.

---

Created by [Mritunjai Mishra](https://github.com/mishramritunjai8-max). If this skill helps your workflow, consider starring the repository.
