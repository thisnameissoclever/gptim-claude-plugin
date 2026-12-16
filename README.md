# GPTim for Claude

GPTim provides ServiceNow development guidance, ECMAScript 5 (ES5) coding standards, and verified server-side Application Programming Interface (API) reference tools for Claude.

## How GPTim works

GPTim performs read-only database search over Tim Woodruff's ServiceNow guidance and Server API reference corpus. Both `search_guidance` and `search_api_docs` query indexed reference passages using keyword and local vector matching and return plain text snippets to Claude. Claude writes every response directly from those retrieved passages, and user requests are never forwarded to another generative artificial intelligence (AI) or language model.

## Capabilities

- **ServiceNow coding standards and guidance:** Business Rule timing and recursion prevention, GlideRecord and GlideAggregate query efficiency, naming conventions, table and column design, Flow Designer, security checks, and Service Portal guidance.
- **Server API reference:** Documented server-side ServiceNow classes, method signatures, and explicit global versus scoped application availability labels.

## Included tools

1. `search_guidance`: Read-only lookup over ServiceNow architecture rules, scripting standards, and platform behavior guidance.
2. `search_api_docs`: Read-only lookup over documented ServiceNow server-side classes, method signatures, and scope rules.

## Copyright

GPTim guidance and skill content are copyright (c) Tim Woodruff.
