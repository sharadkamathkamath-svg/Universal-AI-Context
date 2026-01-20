---
name: deployment
description: Production deployment principles, workflows, and automation. Combines deployment decision-making principles with Vercel automation scripts. Use when deploying applications, planning release strategies, or setting up CI/CD workflows. Triggers on deploy, release, production, CI/CD, rollback, staging.
license: MIT
allowed-tools: Read, Glob, Grep, Bash
metadata:
  author: consolidated
  version: "1.0.0"
  sources:
    - antigravity-kit/deployment-procedures
    - vercel/vercel-deploy
---

# Deployment Procedures & Automation

> Production deployment principles and automation for safe releases.
> **Learn to THINK, not memorize scripts.**

---

## How to Use This Skill

This skill combines:
1. **Deployment Principles** - Decision-making and safe deployment workflows
2. **Automation Scripts** - Ready-to-use deployment automation

---

## Part 1: Platform Selection

### Decision Tree

```
What are you deploying?
│
├── Static site / JAMstack
│   └── Vercel, Netlify, Cloudflare Pages
│
├── Simple web app
│   ├── Managed → Railway, Render, Fly.io
│   └── Control → VPS + PM2/Docker
│
├── Microservices
│   └── Container orchestration
│
└── Serverless
    └── Edge functions, Lambda
```

### Each Platform Has Different Procedures

| Platform | Deployment Method |
|----------|------------------|
| **Vercel/Netlify** | Git push, auto-deploy |
| **Railway/Render** | Git push or CLI |
| **VPS + PM2** | SSH + manual steps |
| **Docker** | Image push + orchestration |
| **Kubernetes** | kubectl apply |

---

## Part 2: Pre-Deployment Principles

### The 4 Verification Categories

| Category | What to Check |
|----------|--------------|
| **Code Quality** | Tests passing, linting clean, reviewed |
| **Build** | Production build works, no warnings |
| **Environment** | Env vars set, secrets current |
| **Safety** | Backup done, rollback plan ready |

### Pre-Deployment Checklist

- [ ] All tests passing
- [ ] Code reviewed and approved
- [ ] Production build successful
- [ ] Environment variables verified
- [ ] Database migrations ready (if any)
- [ ] Rollback plan documented
- [ ] Team notified
- [ ] Monitoring ready

---

## Part 3: Deployment Workflow Principles

### The 5-Phase Process

```
1. PREPARE
   └── Verify code, build, env vars

2. BACKUP
   └── Save current state before changing

3. DEPLOY
   └── Execute with monitoring open

4. VERIFY
   └── Health check, logs, key flows

5. CONFIRM or ROLLBACK
   └── All good? Confirm. Issues? Rollback.
```

### Phase Principles

| Phase | Principle |
|-------|-----------|
| **Prepare** | Never deploy untested code |
| **Backup** | Can't rollback without backup |
| **Deploy** | Watch it happen, don't walk away |
| **Verify** | Trust but verify |
| **Confirm** | Have rollback trigger ready |

---

## Part 4: Post-Deployment Verification

### What to Verify

| Check | Why |
|-------|-----|
| **Health endpoint** | Service is running |
| **Error logs** | No new errors |
| **Key user flows** | Critical features work |
| **Performance** | Response times acceptable |

### Verification Window

- **First 5 minutes**: Active monitoring
- **15 minutes**: Confirm stable
- **1 hour**: Final verification
- **Next day**: Review metrics

---

## Part 5: Rollback Principles

### When to Rollback

| Symptom | Action |
|---------|--------|
| Service down | Rollback immediately |
| Critical errors | Rollback |
| Performance >50% degraded | Consider rollback |
| Minor issues | Fix forward if quick |

### Rollback Strategy by Platform

| Platform | Rollback Method |
|----------|----------------|
| **Vercel/Netlify** | Redeploy previous commit |
| **Railway/Render** | Rollback in dashboard |
| **VPS + PM2** | Restore backup, restart |
| **Docker** | Previous image tag |
| **K8s** | kubectl rollout undo |

### Rollback Principles

1. **Speed over perfection**: Rollback first, debug later
2. **Don't compound errors**: One rollback, not multiple changes
3. **Communicate**: Tell team what happened
4. **Post-mortem**: Understand why after stable

---

## Part 6: Vercel Deploy Automation

### Quick Deploy Script

Deploy any project to Vercel instantly. No authentication required.

```bash
bash .claude/skills/deployment/scripts/deploy.sh [path]
```

**Arguments:**
- `path` - Directory to deploy, or a `.tgz` file (defaults to current directory)

**Examples:**

```bash
# Deploy current directory
bash .claude/skills/deployment/scripts/deploy.sh

# Deploy specific project
bash .claude/skills/deployment/scripts/deploy.sh /path/to/project

# Deploy existing tarball
bash .claude/skills/deployment/scripts/deploy.sh /path/to/project.tgz
```

### Output Format

```
Preparing deployment...
Detected framework: nextjs
Creating deployment package...
Deploying...
✓ Deployment successful!

Preview URL: https://skill-deploy-abc123.vercel.app
Claim URL:   https://vercel.com/claim-deployment?code=...
```

### Framework Detection

Auto-detects frameworks from `package.json`:

- **React**: Next.js, Gatsby, Create React App, Remix, React Router
- **Vue**: Nuxt, Vitepress, Vuepress, Gridsome
- **Svelte**: SvelteKit, Svelte, Sapper
- **Other Frontend**: Astro, Solid Start, Angular, Ember, Preact, Docusaurus
- **Backend**: Express, Hono, Fastify, NestJS, Elysia, h3, Nitro
- **Build Tools**: Vite, Parcel

---

## Part 7: Zero-Downtime Deployment

### Strategies

| Strategy | How It Works |
|----------|--------------|
| **Rolling** | Replace instances one by one |
| **Blue-Green** | Switch traffic between environments |
| **Canary** | Gradual traffic shift |

### Selection Principles

| Scenario | Strategy |
|----------|----------|
| Standard release | Rolling |
| High-risk change | Blue-green (easy rollback) |
| Need validation | Canary (test with real traffic) |

---

## Part 8: Emergency Procedures

### Service Down Priority

1. **Assess**: What's the symptom?
2. **Quick fix**: Restart if unclear
3. **Rollback**: If restart doesn't help
4. **Investigate**: After stable

### Investigation Order

| Check | Common Issues |
|-------|--------------|
| **Logs** | Errors, exceptions |
| **Resources** | Disk full, memory |
| **Network** | DNS, firewall |
| **Dependencies** | Database, APIs |

---

## Part 9: Anti-Patterns

| Don't | Do |
|----------|-------|
| Deploy on Friday | Deploy early in week |
| Rush deployment | Follow the process |
| Skip staging | Always test first |
| Deploy without backup | Backup before deploy |
| Walk away after deploy | Monitor for 15+ min |
| Multiple changes at once | One change at a time |

---

## Part 10: Decision Checklist

Before deploying:

- [ ] **Platform-appropriate procedure?**
- [ ] **Backup strategy ready?**
- [ ] **Rollback plan documented?**
- [ ] **Monitoring configured?**
- [ ] **Team notified?**
- [ ] **Time to monitor after?**

---

## Best Practices

1. **Small, frequent deploys** over big releases
2. **Feature flags** for risky changes
3. **Automate** repetitive steps
4. **Document** every deployment
5. **Review** what went wrong after issues
6. **Test rollback** before you need it

---

## Part 11: Health Endpoints (ANTIGRAVITY v4.2)

> **Rule:** Production services MUST expose health endpoints.

### Required Endpoints

| Endpoint | Purpose | Returns |
|----------|---------|---------|
| `/health` | Service is running | 200 if up |
| `/ready` | Service can handle traffic | 200 if ready |

### Implementation

```typescript
// Health - Is the process alive?
app.get('/health', (req, res) => {
  res.status(200).json({ status: 'ok', timestamp: new Date().toISOString() });
});

// Ready - Can we handle requests? (DB connected, dependencies up)
app.get('/ready', async (req, res) => {
  try {
    await db.$queryRaw`SELECT 1`; // Check DB connection
    await redis.ping();           // Check cache
    res.status(200).json({ status: 'ready' });
  } catch (err) {
    res.status(503).json({
      status: 'not_ready',
      reason: err.message
    });
  }
});
```

### Kubernetes Configuration

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 3000
  initialDelaySeconds: 10
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /ready
    port: 3000
  initialDelaySeconds: 5
  periodSeconds: 5
```

---

## Part 12: Observability (ANTIGRAVITY v4.2)

> **Rule:** Production systems MUST have proper logging and monitoring.

### Contextual Logging

Every log entry MUST include:

| Field | Purpose | Example |
|-------|---------|---------|
| `requestId` | Trace single request | `req_abc123` |
| `userId` | Who made the request | `user_456` |
| `tenantId` | Multi-tenant context | `tenant_789` |
| `timestamp` | When it happened | ISO 8601 |

```typescript
// ✅ Contextual logging - REQUIRED
logger.info('Order created', {
  requestId: ctx.requestId,
  userId: ctx.userId,
  tenantId: ctx.tenantId,
  orderId: order.id,
  total: order.total,
});

// ❌ Useless logging - FORBIDDEN
console.log('Order created');
console.log(order);
```

### No PII in Logs

| ❌ Never Log | ✅ Log Instead |
|--------------|----------------|
| Email addresses | `email: '[REDACTED]'` or `emailHash` |
| Passwords | Never, ever |
| API keys | `apiKey: '[REDACTED]'` |
| Credit cards | Never, ever |
| Tokens | `tokenPrefix: 'sk_live_...'` |
| Full names | `userId` reference |

```typescript
// ❌ PII in logs - FORBIDDEN
logger.info('User login', { email: user.email, password: req.body.password });

// ✅ Safe logging - REQUIRED
logger.info('User login', {
  userId: user.id,
  requestId: ctx.requestId,
  ip: req.ip, // Usually acceptable
});
```

### Error Tracking (Sentry)

```typescript
// Production error tracking - REQUIRED
import * as Sentry from '@sentry/node';

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
});

// Capture errors with context
app.use((err, req, res, next) => {
  Sentry.captureException(err, {
    extra: {
      requestId: req.requestId,
      userId: req.user?.id,
      path: req.path,
    },
  });

  res.status(500).json({
    error: {
      code: 'INTERNAL_ERROR',
      message: 'An unexpected error occurred',
      requestId: req.requestId, // User can report this
    },
  });
});
```

---

## Part 13: Supply Chain Security (ANTIGRAVITY v4.2)

> **Rule:** Treat dependencies as attack vectors.

### Lockfile as Source Code

| Rule | Implementation |
|------|---------------|
| **Commit lockfile** | `package-lock.json` in version control |
| **Exact versions** | No `^` or `~` in production |
| **Audit in CI** | `npm audit` blocks Critical/High |

```yaml
# CI Pipeline
- name: Install dependencies
  run: npm ci  # Uses lockfile exactly

- name: Security audit
  run: npm audit --audit-level=high
  # Fails if Critical or High vulnerabilities found
```

### License Compliance

| Forbidden | Allowed |
|-----------|---------|
| AGPL (viral copyleft) | MIT |
| SSPL | Apache 2.0 |
| GPL (for SaaS) | BSD |
| Unlicensed | ISC |

```bash
# Check licenses before adding dependencies
npx license-checker --summary
npx license-checker --failOn 'AGPL;GPL;SSPL'
```

### Vulnerability Scanning

```yaml
# GitHub Actions example
name: Security Scan
on: [push, pull_request]

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install dependencies
        run: npm ci

      - name: Run npm audit
        run: npm audit --audit-level=high

      - name: Run Snyk scan
        uses: snyk/actions/node@master
        env:
          SNYK_TOKEN: ${{ secrets.SNYK_TOKEN }}
```

### Supply Chain Rules

| Rule | Why |
|------|-----|
| **Review new deps** | Each dep is an attack vector |
| **Minimize deps** | Fewer deps = smaller attack surface |
| **Update regularly** | Security patches |
| **Use npm ci** | Reproducible builds from lockfile |
| **Audit weekly** | Catch new vulnerabilities |

---

## Deployment Anti-Patterns (Updated)

| ❌ Don't | ✅ Do |
|---------|-------|
| No health endpoints | `/health` + `/ready` required |
| Log PII | Redact sensitive data |
| Ignore npm audit | Block Critical/High in CI |
| Use `npm install` | Use `npm ci` for reproducibility |
| Skip lockfile | Commit and enforce lockfile |
| No error tracking | Sentry/similar in production |
| Generic log messages | Include requestId, userId, context |

---

> **Remember:** Every deployment is a risk. Minimize risk through preparation, not speed.
