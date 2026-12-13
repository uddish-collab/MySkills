---
name: streamlit-dark-luxury
description: Build minimalist, dark-luxury Streamlit + Supabase web applications with zero-latency client-side tables, auto-hide hover sidebars, smooth CSS animations, atomic Postgres RPCs, and clean session/cookie auth. Use whenever building, styling, or debugging a dark-mode Streamlit + Supabase app.
---

# Streamlit Dark Luxury

A production-tested playbook for building fast, minimalist, dark-luxury Streamlit applications backed by Supabase PostgreSQL.

---

## 1. Visual System & Dark-Luxury Theme

### Palette & `.streamlit/config.toml`
```toml
[theme]
base = "dark"
primaryColor = "#F43F5E"              # Crimson accent for primary actions & active states
backgroundColor = "#18181B"           # Matte obsidian main canvas
secondaryBackgroundColor = "#27272A"  # Elevated secondary surfaces
textColor = "#FAFAFA"                 # High-contrast off-white text
```
- **Card surface:** `#1F1F23` with `1px solid #2A2A30` hairline borders and `12px` radius.
- **Semantic status colors:** `#10B981` (Available / Healthy), `#F59E0B` (Watch / Near Expiry / Issued), `#F43F5E` (Critical / Low Stock / Expired), `#06B6D4` (Pending / Reserved / Plasma).
- **Overriding Streamlit defaults:** Always use `!important` on targeted Streamlit selectors (`section[data-testid="stSidebar"]`, `header[data-testid="stHeader"]`, `[data-testid="stToolbar"]`, `div[data-testid="InputInstructions"]`) so Streamlit's built-in styles never bleed through.

---

## 2. `components.html` / Iframe Pitfalls & `0ms` Tables

1. **Never combine `color-scheme: dark` with `background: transparent` inside `components.html` iframes.** Chromium renders a pitch-black rectangle behind transparent dark-scheme iframes. Always set `html, body { background: #18181B; }` explicitly inside the iframe to match the app canvas.
2. **Never put `<style>` inside the same `st.markdown()` as visible UI** if your global CSS hides empty style wrappers with `div[data-testid="stElementContainer"]:has(style) { display: none !important; }`—doing so hides the entire visible card. Always place `<style>` in its own separate `st.markdown()` call.
3. **Zero-latency (`0ms`) client-side tables:**
   - Render tables inside `components.html(..., scrolling=False)` with custom `5px` scrollbars inside the table body.
   - Implement live substring search (`oninput="filterRows()"`) and category filter pills (`data-cat="..."`, `setCat(btn)`) in vanilla JS inside the iframe so typing/backspacing filters instantaneously with **zero Streamlit reruns**.
   - Avoid sticky `<thead>` z-index bleed or clipped outer corners by placing overflow scrolling on the inner table body wrapper only.

---

## 3. Auto-Hide Sidebar & Smooth CSS Animations

- **Auto-hide hover sidebar:** Collapse `section[data-testid="stSidebar"]` to `54px` (`overflow: hidden`) and expand to `256px` on `:hover` with `opacity` transition on `> div` and a subtle `3px` `#F43F5E` edge indicator via `::after`. Hide `[data-testid="stSidebarCollapseButton"]`.
- **Flex bottom-pinning:** Use `display: flex; flex-direction: column; height: 100%` on sidebar vertical blocks and `flex: 1 1 auto` on an `.sb-spacer` marker to pin Profile & Log Out to the bottom on any viewport without creating a sidebar scrollbar.
- **Nudging brand header:** To move only the brand logo/title upward without shifting nav items, use `position: relative; top: -24px;` on the brand block rather than hiding `[data-testid="stSidebarHeader"]`.
- **SVG nav icons:** Inject crisp monochrome icons via CSS `mask-image` + `background-color: currentColor` before each nav button so inactive/hover/active colors stay in sync automatically.
- **Replaying CSS animations across Streamlit reruns:** Streamlit's React reconciliation reuses DOM nodes with identical `@keyframes` names, preventing animations from replaying. Always alternate two identical keyframes (`hbToastA`/`hbToastB`, `shakeA`/`shakeB`) using a `st.session_state` counter, and map each page to its own entrance keyframe (`pageInDashboard`, `pageInAnalytics`, etc.) so page transitions animate only when switching pages.
- **Zero-shift notifications:** Render floating toasts (`position: fixed; top: 18px; left: 50%; transform: translateX(-50%); pointer-events: none;`) at the bottom of the script so they take `0px` layout space and never push the page down.

---

## 4. Supabase Auth, Caching & Concurrency

- **Client caching:** Cache one Supabase client per session in `st.session_state["sb_client"]` (attaching `access_token` / `refresh_token` via `client.auth.set_session()`) to avoid slow repeated client initialization.
- **Zero-flash login transition:** Wrap the login screen in `login_shell = st.empty()`, and call `login_shell.empty()` immediately before `st.rerun()` upon successful `db.login()` so no dimmed/duplicate login form remains visible while the dashboard loads.
- **Reload persistence (`F5`):** Persist `refresh_token` in a `SameSite=Lax` browser cookie (`st.context.cookies`) and call `db.restore_session()` on reload; set a `clear_cookie` flag on `Log Out`.
- **Multi-staff Audit Log attribution:** Auto-upsert `(id, email, full_name)` into the `staff` table inside **both** `login()` and `restore_session()`, and map `staff_id` UUIDs to emails in the UI so every staff member's actions resolve cleanly regardless of who views the log.
- **In-memory session caching:** Fetch tables once per session (`dash_loaded` flag) into `st.session_state["cached_*"]`, prepend newly created rows directly into memory where possible, and call `invalidate_caches()` only after mutations.
- **Concurrency-safe allocation:** Keep multi-row locking/allocation inside PostgreSQL PL/pgSQL RPCs using `FOR UPDATE SKIP LOCKED` and `SECURITY INVOKER` so Row-Level Security (`TO authenticated`) stays enforced.
- **Module reload gotcha:** Streamlit hot-reloads `app.py` on save, but imported modules like `db.py` stay cached in `sys.modules`—always restart Streamlit after editing `db.py`.

---

## 5. Collaboration & GitHub Presentation

- **Preview-first for visuals:** When iterating on charts, heatmaps, favicons, or layout variants, build a standalone interactive HTML preview first before editing production Python files.
- **Animated SVGs in GitHub READMEs:** GitHub strips `<style>` and inline `<svg>` from Markdown, but executes CSS `@keyframes` inside `.svg` files embedded via `<img src="assets/example.svg" />`.
- **Clean git discipline:** Always state modified files and proposed commit messages for user approval before committing and pushing.
