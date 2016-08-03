Welcome to the digits-platform wiki!

There isn't much here at the moment. If you want to read something, check out @mcburton's barfs:
- [[Barf 1 - a mess of thoughts on the implementation | barf 1]]
- [[Barf 2 - the design of domains, urls, and identifiers | barf 2]]
- [[Barf 3 - stewardship and Digits as the Valinor of Digital Scholarship | barf 3]]
- [[Barf 4 - enumerating components as Docker images | barf 4]]
- [[Barf 5 - Minimum Viable Product | barf 5]]

## Important Concepts

**Digit** - The atomic unit of scholarship in the Digits-Platform. Digits are bounded and contained applications running inside of a Docker container (with, at a minimum, a webserver running at port 80). Authors of Digits can use the full power of Docker to express web and application centric scholarship.

**Publication** - An aggregator of Digits and mechanism for exercising editorial control by selecting / curating specific digits to be included in a Publication. Publications, like Digits, are applications running inside a Docker container (with, at a minimum, a webserver running on port 80).