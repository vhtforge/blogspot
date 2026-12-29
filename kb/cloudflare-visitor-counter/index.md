---
layout: post
title: "Cloudflare Visitor Counter – Setup Guide"
subtitle: "A practical guide to creating and integrating a shared visitor counter using Cloudflare Workers and KV."
date: 2026-12-29
author: Alicia
category: KB
tags:
  - cloudflare
  - workers
  - cloudflare-kv
  - javascript
  - github-pages
  - tutorial
permalink: /kb/cloudflare-visitor-counter/
---

# Cloudflare Visitor Counter

This guide explains how to create, configure, and integrate a visitor counter using Cloudflare Workers and Cloudflare KV.

The implementation supports a shared global counter across multiple websites, along with individual counters for each website.

## 1. Architecture

The system consists of three components:

- **GitHub Pages:** Sends requests to register and retrieve visits.
- **Cloudflare Worker:** Processes requests and manages the counting logic.
- **Cloudflare KV:** Stores visitor counts using individual keys.

```text
GitHub Pages
     |
     v
Cloudflare Worker
     |
     v
Cloudflare KV
```

## 2. Create a Cloudflare Worker

1. Log in to your Cloudflare dashboard.
2. Navigate to **Workers & Pages**.
3. Select **Create Application**.
4. Choose **Start with Hello World**.
5. Enter an application name, for example `visitas`.
6. Create the application.
7. Open the Worker and select **Edit Code**.
8. Replace the default code with the implementation in Section 5.

## 3. Create a KV Namespace

1. Navigate to **Storage & Databases → Workers KV**.
2. Select **Create a namespace**.
3. Enter the namespace name:

   `VISITAS_KV`

4. Create the namespace.

## 4. Connect KV to the Worker

The Worker needs a binding to access the KV namespace.

1. Open the Worker settings.
2. Navigate to **Bindings**.
3. Add a **KV Namespace** binding.
4. Configure the following values:

| Setting | Value |
|---|---|
| Variable name | `VISITAS` |
| KV namespace | `VISITAS_KV` |

5. Save the configuration and deploy the Worker if required.

**Important:** The binding variable must be named exactly `VISITAS`, because the code accesses it through `env.VISITAS`.

## 5. Worker Source Code

Replace the default Worker code with:

```javascript
export default {
  async fetch(request, env) {
    const url = new URL(request.url);

    // 1. Serve the browser-ready JavaScript module
    if (url.pathname === "/counter.js") {
      const script = `
        const WORKER_URL = "${url.origin}";
        
        export async function registrarVisita(nombreSitio) {
          const siteId = nombreSitio || window.location.hostname + window.location.pathname;
          try {
            const res = await fetch(\`\${WORKER_URL}?site=\${encodeURIComponent(siteId)}\`, {
              method: "POST"
            });
            return await res.json();
          } catch (error) {
            console.error("Error contando visita:", error);
          }
        }
      `;

      return new Response(script, {
        headers: {
          "Content-Type": "application/javascript; charset=utf-8",
          "Access-Control-Allow-Origin": "*",
          "Cache-Control": "public, max-age=3600"
        }
      });
    }

    // 2. Visitor counting logic
    const headers = {
      "Access-Control-Allow-Origin": "*",
      "Access-Control-Allow-Methods": "GET, POST, OPTIONS",
      "Content-Type": "application/json"
    };

    if (request.method === "OPTIONS") {
      return new Response(null, { headers });
    }

    const site = url.searchParams.get("site") || "default";

    let count = await env.VISITAS.get(site);
    count = count ? parseInt(count) : 0;

    if (request.method === "POST") {
      count += 1;
      await env.VISITAS.put(site, count.toString());
    }

    return new Response(JSON.stringify({ site, views: count }), { headers });
  }
};
```

Save and deploy the Worker.

## 6. Worker URL

The original Worker endpoint is:

`https://visitas.vhtforge.workers.dev`

The JavaScript module is available at:

`https://visitas.vhtforge.workers.dev/counter.js`

When adapting this guide to another project, replace the URL with your own deployed Worker URL.

## 7. Counter Keys

Each website uses a separate KV key.

The global counter aggregates visits from participating websites, while individual keys maintain independent statistics.

| KV key | Purpose |
|---|---|
| `vhtforge` | Shared global visitor count |
| `vhtforge-blogspot` | The Underworld |
| `vhtforge-cv` | CV website |
| `vhtforge-dv` | Digital Vault |
| `vhtforge-fotolog` | My Fotolog |
| `vhtforge-portfolio` | Portfolio website |

Additional websites can use new, unique keys.

**Note:** KV keys are created automatically when the Worker receives a POST request for a key that does not exist. They do not need to be created manually.

## 8. Register Visits from GitHub Pages

The following script registers visits in both the global counter and the individual website counter.

```html
<script>
document.addEventListener("DOMContentLoaded", () => {
  const counters = [
    "vhtforge",
    "vhtforge-blogspot"
  ];

  counters.forEach(site => {
    const sessionKey = `visita_registrada_${site}`;

    if (sessionStorage.getItem(sessionKey)) return;

    const url = `https://visitas.vhtforge.workers.dev/?site=${encodeURIComponent(site)}`;

    fetch(url, { method: "POST" })
      .then(res => {
        if (res.ok) {
          sessionStorage.setItem(sessionKey, "true");
        }
      })
      .catch(err => console.error("Counter error:", err));
  });
});
</script>
```

For another website, change its individual counter key while keeping the shared global key unchanged.

The `sessionStorage` mechanism prevents repeated counting for the same key during the current browser tab session.

## 9. Retrieve Visitor Statistics

To retrieve a counter without incrementing it, send a GET request.

Example:

```javascript
fetch("https://visitas.vhtforge.workers.dev/?site=vhtforge-blogspot")
  .then(res => res.json())
  .then(data => {
    console.log(data.views);
  });
```

The response contains:

```json
{
  "site": "vhtforge-blogspot",
  "views": 123
}
```

Replace the example key with the counter you want to retrieve.

## 10. Display the Counter

Add an element to your HTML:

```html
<p>
  Total visits: <span id="visitor-count">Loading...</span>
</p>
```

Then retrieve and display its value:

```html
<script>
document.addEventListener("DOMContentLoaded", () => {
  const element = document.getElementById("visitor-count");

  if (!element) return;

  fetch("https://visitas.vhtforge.workers.dev/?site=vhtforge-blogspot")
    .then(res => res.json())
    .then(data => {
      element.textContent = data.views;
    })
    .catch(error => {
      console.error("Error retrieving visitor count:", error);
      element.textContent = "Unavailable";
    });
});
</script>
```

## 11. Request Methods

| Method | Function |
|---|---|
| GET | Retrieves the current visitor count. |
| POST | Increments the visitor count by one. |
| OPTIONS | Handles cross-origin preflight requests. |

The `/counter.js` endpoint serves a JavaScript module that exposes the `registrarVisita()` function for external websites.

## 12. Important Notes

- Keep the KV binding name as `VISITAS`.
- Do not reuse individual keys for unrelated websites.
- Keep the global counter key identical across participating websites.
- The Worker endpoint is publicly accessible.
- `sessionStorage` limits repeated counting within a browser tab session; it does not prevent automated requests or fraudulent increments.
- Cloudflare KV is eventually consistent, so updates may not appear immediately in every subsequent read.
- Visitor statistics represent registered page visits, not unique people.

---

**Implementation:** Cloudflare Workers + Cloudflare KV  
**Original Worker:** `visitas.vhtforge.workers.dev`  
**Global counter:** `vhtforge`  
**The Underworld counter:** `vhtforge-blogspot`
