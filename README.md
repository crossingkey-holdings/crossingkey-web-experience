# CrossingKey Web Experience

**Public reference for CrossingKey's web-interface standards, release discipline, and production-facing experience.**

This repository documents how CrossingKey web surfaces should behave. It does not claim to contain every private deployment artifact or infrastructure configuration.

## Live surfaces

- Company: https://crossingkeyintelligence.com
- CrossingKey Exchange: https://exchange.crossingkeyintelligence.com
- Canonical professional review: https://github.com/crossingkey-holdings/experience

## Web standard

- Prioritize semantic HTML and progressive enhancement.
- Keep critical content usable without unnecessary client-side complexity.
- Treat accessibility and responsive behavior as baseline requirements.
- Respect reduced motion and avoid interaction traps.
- State pricing, delivery, execution status, and contact paths plainly.
- Measure performance before adding visual complexity.
- Make loading, failure, retry, and completion states explicit.
- Keep credentials, private infrastructure configuration, and secret values outside public source.

## Experience architecture

The public web layer should make three questions easy to answer:

1. **What is CrossingKey?**
2. **What can it demonstrably do?**
3. **What is the next commercial or technical action?**

Visual identity comes from the CrossingKey design language; technical claims should route to evidence rather than marketing copy.

## Start here

- [`docs/WEB_STANDARD.md`](docs/WEB_STANDARD.md)
- [`docs/RELEASE_STANDARD.md`](docs/RELEASE_STANDARD.md)

## Related public surfaces

- Design language: https://github.com/crossingkey-holdings/crossingkey-design-language
- Developer documentation: https://github.com/crossingkey-holdings/crossingkey-developer-documentation
- Product catalog: https://github.com/crossingkey-holdings/crossingkey-product-catalog
- Company: https://crossingkeyintelligence.com

## Contact

Web implementation, integration, and partnership inquiries: **founder@crossingkeyintelligence.com**
