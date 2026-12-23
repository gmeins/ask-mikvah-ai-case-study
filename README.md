# Ask Mikvah AI

[View the architecture presentation (PDF, 5 slides)](https://github.com/gmeins/ask-mikvah-ai-case-study/releases/download/architecture-v1/Ask-Mikvah-Architecture.pdf)

The slides trace a bilingual shopping conversation through Shopify and Cloudflare Workers, compare local and AI replies, and show how I investigated failed product checks and slow responses.

Bilingual shopping assistance for a Shopify storefront

**Germán Meins · Internship project**

## The challenge

Shoppers describe their pets in everyday language. The challenge was to turn those details into a useful product conversation while keeping recommendations within the approved catalog.

## My contribution

I integrated English and French conversations into the storefront. I connected the assistant to a product guide and designed follow-up questions to collect relevant pet details before recommending an option.

## Engineering decisions and testing

An assistant can produce a fluent answer and still refer to an unsupported product. I tested unsupported recommendations and slow responses separately. That distinction helped me evaluate when the interface should ask a clarifying question or use a local guide.

## Technologies

Shopify · JavaScript · Liquid · Cloudflare Workers · Workers AI

## Confidentiality

This public case study describes my work during my internship at Myco Pet. I have omitted production code, customer records, internal metrics, proprietary rules, credentials and deployment details.
