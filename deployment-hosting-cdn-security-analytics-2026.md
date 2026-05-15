# Professional Website Deployment, Hosting, CDN, Security & Analytics (2026)

> Comprehensive research guide covering deployment platforms, edge computing, performance optimization, security headers, HTTPS, web analytics, error tracking, and uptime monitoring.

---

## Table of Contents

1. [Platform Comparison: Vercel vs Cloudflare Pages vs Netlify vs Railway vs AWS](#1-platform-comparison)
2. [Edge Computing Patterns](#2-edge-computing-patterns)
3. [Compression & HTTP Protocols](#3-compression-http2-http3)
4. [Security Headers](#4-security-headers)
5. [HTTPS / SSL Setup](#5-https--ssl-setup)
6. [Web Analytics Alternatives](#6-web-analytics-alternatives-to-ga)
7. [Error Tracking](#7-error-tracking-sentry-logrocket)
8. [Uptime Monitoring](#8-uptime-monitoring)

---

## 1. Platform Comparison

### Comparison Matrix

| Criteria | Vercel | Cloudflare Pages | Netlify | Railway | AWS |
|----------|--------|------------------|---------|---------|-----|
| **Free Tier** | 100GB bandwidth/mo | Unlimited bandwidth | 100GB bandwidth/mo | $5 credit/mo | 12mo free tier |
| **Serverless Functions** | ✅ Native | ✅ Workers | ✅ Functions | ✅ (container-based) | Lambda |
| **Edge Network** | 100+ POPs | 300+ POPs | 60+ POPs | Limited | Global |
| **Build Speed** | ⚡ Very Fast | ⚡ Fast | ⚡ Fast | 🐢 Variable | 🐢 Slow |
| **DX Score** | ★★★★★ | ★★★★☆ | ★★★★☆ | ★★★☆☆ | ★★☆☆☆ |
| **Pricing Model** | Usage-based | Usage-based + Workers | Usage-based | Usage-based | Pay-per-use |
| **Min. Cost (Paid)** | $20/mo (pro) | $5/mo (pro) | $19/mo (pro) | $2/project | $0.01/req |
| **Custom Headers** | ✅ | ✅ | ✅ | ✅ (nginx) | ✅ (CloudFront) |
| **Preview Deployments** | ✅ Unlimited | ✅ Unlimited | ✅ Unlimited | ✅ | ✅ (CodePipeline) |
| **SSI/Partial Hybridity** | ✅ | ✅ | ✅ | ❌ | ❌ |
| **Monorepo Support** | ✅ | ✅ | ✅ | ⚠️ Manual | ⚠️ Manual |

### Detailed Analysis

#### Vercel

**Best for:** Frontend frameworks (Next.js, React, Vue, Svelte), Jamstack sites, rapid prototyping

```
Pros:
+ Exceptional DX with zero-config deployments
+ Native Next.js support (including App Router, Server Components)
+ Edge Functions with V8 isolates (not containerized)
+ Instant rollbacks and preview deployments
+ Built-in image optimization (next/image)
+ Real-time logs and analytics dashboard

Cons:
- Expensive at scale (bandwidth egress costs)
- Vendor lock-in (rewrites, edge config)
- Cold starts on serverless (though improved)
- Workers Functions still in beta (2025)

2026 Status: Market leader for frontend deployment. 
Free tier generous for side projects. Pro plan at $20/mo adds 
10 concurrent builds, analytics, and faster builds.
```

**Typical Configuration (next.config.js):**
```javascript
// next.config.js
module.exports = {
  reactStrictMode: true,
  output: 'standalone', // Docker-friendly output
  images: {
    domains: ['images.example.com'],
    formats: ['image/avif', 'image/webp'],
  },
  async headers() {
    return [{
      source: '/(.*)',
      headers: [
        { key: 'X-Frame-Options', value: 'DENY' },
        { key: 'X-Content-Type-Options', value: 'nosniff' },
        { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
      ],
    }];
  },
  async rewrites() {
    return [
      { source: '/api/:path*', destination: 'https://api.example.com/:path*' },
    ];
  },
};
```

#### Cloudflare Pages

**Best for:** Static sites, Workers-powered full-stack, cost-sensitive projects

```
Pros:
+ Unlimited bandwidth on all plans
+ 300+ global POPs (largest edge network)
+ Cloudflare Workers integration (TypeScript-native)
+ KV, R2 (S3-compatible), D1 databases
+ Automatic Brotli compression
+ Free tier includes unlimited requests
+ Workers in 30+ languages via WASM

Cons:
- Build minutes limited on free (500/min)
- Pages Functions less mature than Workers
- No native Python support (Workers only JS/WASM)
- D1 still in open beta

2026 Status: Excellent value. Pro plan ($5/mo) adds 
100K build minutes, 500 deployments, and analytics.
Workers + Pages = full-stack at edge.
```

**Typical `_routes.json`:**
```json
{
  "version": 1,
  "include": ["/*"],
  "exclude": ["/assets/*", "/favicon.ico"]
}
```

#### Netlify

**Best for:** Legacy Jamstack, agencies, CMS-backed sites (Contentful, Sanity)

```
Pros:
+ Mature platform with excellent CMS integrations
+ Split testing and form handling built-in
+ Netlify Identity (JWT-based auth)
+ Edge Functions (JS, Go, Rust)
+ Plugin ecosystem for build customization
+ Native Hugo, Jekyll, Eleventy support

Cons:
- Edge Functions newer, less documentation
- Complex pricing (bandwidth ≠ requests)
- Vendor lock-in similar to Vercel
- Slow build infrastructure (2025-2026 improvements)

2026 Status: Still relevant but losing ground. 
New Netlify Edge is solid but Vercel has better DX.
Good choice if using Netlify CMS or specific plugins.
```

#### Railway

**Best for:** Full-stack apps, databases, Docker-based backends, prototypes

```
Pros:
+ True deployment flexibility (any language/framework)
+ Native Postgres, MySQL, Redis, MongoDB
+ Volume mounts for persistent storage
+ Git-linked deployments with PR previews
+ One-click reverse proxy setup

Cons:
- Not optimized for static frontend
- Cold starts on hobby tier
- No global CDN for static assets
- $2/project minimum after credits

2026 Status: Best for full-stack apps. 
For pure frontend, stick with Vercel/Cloudflare.
For backend APIs, Railway > Vercel Functions.
```

#### AWS (Amplify + S3 + CloudFront)

**Best for:** Enterprise, existing AWS infrastructure, compliance-heavy industries

```
Pros:
+ Unlimited scale (when configured)
+ Full control over every layer
+ Sophisticated IAM, SCPs, Organizations
+ CloudFront + S3 + Lambda@Edge
+ AWS WAF + Shield integration
+ AI/ML integrations (SageMaker, Rekognition)

Cons:
- Steep learning curve (days to weeks)
- Configuration errors = security/cost issues
- Slowest DX of all platforms
- Expensive at small scale, cheap at massive scale
- Lambda cold starts (especially @edge)

2026 Status: Use for enterprise. 
For 95% of websites, Vercel/Cloudflare/Netlify wins on DX.
Amplify Hosting has improved but still behind.
```

### 2026 Recommendations

| Use Case | Recommended Platform |
|----------|---------------------|
| Next.js / React SSR | **Vercel** |
| Static + Workers | **Cloudflare Pages** |
| Hugo/Jekyll + CMS | **Netlify** |
| Full-stack (Node/Python) | **Railway** |
| Enterprise + Compliance | **AWS Amplify + CloudFront** |
| Budget-conscious static | **Cloudflare Pages (free tier)** |
| Agency/client sites | **Netlify (client billing)** |

---

## 2. Edge Computing Patterns

### Cloudflare Workers

**Architecture:** V8 isolates (not containers) = sub-millisecond cold starts

```javascript
// Worker example: request geo-routing
export default {
  async fetch(request, env) {
    const country = request.cf?.country || 'US';
    const city = request.cf?.city || 'Unknown';
    
    // Route to regional backends
    const regionMap = {
      'EU': 'https://eu.api.example.com',
      'AP': 'https://ap.api.example.com',
      'US': 'https://us.api.example.com',
    };
    
    const backend = regionMap[country] || regionMap['US'];
    
    // Rewrite request
    const modifiedRequest = new Request(backend + new URL(request.url).pathname, request);
    
    return fetch(modifiedRequest);
  }
};
```

**Storage Bindings:**
```javascript
// KV (key-value, eventual consistency)
await env.MY_KV.put('user:123', JSON.stringify({ name: 'Alice' }));
const user = await env.MY_KV.get('user:123', 'json');

// D1 (SQLite at edge)
const db = env.DB;
const result = await db.prepare('SELECT * FROM users WHERE id = ?').bind(123).first();

// R2 (S3-compatible object storage)
const object = await env.ASSETS.get('avatars/123.jpg');
```

**2026 Pricing:**
- 100K requests/day free
- $5/10M requests (beyond free tier)
- KV: $0.20/100K writes, $0.02/1M reads

### Vercel Edge Functions

**Key Difference:** Runs on Vercel's edge network (Fastly), not Cloudflare's.

```typescript
// middleware.ts (Next.js Edge)
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  // Rewrite based on geo
  const country = request.geo?.country || 'US';
  const backend = `https://${country.toLowerCase()}.api.example.com`;
  
  return NextResponse.rewrite(new URL(request.nextUrl.pathname, backend));
}

export const config = {
  matcher: '/api/:path*',
};
```

**When to use Edge vs Serverless:**

| Pattern | Edge Functions | Serverless (Node) |
|---------|---------------|-------------------|
| Latency requirement | <50ms global | Any |
| CPU time | <50ms (Workers limit) | Up to 10s (Vercel) |
| Database access | KV, D1, Durable Objects | Postgres (via Data proxy) |
| Streaming response | ✅ | ✅ |
| WebSockets | ❌ (use Durable Objects) | ✅ |
| Native Node.js modules | ❌ (mostly) | ✅ |

### Edge Caching Patterns

```javascript
// Cloudflare Worker with cache
export default {
  async fetch(request, env) {
    const cacheKey = new Request(request.url, request);
    const cached = await caches.default.match(cacheKey);
    
    if (cached) {
      return cached;
    }
    
    const response = await fetch(request);
    const clonedResponse = response.clone();
    
    // Cache static assets for 1 hour, API for 5 minutes
    const ttl = request.url.includes('/api/') ? 300 : 3600;
    
    await caches.default.put(
      cacheKey,
      clonedResponse,
      { expirationTtl: ttl }
    );
    
    return response;
  }
};
```

---

## 3. Compression & HTTP Protocols

### Brotli vs Gzip

**Brotli:** 15-25% better compression than Gzip, now supported by 96%+ of browsers

```javascript
// Cloudflare (automatic, but can tune)
Worker configuration:
- Compression level: 6 (default, balanced)
- Minimum file size: 256 bytes (don't compress tiny files)

// Vercel (automatic)
// Vercel applies Brotli by default, Gzip fallback

// Express.js (manual)
const compression = require('compression');
const express = require('express');

const app = express();
app.use(compression({
  level: 6,           // 0-9, 6 is optimal
  threshold: 1024,    // Don't compress <1KB
  filter: (req, res) => {
    if (req.headers['x-no-compression']) return false;
    return compression.filter(req, res);
  }
}));
```

### HTTP/2 Benefits

```
+ Multiplexing: Multiple requests over single connection
+ Header compression (HPACK)
+ Server Push (deprecated in HTTP/3)
+ Connection reuse
+ Stream prioritization

Typical gains: 30-50% faster page loads for HTTP/2 vs HTTP/1.1
```

### HTTP/3 Benefits (QUIC)

```
+ 0-RTT resumption (eliminates handshake latency)
+ No head-of-line blocking
+ Better packet loss recovery
+ Built-in migration across networks (IP changes)

Typical gains: 20-30% improvement over HTTP/2 in real-world conditions
```

**Platform Support (2026):**

| Platform | HTTP/3 | Notes |
|----------|--------|-------|
| Cloudflare | ✅ Default | Pioneered QUIC adoption |
| Vercel | ✅ Default | Enabled by default |
| Netlify | ✅ Optional | Must enable in settings |
| AWS CloudFront | ✅ Default | Since 2021 |

**Detection Header:**
```
_alt-svc: h3=":443"; ma=86400
```

### Practical Configuration

```nginx
# nginx.conf (if self-hosting)
http {
    # Enable gzip
    gzip on;
    gzip_vary on;
    gzip_proxied any;
    gzip_comp_level 6;
    gzip_types text/plain text/css text/xml 
               application/json application/javascript 
               application/xml application/xml+rss;
    
    # Enable HTTP/2
    ssl_protocols TLSv1.2 TLSv1.3;
    http2 on;
    
    # HTTP/3 (nginx 1.25+)
    http3 on;
    quic_gso on;
}
```

---

## 4. Security Headers

### Complete Security Header Stack

```javascript
// Next.js (next.config.js)
module.exports = {
  async headers() {
    return [{
      source: '/:path*',
      headers: [
        // Clickjacking protection
        { key: 'X-Frame-Options', value: 'DENY' },
        
        // MIME type sniffing protection
        { key: 'X-Content-Type-Options', value: 'nosniff' },
        
        // XSS protection (legacy, but still useful)
        { key: 'X-XSS-Protection', value: '1; mode=block' },
        
        // Referrer policy
        { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
        
        // Permissions policy (disable unnecessary APIs)
        { key: 'Permissions-Policy', 
          value: 'camera=(), microphone=(), geolocation=(), payment=()' },
        
        // Force HTTPS
        { key: 'Strict-Transport-Security', 
          value: 'max-age=31536000; includeSubDomains; preload' },
        
        // Content Security Policy
        { key: 'Content-Security-Policy', 
          value: "default-src 'self'; " +
                 "script-src 'self' 'unsafe-inline' 'unsafe-eval' https://www.googletagmanager.com https://www.google-analytics.com; " +
                 "style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; " +
                 "font-src 'self' https://fonts.gstatic.com; " +
                 "img-src 'self' data: https: blob:; " +
                 "connect-src 'self' https://www.google-analytics.com https://api.example.com; " +
                 "frame-ancestors 'none';" },
      ],
    }];
  },
};
```

### Cloudflare Pages (pages/_headers)

```
/*
  X-Frame-Options: DENY
  X-Content-Type-Options: nosniff
  X-XSS-Protection: 1; mode=block
  Referrer-Policy: strict-origin-when-cross-origin
  Permissions-Policy: camera=(), microphone=(), geolocation=()
  Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
  Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline' https://www.googletagmanager.com; style-src 'self' 'unsafe-inline' https://fonts.googleapis.com; font-src 'self' https://fonts.gstatic.com; img-src 'self' data: https:; connect-src 'self' https://www.google-analytics.com; frame-ancestors 'none'

/favicon.ico
  Cache-Control: public, max-age=86400

/assets/*
  Cache-Control: public, max-age=31536000, immutable
```

### Subresource Integrity (SRI)

**For third-party scripts without CSP allowances:**

```html
<!-- Google Analytics with SRI -->
<script 
  async 
  src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"
  integrity="sha384-[hash]"
  crossorigin="anonymous"
></script>

<!-- CDN script with SRI -->
<script 
  src="https://cdn.example.com/library.js"
  integrity="sha384-[base64-encoded-hash]"
  crossorigin="anonymous"
></script>

<!-- Generate SRI hash -->
<!-- shasum -a 384 -b library.js | xxd -r -p | base64 -->
```

**Generate SRI in build:**
```javascript
// build-scripts/integrity.js
const crypto = require('crypto');
const fs = require('fs');
const path = require('path');

async function generateIntegrity(filePath) {
  const file = fs.readFileSync(filePath);
  const hash = crypto.createHash('sha384').update(file).digest('base64');
  return `sha384-${hash}`;
}

const jsFile = path.join(__dirname, '../public/js/app.js');
const integrity = await generateIntegrity(jsFile);
console.log(`Integrity: ${integrity}`);
```

### CSP Violation Reporting

```javascript
// Report CSP violations to your endpoint
module.exports = {
  async headers() {
    return [{
      source: '/:path*',
      headers: [{
        key: 'Content-Security-Policy-Report-Only',
        value: `default-src 'self'; report-uri /api/csp-report;`
      }],
    }];
  },
};

// API route to receive violations
// app/api/csp-report/route.ts (Next.js)
export async function POST(request: Request) {
  const violation = await request.json();
  console.error('CSP Violation:', violation);
  // Send to error tracking (Sentry)
  return new Response('ok');
}
```

---

## 5. HTTPS / SSL Setup

### Platform-Provided Certificates

| Platform | Certificate Type | Auto-Renewal | Custom Domain |
|----------|-----------------|--------------|---------------|
| Vercel | Let's Encrypt / DigiCert | ✅ | ✅ Free |
| Cloudflare | Cloudflare CA / Let's Encrypt | ✅ | ✅ Free |
| Netlify | Let's Encrypt | ✅ | ✅ Free |
| Railway | Let's Encrypt | ✅ (via Traefik) | ✅ |
| AWS | ACM (free) | ✅ | ✅ (via CloudFront/ALB) |

### Cloudflare Full SSL/TLS Mode

```
Encryption Modes (2026 recommendation):
┌─────────────────────────────────────────────────────────────────┐
│  Option        │ Use Case                                       │
├─────────────────────────────────────────────────────────────────┤
│  Off (insecure)│ ❌ Never use                                   │
│  Flexible      │ ❌ Partial encryption, vulnerable              │
│  Full          │ ✅ Standard - client ↔ Cloudflare, CF ↔ origin│
│  Full (strict) │ ✅ Best - CF ↔ origin MUST be HTTPS           │
│  Origin Server │ Internal traffic only (cert on origin)         │
└─────────────────────────────────────────────────────────────────┘

Recommendation: Full (strict) for all production sites
```

### AWS ACM with CloudFront

```javascript
// CDK infrastructure (TypeScript)
import * as cdk from 'aws-cdk-lib';
import * as cloudfront from 'aws-cdk-lib/aws-cloudfront';
import * as acm from 'aws-cdk-lib/aws-certificatemanager';

class WebStack extends cdk.Stack {
  constructor(scope, id, props) {
    super(scope, id, props);
    
    const domainName = 'example.com';
    const cert = new acm.Certificate(this, 'Certificate', {
      domainName,
      validation: acm.CertificateValidation.fromDns(),
    });
    
    const distribution = new cloudfront.Distribution(this, 'Distribution', {
      defaultBehavior: {
        origin: new cloudfront.S3StaticOriginProps({
          bucketName: 'my-bucket',
        }),
        viewerProtocolPolicy: cloudfront.ViewerProtocolPolicy.REDIRECT_TO_HTTPS,
        allowedCachingSecurityHeadersBehavior: {
          headersConfiguration: {
            securityHeadersBehavior: {
              strictTransportSecurityHeader: {
                headerName: 'Strict-Transport-Security',
                headerValue: 'max-age=31536000; includeSubDomains; preload',
              },
              xContentTypeOptionsHeader: {
                headerName: 'X-Content-Type-Options',
                headerValue: 'nosniff',
              },
              xFrameOptionsHeader: {
                headerName: 'X-Frame-Options',
                headerValue: 'DENY',
              },
            },
          },
        },
      },
      domainNames: [domainName, `www.${domainName}`],
      certificate: cert,
      minimumProtocolVersion: cloudfront.SecurityPolicyProtocol.TLS_V1_2_2021,
    });
  }
}
```

### Redirect HTTP to HTTPS (Various Platforms)

```javascript
// Next.js middleware (middleware.ts)
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

export function middleware(request: NextRequest) {
  if (request.headers.get('x-forwarded-proto') !== 'https') {
    return NextResponse.redirect(
      `https://${request.hostname}${request.nextUrl.pathname}`,
      301
    );
  }
  return NextResponse.next();
}
```

```typescript
// Express (Node.js)
const express = require('express');
const app = express();

// Redirect all HTTP to HTTPS in production
if (process.env.NODE_ENV === 'production') {
  app.use((req, res, next) => {
    if (req.header('x-forwarded-proto') !== 'https') {
      return res.redirect(301, `https://${req.hostname}${req.url}`);
    }
    next();
  });
}
```

---

## 6. Web Analytics Alternatives to GA

### Comparison Matrix

| Feature | Google Analytics 4 | Plausible | Fathom | Umami | Cloudflare |
|---------|-------------------|-----------|--------|-------|------------|
| **Privacy** | ❌ (GDPR issues) | ✅ GDPR-compliant | ✅ GDPR-compliant | ✅ Self-hosted option | ✅ GDPR-compliant |
| **Cookie Consent** | Required | ❌ Not needed | ❌ Not needed | ❌ Not needed | ❌ Not needed |
| **Data Ownership** | Google | You (or Plausible cloud) | Fathom | You | Cloudflare |
| **Pricing** | Free (limited) | $9/mo (10K views) | $14/mo (500K views) | Free (self-hosted) | Free |
| **Real-time** | ✅ | ✅ | ✅ | ✅ | Limited |
| **Custom Events** | ✅ Complex | ✅ Simple | ✅ Simple | ✅ | ❌ |
| **Funnels** | ✅ | ❌ | ❌ | ❌ | ❌ |
| **Export** | ✅ BigQuery | ✅ CSV/JSON | ✅ CSV | ✅ CSV/JSON | ❌ |
| **EU Hosting** | ❌ (US default) | ✅ | ✅ | ✅ | ✅ |
| **API** | ✅ Limited | ✅ | ✅ | ✅ | ❌ |
| **Pageview Limit** | 10M/mo free | 10K/mo on $9 | 500K/mo on $14 | Unlimited (self) | Unlimited |

### Plausible Analytics

**Self-hosted or cloud option, focused on simplicity**

```yaml
# docker-compose.yml (self-hosted)
version: '3'
services:
  plausible:
    image: plausible/analytics:latest
    ports:
      - "8000:8000"
    environment:
      DATABASE_URL: postgres://postgres:postgres@db:5432/plausible
      BASE_URL: https://analytics.example.com
      SECRET_KEY_BASE: [generate-64-char-key]
    depends_on:
      - db
    volumes:
      - ./data:/data

  db:
    image: postgres:14
    environment:
      POSTGRES_DB: plausible
      POSTGRES_PASSWORD: postgres
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

**Integration (script):**
```html
<script async defer 
  data-domain="yourdomain.com" 
  src="https://plausible.io/js/script.tagged-events.js">
</script>
```

### Umami

**Open-source, self-hosted, SQL-based**

```yaml
# docker-compose.yml
version: '3'
services:
  umami:
    image: ghcr.io/umami-software/umami:postgresql-latest
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgresql://umami:umami@db:5432/umami
      BASE_URL: https://analytics.example.com
    depends_on:
      - db

  db:
    image: postgres:15
    environment:
      POSTGRES_DB: umami
      POSTGRES_USER: umami
      POSTGRES_PASSWORD: umami
    volumes:
      - db-data:/var/lib/postgresql/data

volumes:
  db-data:
```

**Tracking script:**
```html
<script 
  defer 
  data-website-id="your-website-id" 
  src="https://analytics.example.com/umami.js">
</script>
```

### Cloudflare Web Analytics

**Free, privacy-first, built into Cloudflare**

```html
<!-- Simple integration -->
<script 
  defer 
  src="https://static.cloudflareinsights.com/beacon.min.js"
  data-cf-beacon='{"token": "your-token"}'>
</script>
```

**Or via Cloudflare dashboard:**
- Enable "Cloudflare Web Analytics" for your domain
- Add the tracking code automatically injected

**2026 Status:** Cloudflare Web Analytics is now showing real-time data, improved dashboard, and supports custom events.

### Decision Framework

```
Need detailed funnels/e-commerce?     → Google Analytics 4
Need GDPR compliance + simplicity?     → Plausible
Need GDPR compliance + higher limits? → Fathom
Need full data ownership + control?   → Umami (self-hosted)
Already using Cloudflare?             → Cloudflare Web Analytics (free)
```

---

## 7. Error Tracking (Sentry, LogRocket)

### Sentry vs LogRocket

| Feature | Sentry | LogRocket |
|---------|--------|-----------|
| **Focus** | Error tracking + performance | Session replay + analytics |
| **Free Tier** | 5K errors/mo, 30 day retention | 1K sessions/mo |
| **Paid Plan** | $26/mo (Team) | $74/mo (Growth) |
| **Stack Traces** | ✅ Excellent | ✅ Good |
| **Session Replay** | ✅ (on Pro+) | ✅ Core feature |
| **Performance** | ✅ APM | ✅ Metrics |
| **Source Maps** | ✅ Auto | ✅ Auto |
| **Issue Owners** | ✅ Rules-based | ❌ |
| **Alerts** | ✅ Flexible | ✅ Limited |
| **Python/Node/Rust** | ✅ | ✅ |
| **Browser SDK** | ✅ | ✅ |

### Sentry Setup (2026)

```bash
# Install
npm install @sentry/nextjs

# Configure (sentry.client.config.ts)
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  tracesSampleRate: 0.1,  // 10% of transactions
  replaysSessionSampleRate: 0.1,
  replaysOnErrorSampleRate: 1.0,  // 100% on errors
  environment: process.env.NODE_ENV,
  
  // Ignore common noise
  ignoreErrors: [
    'ResizeObserver loop',
    'Non-Error promise rejection',
  ],
  
  // Filter transactions
  beforeSendTransaction(event) {
    if (event.transaction === '/healthcheck') return null;
    return event;
  },
});
```

```typescript
// app/api/error-test/route.ts
import * as Sentry from '@sentry/nextjs';

export async function GET() {
  try {
    throw new Error('Test error for Sentry');
  } catch (error) {
    Sentry.captureException(error, {
      tags: { section: 'api' },
      extra: { requestId: crypto.randomUUID() },
    });
    throw error; // Re-throw to return error to client
  }
}
```

```typescript
// Error boundary (app/error.tsx)
'use client';

import Error from 'next/error';

export default function GlobalError({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <html>
      <body>
        <h2>Something went wrong!</h2>
        <button onClick={() => reset()}>Try again</button>
      </body>
    </html>
  );
}
```

### LogRocket Setup

```bash
npm install logrocket
```

```typescript
// lib/logrocket.ts
import LogRocket from 'logrocket';

if (typeof window !== 'undefined') {
  LogRocket.init('app/logrocket', {
    root: 'root',
    
    // Only record on production
    shouldCaptureData: () => 
      process.env.NODE_ENV === 'production',
    
    // Network requests to capture
    network: {
      isEnabled: true,
      requestSanitizer: (request) => {
        // Remove sensitive headers
        delete request.headers['Authorization'];
        return request;
      },
      responseSanitizer: (response) => {
        // Remove sensitive body data
        if (response.body && typeof response.body === 'string') {
          try {
            const parsed = JSON.parse(response.body);
            delete parsed.sensitiveField;
            response.body = JSON.stringify(parsed);
          } catch {}
        }
        return response;
      },
    },
    
    // Sanitize DOM
    dom: {
      inputSanitizer: true,
      collectIframeContents: false,
    },
  });
  
  // Identify users
  LogRocket.identify('user-id-123', {
    name: 'User Name',
    email: 'user@example.com',
    subscriptionTier: 'pro',
  });
}

export default LogRocket;
```

### Sentry Performance Monitoring

```typescript
// instrumentation.ts (Next.js)
import * as Sentry from '@sentry/nextjs';

export function register() {
  Sentry.init({
    dsn: process.env.SENTRY_DSN,
    tracesSampleRate: 0.05,
    
    // Custom transaction names
    transactionNameConverter: (transaction) => {
      // Normalize dynamic routes
      return transaction
        .replace(/\/user\/[0-9]+/, '/user/:id')
        .replace(/\/product\/[a-z0-9-]+/, '/product/:slug');
    },
    
    // Monitor LCP
    trackComponents: true,
    instrumenter: 'node',
  });
}
```

### 2026 Recommendations

| Use Case | Recommendation |
|----------|---------------|
| Errors + APM + tight budget | **Sentry (free tier)** |
| Session replay priority | **LogRocket** |
| Open-source self-hosted | **Sentry (self-hosted)** or **Glitchtip** |
| E-commerce/critical apps | **Sentry Team + Pro replay** |
| Startup with limited budget | **Sentry free → upgrade on growth** |

---

## 8. Uptime Monitoring

### Service Comparison

| Service | Free Tier | Ping Checks | Ports | TLS/SSL | Multi-region | SMS | Slack |
|---------|-----------|-------------|-------|---------|--------------|-----|-------|
| **UptimeRobot** | 50 monitors | ✅ | ✅ | ✅ | 5 | ❌ | ✅ |
| **Better Stack** | 10 monitors | ✅ | ❌ | ✅ | 10 | ✅ | ✅ |
| **Checkly** | 5 monitors | ✅ | ❌ | ✅ | 3 | ❌ | ✅ |
| **StatusCake** | 25 monitors | ✅ | ✅ | ✅ | 5 | ✅ | ✅ |
| **Pingdom** | 1 monitor | ✅ | ❌ | ✅ | ✅ | ❌ | ✅ |
| **AWS CloudWatch** | ✅ (with limits) | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Cloudflare Healthchecks** | ✅ Unlimited | ✅ | ❌ | ✅ | 3 | ✅ | ✅ |

### Healthcheck Implementation

```typescript
// app/api/health/route.ts (Next.js)
export async function GET() {
  const checks = {
    database: await checkDatabase(),
    cache: await checkRedis(),
    external: await checkExternalAPI(),
  };
  
  const allHealthy = Object.values(checks).every(Boolean);
  
  return Response.json(
    {
      status: allHealthy ? 'healthy' : 'degraded',
      timestamp: new Date().toISOString(),
      checks,
    },
    {
      status: allHealthy ? 200 : 503,
      headers: {
        'Cache-Control': 'no-store',
        'Content-Type': 'application/json',
      },
    }
  );
}

async function checkDatabase(): Promise<boolean> {
  try {
    await prisma.$queryRaw`SELECT 1`;
    return true;
  } catch {
    return false;
  }
}
```

### Cloudflare Healthchecks (Free)

```javascript
// Worker to expose health endpoint
export default {
  async fetch(request, env) {
    if (request.url.endsWith('/health')) {
      const health = {
        status: 'healthy',
        timestamp: Date.now(),
        version: env.VERSION || '1.0.0',
      };
      
      return new Response(JSON.stringify(health), {
        headers: { 'Content-Type': 'application/json' },
      });
    }
    
    return fetch(request);
  }
};
```

### Better Stack Heartbeat

```bash
# Cron job to send heartbeats
# Every 5 minutes
*/5 * * * * curl -L https://betterstack.io/api/heartbeat/your-heartbeat-id
```

### Alerting Configuration

```yaml
# Better Stack (uptime monitor)
alerts:
  - name: Slack Alert
    type: slack
    config:
      webhook_url: https://hooks.slack.com/...
      channel: "#alerts"
      message: |
        🚨 {{NAME}} is down
        URL: {{URL}}
        Response time: {{RESPONSE_TIME}}ms
        Status: {{STATUS_CODE}}

  - name: PagerDuty
    type: pagerduty
    config:
      integration_key: xxx
      severity: critical
```

### Multi-region Latency Checks

```typescript
// Custom monitor script with regions
const regions = [
  { name: 'us-east', url: 'https://us.api.example.com/health' },
  { name: 'eu-west', url: 'https://eu.api.example.com/health' },
  { name: 'ap-south', url: 'https://ap.api.example.com/health' },
];

const results = await Promise.all(
  regions.map(async (region) => {
    const start = Date.now();
    try {
      const response = await fetch(region.url, { 
        signal: AbortSignal.timeout(5000) 
      });
      const latency = Date.now() - start;
      
      return {
        region: region.name,
        status: response.ok ? 'up' : 'down',
        latency,
      };
    } catch {
      return { region: region.name, status: 'down', latency: null };
    }
  })
);

console.table(results);
```

### 2026 Recommendations

| Scenario | Recommended Service |
|----------|-------------------|
| Simple sites (<50 monitors) | **Better Stack (free tier)** |
| Heavy monitoring needs | **Better Stack paid ($9/mo)** |
| Need port checking | **UptimeRobot** |
| Enterprise / AWS-native | **CloudWatch + CloudTrail** |
| Already using Cloudflare | **Cloudflare Healthchecks (free, unlimited)** |
| Browser-based checks (Puppeteer) | **Checkly** |

---

## Quick Reference: Production Checklist

### Deployment
- [ ] Preview deployments enabled
- [ ] Production branch protected
- [ ] Rollback tested
- [ ] Build times within SLA

### Edge & CDN
- [ ] HTTP/3 enabled
- [ ] Brotli compression active
- [ ] Edge caching configured for static assets
- [ ] Cache-Control headers set appropriately

### Security
- [ ] HTTPS enforced (redirect HTTP → HTTPS)
- [ ] HSTS header set (max-age: 31536000)
- [ ] CSP configured and tested
- [ ] X-Frame-Options: DENY
- [ ] SRI on all third-party scripts

### Analytics & Monitoring
- [ ] Privacy-compliant analytics deployed
- [ ] Cookie consent banner (if using GA)
- [ ] Error tracking SDK initialized
- [ ] Uptime monitors configured
- [ ] Alerting tested (Slack/PagerDuty)

---

## Appendix: Platform Pricing at a Glance (2026)

| Platform | Free | Pro/Tier 1 | Notes |
|----------|------|------------|-------|
| Vercel | 100GB/mo bandwidth | $20/mo | + Analytics $20/mo |
| Cloudflare Pages | Unlimited | $5/mo | + Workers usage |
| Netlify | 100GB/mo | $19/mo | + Split testing |
| Railway | $5 credit | $2/project | + Usage beyond |
| AWS S3+CloudFront | 12mo free tier | ~$0.01/req | + Lambda costs |
| Plausible | - | $9/mo | 10K pageviews |
| Fathom | - | $14/mo | 500K pageviews |
| Sentry | 5K errors/mo | $26/mo | Team plan |
| Better Stack | 10 monitors | $9/mo | Pro plan |
| Checkly | 5 monitors | $29/mo | Starter plan |

---

*Document compiled: 2026 | Last updated: May 2026*
*Topics: Deployment, CDN, Edge Computing, Security Headers, HTTPS, Analytics, Error Tracking, Uptime Monitoring*