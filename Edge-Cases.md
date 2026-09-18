# Handling Edge Cases & Broken XML

When building an RSS parser, you quickly learn that the official specifications are treated as light suggestions by many publishers. A robust syndication dashboard must expect malformed XML, missing tags, and network idiosyncrasies. 

This page details the most common edge cases the `obsidian-rss-dashboard` parser needs to handle.

## 1. Character Encoding & Unescaped Entities
The most common cause of XML parsing failure is illegal characters breaking the DOM parser.
* **Unescaped Ampersands:** Many feeds include `&` instead of `&amp;` in titles or URLs. 
* **Missing CDATA:** HTML content containing angle brackets (`<`, `>`) will break the XML tree unless properly wrapped in `<![CDATA[ ... ]]>`.
* **Mitigation:** The parser should run a preliminary text-replacement pass (sanitization) on the raw string before feeding it to `DOMParser`.

## 2. The Date Parsing Nightmare
RSS 2.0 specifies RFC 822 date formats (e.g., `Mon, 28 Aug 2023 15:00:00 GMT`), while Atom requires ISO 8601 (e.g., `2023-08-28T15:00:00Z`). However, publishers frequently break these rules.
* **Timezone Omissions:** Feeds often omit timezones, forcing the parser to assume UTC or the user's local time.
* **Invalid Formats:** Expect strings like `2023/08/28` or missing days of the week.
* **Mitigation:** Use a robust date parsing utility. If a date is completely invalid or missing, fallback to the current timestamp (`new Date()`) so the item still renders in the dashboard timeline.

## 3. Missing Unique Identifiers (IDs/GUIDs)
To track which items a user has marked as `isRead` or `isSaved`, every item needs a unique ID.
* **The Problem:** Older RSS 2.0 feeds frequently omit the `<guid>` tag.
* **Mitigation:** Implement a cascading fallback strategy:
    1. Look for `<guid>` or `<id>`.
    2. Fallback to the item's `<link>` URL.
    3. As a last resort, generate a deterministic hash of the `<title>` + `<pubDate>`.

## 4. Truncated Content vs. Full Text
Feeds handle article body text inconsistently. 
* **RSS 2.0 Ambiguity:** The `<description>` tag is historically meant for a summary, while `<content:encoded>` is meant for full HTML. Many publishers shove the full HTML into `<description>`, while others leave both empty.
* **Mitigation:** The parser must check for `<content:encoded>` (RSS) or `<content>` (Atom) first. If absent, fallback to `<description>` or `<summary>`.

## 5. Network Limitations: CORB and CORS
Because `obsidian-rss-dashboard` is an Obsidian plugin, it operates within an Electron environment.
* **The Problem:** Standard browser `fetch()` calls to external XML feeds will often be blocked by CORS (Cross-Origin Resource Sharing) policies or CORB (Cross-Origin Read Blocking) protections.
* **Mitigation:** Do not use the native web `fetch()` API. All feed requests must be routed through Obsidian's native `requestUrl` API, which executes via Node.js on the backend, effectively bypassing browser-based CORS and CORB restrictions.