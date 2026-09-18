# Supported Feed Formats & Parser Mapping

To render a unified timeline in the dashboard, the plugin's parsing engine must ingest three fundamentally different syndication formats and normalize them into a single internal TypeScript interface. 

This page details the structural anatomy of RSS 2.0, Atom, and JSON Feed, and highlights the specific tags the parser must extract from each.

---

## 1. RSS 2.0 (The Media Standard)
RSS 2.0 is characterized by a flat XML structure and relies on the `<channel>` wrapper. It is notoriously loose with specifications, meaning the parser must be resilient against missing tags and non-standard date formats (typically RFC 822).

### Expected XML Structure
```xml
<?xml version="1.0" encoding="UTF-8" ?>
<rss version="2.0" xmlns:content="http://purl.org/rss/1.0/modules/content/">
  <channel>
    <title>Obsidian Release Notes</title>
    <link>https://obsidian.md</link>
    <description>Latest updates from the Obsidian team.</description>
    
    <item>
      <title>Obsidian 1.4.0</title>
      <link>https://obsidian.md/changelog/1.4.0</link>
      <guid isPermaLink="true">https://obsidian.md/changelog/1.4.0</guid>
      <pubDate>Mon, 28 Aug 2023 15:00:00 GMT</pubDate>
      <!-- Standard summary -->
      <description>We've added Properties...</description>
      <!-- Full HTML content (requires namespace) -->
      <content:encoded><![CDATA[<h1>Properties are here</h1><p>...</p>]]></content:encoded>
    </item>
  </channel>
</rss>
```

### Core Tags to Parse
| Internal Data Model | RSS 2.0 Target | Edge Cases & Notes |
| :--- | :--- | :--- |
| **Feed Title** | `rss > channel > title` | Often contains raw HTML entities that need decoding. |
| **Item ID** | `<guid>` | Fallback to `<link>` if `<guid>` is missing. |
| **Item Title** | `<title>` | |
| **Item URL** | `<link>` | |
| **Date** | `<pubDate>` | Requires parsing RFC 822 strings into TS `Date` objects. |
| **Content** | `<content:encoded>` *or* `<description>`| Always prefer `<content:encoded>` if present, as `<description>` is often severely truncated. |

---

## 2. Atom (The Developer Standard)
Atom solves the ambiguities of RSS 2.0 through strict IETF standardization (RFC 4287). It uses the `<feed>` wrapper and heavily relies on XML attributes (like `<link href="...">`) rather than pure text nodes. Dates are strictly ISO 8601.

### Expected XML Structure
```xml
<?xml version="1.0" encoding="utf-8"?>
<feed xmlns="http://www.w3.org/2005/Atom">
  <title>GitHub Releases</title>
  <link href="https://github.com/releases" rel="alternate"/>
  <updated>2023-08-28T15:00:00Z</updated>
  <id>urn:uuid:60a76c80-d399-11d9-b93C-0003939e0af6</id>
  
  <entry>
    <title>Release v1.4.0</title>
    <link href="https://github.com/repo/releases/v1.4.0"/>
    <id>urn:uuid:1225c695-cfb8-4ebb-aaaa-80da344efa6a</id>
    <published>2023-08-28T15:00:00Z</published>
    <updated>2023-08-28T16:00:00Z</updated>
    <summary>Minor bug fixes.</summary>
    <content type="html"><![CDATA[<h1>Release v1.4.0</h1><p>...</p>]]></content>
  </entry>
</feed>
```

### Core Tags to Parse
| Internal Data Model | Atom Target | Edge Cases & Notes |
| :--- | :--- | :--- |
| **Feed Title** | `feed > title` | |
| **Item ID** | `<id>` | Atom requires IDs to be universally unique (often URNs). |
| **Item Title** | `<title>` | |
| **Item URL** | `<link href="...">` | Must extract the `href` attribute where `rel="alternate"` (or absent). |
| **Date** | `<published>` *or* `<updated>` | Fallback to `<updated>` if `<published>` is missing. |
| **Content** | `<content>` *or* `<summary>` | Check the `type` attribute (e.g., `type="html"` vs `type="text"`). |

---

## 3. JSON Feed (The Modern Standard)
JSON Feed maps syndication metadata to a standard JSON object, eliminating the need for complex DOM traversal or strict namespace management.

### Expected JSON Structure
```json
{
  "version": "https://jsonfeed.org/version/1.1",
  "title": "Modern Dev Blog",
  "home_page_url": "https://example.com/",
  "feed_url": "https://example.com/feed.json",
  "items": [
    {
      "id": "https://example.com/post/123",
      "title": "Why JSON Feed is Great",
      "url": "https://example.com/post/123",
      "content_html": "<p>No more XML parsing.</p>",
      "content_text": "No more XML parsing.",
      "date_published": "2023-08-28T15:00:00Z"
    }
  ]
}
```

### Core Keys to Parse
| Internal Data Model | JSON Feed Key | Edge Cases & Notes |
| :--- | :--- | :--- |
| **Feed Title** | `title` | |
| **Item ID** | `id` | Strictly required by the spec. |
| **Item Title** | `title` | |
| **Item URL** | `url` | |
| **Date** | `date_published` | Standard ISO 8601 string. |
| **Content** | `content_html` *or* `content_text` | Prefer `content_html` for rich dashboard rendering. |

---

## The Unified TypeScript Model
To shield the Obsidian UI and local database from feed format differences, the parsing pipeline should extract the data from any of the three formats above and map it to a single interface:

```typescript
export interface UnifiedFeedItem {
    id: string;              // Maps to: guid / id / id
    feedTitle: string;       // Inherited from the parent feed wrapper
    title: string;           // Maps to: title / title / title
    url: string;             // Maps to: link / link[href] / url
    date: Date;              // Parsed from: pubDate / published / date_published
    content: string;         // Maps to: content:encoded / content / content_html
    isRead: boolean;         // Internal state for Obsidian UI
    isSaved: boolean;        // Internal state for Obsidian UI
}
```
