---
title: "Cloudflare Pages vs Vercel vs Netlify: Where Should You Deploy Your Export?"
description: "Choose a host for your static export or SPA, test deep-link reloads, and know when a private API route needs a server."
pubDate: "2026-04-21"
updatedDate: "2026-12-07"
category: "edge"
author: Alex Harmon
draft: false
---

**For a file-only export, start with Cloudflare Pages** if your output fits its asset limits. **If your Next.js app needs a server, start with Vercel** for its Next.js integration; Netlify is an alternative via OpenNext. **For a plain SPA, all three can serve the frontend**: the deciding test is whether a direct visit to a nested route loads your app. A request-time API that needs a private key still needs a backend, wherever you deploy the frontend.

## Frontend export and static hosting boundary

| What your app needs | What to deploy | What to check before you switch traffic |
| --- | --- | --- |
| Static client calls an external backend | Publish only the built files. Keep the provider key in the backend. | From the preview URL, call the backend in the browser. Confirm the response and, on a separate origin, that the API permits that origin. |
| SPA route such as `/projects/demo` is handled in the browser | Publish the SPA with a fallback to its HTML shell for client routes. | Paste the nested URL into a fresh tab, then reload. Check separately that missing assets and API routes don't masquerade as successful HTML responses. |
| API route reads a server-only variable when a request arrives | Deploy the route to a server runtime, or move it to an external backend. The frontend can stay static. | Confirm the route returns the expected API response without returning the private value. Search the served export for a fake test value, not a real credential. |

**Sourced:** Platform behavior and limits below come from official documentation, not provider benchmarks. No links in this comparison are affiliate links.

### Measured — local replay only (December 7, 2026)

The same three cases passed on loopback HTTP using Node.js v24.23.0. No Cloudflare, Vercel, or Netlify deployment was tested.

| Case | Input | Observed result |
| --- | --- | --- |
| A — Static client + separate backend | `/` and `/reply?prompt=hello` on a separate origin | **PASS.** Both returned 200; the backend returned `demo:hello` and allowed the exact frontend origin. |
| B — Nested SPA reload | Fresh document GET to `/chat/example` | **PASS.** 404 without fallback (expected); 200 with fallback, the same shell as `/`, and client output `chat example`. |
| C — Private variable at request time | `/api/reply?prompt=hello` with and without the server-side variable | **PASS.** Static serving returned 404 with or without the SPA fallback. The runtime returned 503 without the variable and 200 with it. Neither the fake value nor the variable name appeared in the inspected HTTP bodies and headers. |

The fixture executes the client script in a Node VM with a small DOM stub. Reload here means a fresh document GET. The origin check compares response headers; it does not exercise browser CORS enforcement.

<details>
<summary>Replay locally: complete Node.js fixture</summary>

Save this block as `replay.mjs`, then run `node replay.mjs` with Node.js v24.23.0. Expected: `3/3 passed`. No dependencies, accounts, or actual credentials are needed. The script starts and closes four loopback-only servers on ephemeral ports.

```js
import assert from 'node:assert/strict';
import { createServer } from 'node:http';
import { randomUUID } from 'node:crypto';
import { runInNewContext } from 'node:vm';

const deep = '/chat/example';
const html = '<!doctype html><main id="app"></main><script src="/app.js"></script>';
const js = `document.querySelector('#app').textContent =
  location.pathname === '/chat/example' ? 'chat example' : 'home';
globalThis.ask = async (api) => {
  const r = await fetch(api + '?prompt=hello');
  if (!r.ok) throw new Error('HTTP ' + r.status);
  return r.json();
};`;
const servers = [];
const exposed = [];
const marker = 'FAKE_ONLY_' + randomUUID();
delete process.env.FIXTURE_SERVER_ONLY;
function send(res, status, type, body, extra={}) {
  res.writeHead(status, {'content-type':type, ...extra}).end(body);
}
async function listen(handler) {
  const server = createServer(handler);
  servers.push(server);
  await new Promise((ok, fail) => {
    server.once('error', fail);
    server.listen(0, '127.0.0.1', ok);
  });
  return 'http://127.0.0.1:' + server.address().port;
}
function files(req, res, fallback) {
  if (req.url === '/app.js') return send(res, 200, 'text/javascript', js);
  if (req.url === '/' || (fallback && req.url === deep))
    return send(res, 200, 'text/html', html);
  send(res, 404, 'text/plain', 'not found');
}
async function get(url, headers={}, cache='default') {
  const r = await fetch(url, {headers, cache, redirect:'error'});
  const body = await r.text();
  exposed.push(body, JSON.stringify([...r.headers]));
  return {status:r.status, headers:r.headers, body};
}
function load(base, path, source) {
  const app = {};
  const location = new URL(path, base);
  const scope = {
    location, document:{querySelector:() => app},
    fetch: async (target) => {
      const url = new URL(target, location);
      const cross = url.origin !== location.origin;
      const r = await get(url, cross ? {Origin:location.origin} : {});
      if (cross) assert.equal(r.headers.get('access-control-allow-origin'), location.origin);
      return {ok:r.status >= 200 && r.status < 300, status:r.status, json:() => JSON.parse(r.body)};
    }
  };
  runInNewContext(source, scope);
  return {app, scope};
}
let passes = 0;
async function test(id, fn) {
  try { console.log(id + ' PASS: ' + await fn()); passes++; }
  catch (e) { console.error(id + ' FAIL: ' + e.message); process.exitCode = 1; }
}
try {
  const plain = await listen((req, res) => files(req, res, false));
  const rewrite = await listen((req, res) => files(req, res, true));
  const backend = await listen((req, res) => {
    if (req.url !== '/reply?prompt=hello' || req.headers.origin !== plain)
      return send(res, 400, 'text/plain', 'wrong input or origin');
    send(res, 200, 'application/json', '{"reply":"demo:hello"}',
      {'access-control-allow-origin':plain, vary:'Origin'});
  });
  const runtime = await listen((req, res) => {
    if (req.url !== '/api/reply?prompt=hello') return files(req, res, false);
    if (process.env.FIXTURE_SERVER_ONLY !== marker)
      return send(res, 503, 'application/json', '{"error":"server not configured"}');
    send(res, 200, 'application/json', '{"reply":"demo:hello"}');
  });
  console.log('Node ' + process.version + '; loopback only; prompt=hello');
  await test('A', async () => {
    const page = await get(plain + '/');
    assert.equal(page.status, 200);
    assert.equal(page.body, html);
    const script = await get(plain + '/app.js');
    assert.equal(script.status, 200);
    const {scope} = load(plain, '/', script.body);
    assert.equal((await scope.ask(backend + '/reply')).reply, 'demo:hello');
    return 'static / 200; separate origin /reply?prompt=hello 200, demo:hello; Origin matched';
  });
  await test('B', async () => {
    const script = await get(rewrite + '/app.js');
    assert.equal(script.status, 200);
    const root = await get(rewrite + '/');
    assert.equal(root.status, 200);
    assert.equal(root.body, html);
    // A client-side location change needs no new document, then replay reload as a fresh document GET.
    const {app, scope} = load(rewrite, '/', script.body);
    assert.equal(app.textContent, 'home');
    scope.location.pathname = deep;
    runInNewContext(script.body, scope);
    assert.equal(app.textContent, 'chat example');
    const without = await get(plain + deep, {Accept:'text/html'}, 'reload');
    assert.equal(without.status, 404);
    const withFallback = await get(rewrite + deep, {Accept:'text/html'}, 'reload');
    assert.equal(withFallback.status, 200);
    assert.equal(withFallback.body, root.body);
    assert.equal(load(rewrite, deep, script.body).app.textContent, 'chat example');
    return deep + ' document GET: 404 plain, 200 with fallback; client renders chat example';
  });
  await test('C', async () => {
    const path = '/api/reply?prompt=hello';
    const page = await get(runtime + '/');
    const script = await get(runtime + '/app.js');
    assert.equal(page.body, html);
    assert.equal(script.status, 200);
    assert.equal((await get(plain + path)).status, 404);
    assert.equal((await get(rewrite + path)).status, 404);
    assert.equal((await get(runtime + path)).status, 503);
    process.env.FIXTURE_SERVER_ONLY = marker;
    const {scope} = load(runtime, '/', script.body);
    assert.equal(scope.process, undefined);
    assert.equal((await scope.ask('/api/reply')).reply, 'demo:hello');
    assert.ok(exposed.every(x => !x.includes(marker) && !x.includes('FIXTURE_SERVER_ONLY')));
    return 'API: 404 static, 503 runtime without env, 200 configured; no marker in served bodies/headers';
  });
  console.log(passes + '/3 passed');
} finally {
  delete process.env.FIXTURE_SERVER_ONLY;
  await Promise.all(servers.map(s => new Promise(ok => s.close(ok))));
}
```

</details>

## How each host handles the same export

| Host | Plain SPA deep links | If the app needs code to run on request |
| --- | --- | --- |
| **Cloudflare Pages** | When there is no matching asset or custom 404, Pages serves root `index.html`. A top-level `404.html` disables the default fallback. [Serving Pages](https://developers.cloudflare.com/pages/configuration/serving-pages/) | Use [Pages Functions](https://developers.cloudflare.com/pages/functions/) for server-side code on Pages. For full-stack Next.js, Cloudflare [documents a Workers route](https://developers.cloudflare.com/pages/framework-guides/nextjs/) rather than a Pages static export. |
| **Vercel** | For a plain SPA, configure a rewrite to `/index.html` in `vercel.json`. Exclude API paths from the fallback. [Vercel routing guide](https://vercel.com/kb/guide/why-is-my-deployed-project-giving-404) | Deploy Next.js as an application, not as the contents of `out/`, to use [Vercel's request-time rendering support](https://vercel.com/docs/frameworks/full-stack/nextjs). |
| **Netlify** | Put more specific rules first, then an SPA rewrite such as `/* /index.html 200` where appropriate. [Netlify rewrites](https://docs.netlify.com/manage/routing/redirects/rewrites-proxies/) | Netlify's [Next.js integration](https://docs.netlify.com/build/frameworks/framework-setup-guides/nextjs/overview/) uses OpenNext for SSR and route handlers. A static export alone won't activate those features. |

Don't add a catch-all just because you see a nested path. A multi-page export can contain a separate HTML file for each path. For example, [Next.js static export](https://nextjs.org/docs/app/guides/static-exports) emits files in `out/` by default. A GET handler prerendered at build time can emit a file; it cannot read the incoming request or run code on refresh. Never bake private values into a prerendered response, either.

## Plan limits that affect the pick

**Sourced — provider documentation checked December 7, 2026.**

- **Cloudflare Pages:** The [Pages limits](https://developers.cloudflare.com/pages/platform/limits/) list 25 MiB per asset and 500 builds per month on Free. Check the largest output file before choosing it; a bandwidth allowance does not lift a per-file cap.
- **Vercel:** Check [Hobby eligibility](https://vercel.com/docs/plans/hobby) before choosing it for a business. Compare runtime requirements against the applicable plan rather than assuming a static deployment and a server deployment have the same limits.
- **Netlify:** Check [Netlify's credit-based pricing](https://www.netlify.com/pricing/) against production deploys and usage; don't use the legacy Starter quota as the budget for a new credit-based account.

If the frontend came from a builder, see [where to deploy a Lovable, Bolt, or v0 app](https://hostfleet.net/where-to-deploy-lovable-bolt-v0-apps/) for the handoff from generated code to hosting.
