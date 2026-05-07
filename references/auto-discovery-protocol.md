# Auto-Discovery Protocol

What the orchestrator silently checks before asking the user any questions.
All checks are read-only. Present findings to the user for confirmation.

## Execution Checklist

### 1. Project Path Validation
- Verify path exists and is a directory
- List top-level files to get an overview

### 2. Git Repository Check
- Look for `.git/` directory
- If found: extract remote URL (`git remote -v`)
- Determine: GitHub? GitLab? Internal? No remote?
- Extract repo owner/name from URL if public

### 3. Open Source Indicators
- Check for: LICENSE, LICENSE.md, LICENSE.txt, COPYING
- Check for: README.md, README.rst, README
- Check for: CONTRIBUTING.md
- If git remote is public (github.com, gitlab.com, etc.): likely open source
- Record `IS_OPEN_SOURCE` flag

### 4. Language and Build Detection
- Look for build files: Makefile, CMakeLists.txt, Cargo.toml, package.json, go.mod, pom.xml, build.gradle, setup.py, pyproject.toml, Kbuild, Kconfig
- Look for source dirs: src/, lib/, app/, cmd/, drivers/, kernel/, mm/, net/, fs/, arch/
- Detect primary language from file extensions
- Detect build system from config files

### 5. Test Detection
- Look for test dirs: test/, tests/, __tests__/, spec/, selftests/
- Look for test configs: pytest.ini, jest.config.*, .mocha*, unittest patterns
- Look for CI: .github/workflows/, .gitlab-ci.yml, Jenkinsfile
- Look for benchmark dirs: bench/, benchmark/, perf/

### 6. Semcode Database Check
- Look for `<project_path>/.semcode.db/` or `<project_path>/.semcode/`
- If found: record path. Semcode MCP tools can be used for deep code analysis.
- Note: semcode is most useful for C/C++/Rust projects but works on any indexed codebase

### 7. Documentation Discovery
- If open source + GitHub repo:
  - Check docs/ directory
  - Check README for links to documentation websites
  - Note: skill-seekers `scrape_docs` or `scrape_github` can fetch external docs
- If closed source:
  - Check docs/, doc/, documentation/ directories
  - Check for *.md, *.rst, *.pdf, *.txt files in project root and docs/

### 8. Existing Skill Scan
- List all skills in `~/.claude/skills/`
- Cross-reference with project domain (e.g., kernel project → kernel skill)
- Check for relevant slash commands in `~/.claude/commands/` or project `.claude/commands/`
- Note potentially useful skills that could be referenced in user's phases

### 9. Special Project Patterns
- If Makefile + Kconfig + arch/ + drivers/ present: likely Linux kernel or kernel module
- If Cargo.toml present: Rust project
- If go.mod present: Go project
- If package.json present: Node.js project
- If CMakeLists.txt present: C/C++ project with CMake
- Record project type for workflow generation context

## Reporting Format

After discovery, present a structured summary:

```
## Auto-Discovery Results

**Project**: [name from directory or git remote]
**Type**: [language] / [build system] / [project pattern]
**Open source**: yes/no ([evidence: license file / public remote])
**Semcode DB**: found at [path] / not found
**Build system**: [detected build files]
**Source structure**: [key directories]
**Tests**: [found at ...] / not detected
**CI**: [found ...] / not detected
**Documentation**: [found ...] / not detected
**Existing skills**: [list of potentially relevant skills]
```

Ask: "Is this accurate? Anything I missed or got wrong?"

## What NOT to do
- Do NOT run expensive operations (scrape_codebase, scrape_github) during discovery — save those for phase content generation
- Do NOT modify any project files
- Do NOT assume — always present findings for user confirmation
- Do NOT ask the user questions that discovery already answered
