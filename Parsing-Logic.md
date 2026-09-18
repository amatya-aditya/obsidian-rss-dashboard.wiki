# Parsing Logic & TypeScript Models

This page details the technical implementation of the `obsidian-rss-dashboard` parsing engine. The primary goal of this architecture is to decouple the UI from the underlying feed formats. The dashboard components should only ever interact with our normalized TypeScript interfaces.

## 1. The Data Models

All incoming data is mapped to these core interfaces before being stored in the plugin's state or rendered by the UI.

```typescript
// Represents the top-level feed subscription
export interface FeedSubscription {
    url: string;
    title: string;
    type: 'rss' | 'atom' | 'json';
    lastFetched: number;
}

// Represents a single normalized article/post
export interface UnifiedFeedItem {
    id: string;              
    feedTitle: string;       
    title: string;           
    url: string;             
    date: Date;              
    content: string;         
    isRead: boolean;         // Managed by local Obsidian state
    isSaved: boolean;        // Managed by local Obsidian state
}
```

## 2. The Ingestion Pipeline

The parsing pipeline consists of four distinct steps: Fetch, Sanitize, Parse, and Normalize.

### Step 1: Fetching (Bypassing CORB)
As noted in the Edge Cases documentation, we cannot use the standard `fetch()` API due to Obsidian's Electron environment enforcing CORB/CORS policies on front-end requests. We use Obsidian's `requestUrl` from the `obsidian` API module.

```typescript
import { requestUrl } from 'obsidian';

async function fetchFeedContent(url: string): Promise<string> {
    try {
        const response = await requestUrl({ url: url });
        return response.text;
    } catch (error) {
        console.error(`Failed to fetch feed at ${url}`, error);
        throw error;
    }
}
```

### Step 2: Sanitization
Before passing raw XML to the DOM parser, we run a lightweight sanitization pass to fix common XML-breaking characters.

```typescript
function sanitizeXml(rawText: string): string {
    // Replace unescaped ampersands that aren't already part of an entity
    return rawText.replace(/&(?!(?:apos|quot|[a-zA-Z0-9]+|#\d+|#x[a-fA-F0-9]+);)/g, '&amp;');
}
```

### Step 3: Parsing the DOM
Because Obsidian's UI runs in a Chromium browser environment, we have access to the native `DOMParser`. This is much faster and lighter than bundling an external Node-based XML parsing library.

```typescript
function parseXmlToDom(xmlString: string): Document | null {
    const parser = new DOMParser();
    const dom = parser.parseFromString(xmlString, 'text/xml');
    
    // Check for parsing errors returned by DOMParser
    const errorNode = dom.querySelector('parsererror');
    if (errorNode) {
        console.error('XML Parsing Error:', errorNode.textContent);
        return null;
    }
    
    return dom;
}
```

### Step 4: Normalization (The Strategy Pattern)
Once we have a valid DOM Document, we determine the feed type and route it to the appropriate extractor function.

```typescript
function normalizeFeed(dom: Document, feedUrl: string): UnifiedFeedItem[] {
    const isAtom = dom.querySelector('feed') !== null;
    const isRss = dom.querySelector('rss') !== null || dom.querySelector('channel') !== null;

    if (isAtom) {
        return extractAtomItems(dom, feedUrl);
    } else if (isRss) {
        return extractRssItems(dom, feedUrl);
    } else {
        throw new Error('Unknown feed format');
    }
}
```

## 3. Extractor Implementation Examples

Here is a simplified example of how the RSS extractor maps the `Document` nodes to our `UnifiedFeedItem` interface.

```typescript
function extractRssItems(dom: Document, feedUrl: string): UnifiedFeedItem[] {
    const feedTitle = dom.querySelector('channel > title')?.textContent || 'Unknown Feed';
    const items = Array.from(dom.querySelectorAll('item'));

    return items.map(item => {
        const title = item.querySelector('title')?.textContent || 'Untitled';
        const link = item.querySelector('link')?.textContent || '';
        const guid = item.querySelector('guid')?.textContent || link;
        
        // Handle date parsing with fallback
        const pubDateStr = item.querySelector('pubDate')?.textContent;
        const date = pubDateStr ? new Date(pubDateStr) : new Date();

        // Handle content ambiguity
        const contentEncoded = item.querySelector('encoded')?.textContent; // requires namespace handling in reality
        const description = item.querySelector('description')?.textContent;
        const content = contentEncoded || description || '';

        return {
            id: guid,
            feedTitle,
            title,
            url: link,
            date,
            content,
            isRead: false,
            isSaved: false
        };
    });
}
```
