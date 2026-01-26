# Everything Claude Code - Documentation

> Production-ready Claude Code plugin with agents, skills, commands, hooks, and rules.
> ชนะ Anthropic x Forum Ventures Hackathon (Sep 2025) และพัฒนามากว่า 10 เดือน

---

## Table of Contents

1. [Overview](#overview)
2. [Installation](#installation)
3. [Agents (ตัวแทนเฉพาะทาง)](#agents)
4. [Skills (ทักษะ/Workflow)](#skills)
5. [Commands (คำสั่ง)](#commands)
6. [Rules (กฎ)](#rules)
7. [Hooks (การทำงานอัตโนมัติ)](#hooks)
8. [Scripts](#scripts)
9. [MCP Configurations](#mcp-configurations)
10. [Workflows & Best Practices](#workflows--best-practices)
11. [Directory Structure](#directory-structure)

---

## Overview

**Everything Claude Code** คือ plugin สำหรับ Claude Code ที่รวบรวม:

- **10 Agents** - ตัวแทนเฉพาะทางสำหรับงานต่างๆ
- **15+ Skills** - Workflow patterns ที่ใช้ซ้ำได้
- **15 Commands** - คำสั่งลัด `/command`
- **8 Rules** - กฎบังคับสำหรับ security และ quality
- **Hooks** - Automation ที่ทำงานเมื่อเกิด event

### Core Philosophy

| หลักการ | รายละเอียด |
|---------|------------|
| **Immutability First** | ใช้ spread operators, ห้าม mutate state |
| **Many Small Files** | ไฟล์ขนาด 200-400 บรรทัด, สูงสุด 800 |
| **Test-Driven Development** | Coverage ขั้นต่ำ 80% |
| **Security By Default** | ตรวจ security ก่อนทุก commit |

---

## Installation

### วิธีที่ 1: ติดตั้งเป็น Plugin (แนะนำ)

```bash
# เพิ่ม marketplace
/plugin marketplace add affaan-m/everything-claude-code

# ติดตั้ง plugin
/plugin install everything-claude-code@everything-claude-code
```

### วิธีที่ 2: Copy ไฟล์เอง

```bash
# Copy agents
cp agents/*.md ~/.claude/agents/

# Copy skills
cp -r skills/* ~/.claude/skills/

# Copy commands
cp commands/*.md ~/.claude/commands/

# Copy rules
cp rules/*.md ~/.claude/rules/
```

### หลังติดตั้ง

1. **ตั้งค่า Package Manager:**
```bash
node scripts/setup-package-manager.js --global pnpm
# หรือ
export CLAUDE_PACKAGE_MANAGER=pnpm
```

2. **เพิ่มใน `~/.claude/settings.json`:**
```json
{
  "enabledPlugins": {
    "everything-claude-code@everything-claude-code": true
  }
}
```

3. **ตั้งค่า MCP (ถ้าต้องการ):**
   - Copy จาก `mcp-configs/mcp-servers.json`
   - ใส่ API keys ที่จำเป็น

---

## Agents

Agents คือ subagent เฉพาะทางที่มี tools และ model กำหนดไว้ อยู่ใน `/agents/`

### Core Development Agents

| Agent | หน้าที่ | Model | เมื่อไหร่ใช้ |
|-------|--------|-------|-------------|
| **planner** | วางแผน features และ refactoring | Opus | งานซับซ้อน, architectural changes |
| **architect** | ออกแบบระบบ | Opus | ตัดสินใจเรื่อง architecture |
| **tdd-guide** | Test-Driven Development | Opus | เขียน code ใหม่ทุกครั้ง |
| **code-reviewer** | Review code | Opus | หลังเขียน code เสร็จ |
| **security-reviewer** | ตรวจ security | Opus | Input handling, auth, API |

### Specialized Agents

| Agent | หน้าที่ | เมื่อไหร่ใช้ |
|-------|--------|-------------|
| **build-error-resolver** | แก้ build/TypeScript errors | Build fail |
| **e2e-runner** | E2E testing (Playwright) | ทดสอบ critical flows |
| **refactor-cleaner** | ลบ dead code | Maintenance |
| **doc-updater** | Update documentation | หลังเปลี่ยน code structure |
| **database-reviewer** | PostgreSQL/Supabase | Database operations |

### วิธีใช้ Agent

Agents ถูกเรียกอัตโนมัติผ่าน Task tool หรือ commands:

```
# ผ่าน command
/plan   → เรียก planner agent
/tdd    → เรียก tdd-guide agent

# ผ่าน Task tool (อัตโนมัติ)
Claude จะเรียก agent ที่เหมาะสมกับงาน
```

---

## Skills

Skills คือ workflow definitions ที่ใช้ซ้ำได้ อยู่ใน `/skills/`

### Core Skills

#### tdd-workflow
**Test-Driven Development Workflow**

```
RED Phase    → เขียน test ที่ fail
GREEN Phase  → เขียน code ขั้นต่ำให้ test ผ่าน
REFACTOR     → ปรับปรุง code โดย test ยังผ่าน
```

- บังคับ coverage 80%+
- ครอบคลุม Unit, Integration, E2E tests

#### iterative-retrieval
**Progressive Context Refinement**

แก้ปัญหา: "Subagent ต้องการ context อะไรบ้าง?"

```
Loop 4 phases:
1. Dispatch → ส่งงานให้ subagent
2. Evaluate → ประเมินผล
3. Refine  → ปรับปรุง context
4. Loop    → ทำซ้ำ (สูงสุด 3 รอบ)
```

#### security-review
**Security Checklist**

- OWASP Top 10 analysis
- Secrets detection
- Input validation
- SQL injection prevention
- XSS prevention

#### continuous-learning
**Auto-Extract Patterns**

เรียนรู้จาก session:
- ตรวจจับ patterns ที่ใช้ซ้ำ
- สร้าง reusable skills อัตโนมัติ
- Confidence scoring

### Domain Skills

| Skill | รายละเอียด |
|-------|------------|
| **backend-patterns** | API design, caching, database optimization |
| **frontend-patterns** | React, Next.js, state management |
| **coding-standards** | TypeScript, JavaScript best practices |
| **postgres-patterns** | PostgreSQL, Supabase patterns |
| **clickhouse-io** | ClickHouse analytics |
| **eval-harness** | Verification loops |
| **strategic-compact** | Context compaction timing |

---

## Commands

Commands คือ slash commands สำหรับเรียกใช้งานเร็ว อยู่ใน `/commands/`

### รายการ Commands ทั้งหมด

| Command | หน้าที่ | Agent ที่ใช้ |
|---------|--------|-------------|
| `/plan` | วางแผน implementation | planner |
| `/tdd` | Enforce TDD workflow | tdd-guide |
| `/code-review` | Review code quality | code-reviewer |
| `/e2e` | Generate/run E2E tests | e2e-runner |
| `/build-fix` | แก้ build errors | build-error-resolver |
| `/refactor-clean` | ลบ dead code | refactor-cleaner |
| `/update-docs` | Update documentation | doc-updater |
| `/update-codemaps` | Generate codemaps | doc-updater |
| `/test-coverage` | Check coverage | tdd-guide |
| `/verify` | Verification loop | - |
| `/checkpoint` | Save state | - |
| `/learn` | Extract patterns | - |
| `/eval` | Evaluate session | - |
| `/orchestrate` | Coordinate agents | - |
| `/setup-pm` | Configure package manager | - |

### วิธีใช้ Commands

```bash
# พิมพ์ command ใน Claude Code
/plan

# หรือพร้อม arguments
/tdd --coverage 90
```

---

## Rules

Rules คือกฎที่บังคับใช้เสมอ อยู่ใน `/rules/` และ copy ไปที่ `~/.claude/rules/`

### security.md - Security Guidelines

**ต้องตรวจก่อนทุก commit:**

- [ ] ไม่มี hardcoded secrets (API keys, passwords)
- [ ] Validate user input ทุกจุด
- [ ] ใช้ parameterized queries (ป้องกัน SQL injection)
- [ ] Sanitize HTML (ป้องกัน XSS)
- [ ] เปิด CSRF protection
- [ ] ตรวจ authentication/authorization
- [ ] Rate limiting ทุก endpoint
- [ ] Error messages ไม่เผย sensitive data

```typescript
// ผิด: Hardcoded secret
const apiKey = "sk-proj-xxxxx"

// ถูก: Environment variable
const apiKey = process.env.OPENAI_API_KEY
if (!apiKey) throw new Error('OPENAI_API_KEY not configured')
```

### coding-style.md - Code Style

**Immutability (สำคัญมาก):**

```typescript
// ผิด: Mutation
function updateUser(user, name) {
  user.name = name  // MUTATION!
  return user
}

// ถูก: Immutability
function updateUser(user, name) {
  return { ...user, name }
}
```

**File Organization:**
- ไฟล์ขนาด 200-400 บรรทัด, สูงสุด 800
- High cohesion, low coupling
- จัดตาม feature/domain ไม่ใช่ตาม type

### testing.md - Testing Requirements

**Coverage ขั้นต่ำ 80%**

ประเภท tests ที่ต้องมี:
1. **Unit Tests** - Functions, utilities
2. **Integration Tests** - APIs, database
3. **E2E Tests** - Critical user flows

**TDD Workflow:**
```
1. เขียน test (RED) → Test fail
2. เขียน code (GREEN) → Test pass
3. Refactor (IMPROVE) → Test ยังผ่าน
4. ตรวจ coverage (80%+)
```

### git-workflow.md - Git Standards

**Commit Format:**
```
<type>: <description>

<optional body>
```

Types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `perf`, `ci`

### agents.md - Agent Usage

**ใช้ agent โดยไม่ต้องรอถาม:**

| สถานการณ์ | Agent ที่ใช้ |
|-----------|-------------|
| Feature ซับซ้อน | planner |
| เขียน code เสร็จ | code-reviewer |
| Bug fix หรือ feature ใหม่ | tdd-guide |
| Architectural decision | architect |

### performance.md - Model Selection

| Model | ใช้เมื่อ |
|-------|---------|
| **Haiku 4.5** | Lightweight agents, pair programming |
| **Sonnet 4.5** | Main development work |
| **Opus 4.5** | Complex decisions, deep reasoning |

### patterns.md - Common Patterns

**API Response Format:**
```typescript
interface ApiResponse<T> {
  success: boolean
  data?: T
  error?: string
  meta?: { total: number; page: number; limit: number }
}
```

**Repository Pattern:**
```typescript
interface Repository<T> {
  findAll(filters?: Filters): Promise<T[]>
  findById(id: string): Promise<T | null>
  create(data: CreateDto): Promise<T>
  update(id: string, data: UpdateDto): Promise<T>
  delete(id: string): Promise<void>
}
```

### hooks.md - Hooks System

Hook Types:
- **PreToolUse** - ก่อน tool ทำงาน
- **PostToolUse** - หลัง tool ทำงาน
- **Stop** - เมื่อ session จบ

---

## Hooks

Hooks คือ automation ที่ทำงานเมื่อเกิด event อยู่ใน `/hooks/hooks.json`

### PreToolUse Hooks (ก่อน Tool ทำงาน)

| Trigger | Action | จุดประสงค์ |
|---------|--------|------------|
| `npm run dev` | BLOCK + แนะนำ tmux | ให้ใช้ tmux สำหรับ dev server |
| Long-running commands | Log reminder | แนะนำ tmux |
| `git push` | Log reminder | Review ก่อน push |
| สร้างไฟล์ `.md/.txt` | BLOCK | ป้องกันไฟล์ doc กระจาย |

### PostToolUse Hooks (หลัง Tool ทำงาน)

| Trigger | Action | จุดประสงค์ |
|---------|--------|------------|
| Edit `.ts/.tsx/.js/.jsx` | Prettier | Auto-format |
| Edit `.ts/.tsx` | TypeScript check | ตรวจ type errors |
| Edit code files | Warn console.log | เตือน debug logging |
| `gh pr create` | Log PR URL | เข้าถึง PR ง่าย |

### Session Hooks

| Hook | จุดประสงค์ |
|------|------------|
| SessionStart | Load context, detect package manager |
| SessionEnd | Save state, evaluate patterns |
| PreCompact | Save before context compaction |

### Stop Hook

| Hook | จุดประสงค์ |
|------|------------|
| Stop | Final console.log audit |

---

## Scripts

Scripts เป็น Node.js cross-platform อยู่ใน `/scripts/`

### Core Utilities (`scripts/lib/`)

**utils.js:**
- File operations (read, write, delete)
- Path handling (cross-platform)
- Git helpers
- JSON stdin parsing for hooks

**package-manager.js:**
- Auto-detect: npm, pnpm, yarn, bun
- Priority: env var → project config → lock file → fallback

### Hook Implementations (`scripts/hooks/`)

| Script | หน้าที่ |
|--------|--------|
| session-start.js | Load context เมื่อเริ่ม session |
| session-end.js | Save state เมื่อจบ session |
| pre-compact.js | Backup ก่อน compaction |
| suggest-compact.js | แนะนำเวลา compact |
| evaluate-session.js | Extract patterns |

### Running Tests

```bash
# Run all tests
node tests/run-all.js

# Run individual tests
node tests/lib/utils.test.js
node tests/lib/package-manager.test.js
node tests/hooks/hooks.test.js
```

---

## MCP Configurations

Pre-configured MCP servers อยู่ใน `/mcp-configs/mcp-servers.json`

รองรับ:
- GitHub API
- Supabase
- Vercel
- Railway
- และอื่นๆ

### วิธีใช้

1. Copy จาก `mcp-configs/mcp-servers.json`
2. ใส่ใน `~/.claude.json`
3. Replace placeholders ด้วย API keys จริง

**ข้อควรระวัง:** อย่าเปิด MCP ทั้งหมดพร้อมกัน
- Context window อาจลดจาก 200k → 70k
- เปิดแค่ที่ใช้จริง (<10 ต่อ project)

---

## Workflows & Best Practices

### Recommended Development Workflow

```
1. /plan        → วางแผน, รอ user confirm
2. /tdd         → เขียน test ก่อน, แล้วค่อย implement
3. /code-review → Review code ทันที
4. (auto)       → Security check via hooks
5. /e2e         → Test critical flows
6. git commit   → Commit with conventional format
```

### Quick Reference

| งาน | Command |
|-----|---------|
| วางแผน feature | `/plan` |
| Implement ด้วย TDD | `/tdd` |
| Review code | `/code-review` |
| แก้ build errors | `/build-fix` |
| Test critical flows | `/e2e` |
| ลบ dead code | `/refactor-clean` |
| Update docs | `/update-docs` |
| Check coverage | `/test-coverage` |
| ตั้งค่า package manager | `/setup-pm` |
| Extract learnings | `/learn` |

### Security Checklist (ก่อน Commit)

- [ ] ไม่มี hardcoded secrets
- [ ] Validate ทุก input
- [ ] ใช้ parameterized queries
- [ ] Sanitize HTML output
- [ ] เปิด CSRF protection
- [ ] ตรวจ auth/authz
- [ ] มี rate limiting
- [ ] Error messages ไม่ leak data

---

## Directory Structure

```
everything-claude-code/
├── .claude-plugin/              # Plugin manifests
│   ├── plugin.json
│   └── marketplace.json
├── agents/                      # 10 specialized agents
│   ├── planner.md
│   ├── architect.md
│   ├── tdd-guide.md
│   ├── code-reviewer.md
│   ├── security-reviewer.md
│   ├── build-error-resolver.md
│   ├── e2e-runner.md
│   ├── refactor-cleaner.md
│   ├── doc-updater.md
│   └── database-reviewer.md
├── skills/                      # 15+ workflow skills
│   ├── tdd-workflow/
│   ├── iterative-retrieval/
│   ├── security-review/
│   ├── backend-patterns/
│   ├── frontend-patterns/
│   ├── coding-standards/
│   ├── postgres-patterns/
│   ├── clickhouse-io/
│   ├── continuous-learning/
│   ├── continuous-learning-v2/
│   ├── eval-harness/
│   ├── strategic-compact/
│   └── ...
├── commands/                    # 15 slash commands
│   ├── plan.md
│   ├── tdd.md
│   ├── code-review.md
│   ├── e2e.md
│   ├── build-fix.md
│   ├── refactor-clean.md
│   ├── update-docs.md
│   ├── update-codemaps.md
│   ├── verify.md
│   ├── checkpoint.md
│   ├── learn.md
│   ├── eval.md
│   ├── test-coverage.md
│   ├── orchestrate.md
│   └── setup-pm.md
├── rules/                       # 8 mandatory rules
│   ├── security.md
│   ├── coding-style.md
│   ├── testing.md
│   ├── git-workflow.md
│   ├── agents.md
│   ├── performance.md
│   ├── patterns.md
│   └── hooks.md
├── hooks/
│   └── hooks.json
├── scripts/
│   ├── lib/
│   │   ├── utils.js
│   │   └── package-manager.js
│   ├── hooks/
│   │   ├── session-start.js
│   │   ├── session-end.js
│   │   ├── pre-compact.js
│   │   ├── suggest-compact.js
│   │   └── evaluate-session.js
│   └── setup-package-manager.js
├── mcp-configs/
│   └── mcp-servers.json
├── contexts/
│   ├── dev.md
│   ├── review.md
│   └── research.md
├── examples/
│   ├── CLAUDE.md
│   ├── user-CLAUDE.md
│   └── sessions/
├── tests/
│   ├── lib/
│   ├── hooks/
│   └── run-all.js
├── README.md
├── CONTRIBUTING.md
└── CLAUDE.md
```

---

## Credits

- **Creator:** Affaan Mustafa (@affaanmustafa)
- **Award:** Anthropic x Forum Ventures Hackathon Winner (Sep 2025)
- **License:** MIT

---

## Additional Resources

- [GitHub Repository](https://github.com/affaan-m/everything-claude-code)
- [ecc.tools](https://ecc.tools) - Skill creator for generating skills from repos
- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
