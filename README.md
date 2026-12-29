<div align="center">
  <a href="https://mugar123.github.io"><img src="assets/hello.svg" width="100%" alt="hello, I'm Nicolás. Second-year physics student at the University of Salamanca." /></a>
</div>

<br />

<div align="center">
  <a href="https://mugar123.github.io"><img src="https://img.shields.io/badge/mugar123.github.io-1d1d1f?style=for-the-badge&logo=astro&logoColor=white" height="30" alt="Personal website" /></a>
  <a href="https://papertok.app/feed"><img src="https://img.shields.io/badge/PaperTok-ffd21e?style=for-the-badge" height="30" alt="PaperTok" /></a>
  <a href="https://www.linkedin.com/in/nicol%C3%A1s-mu%C3%B1oz-garc%C3%ADa-619489309/"><img src="https://img.shields.io/badge/LinkedIn-0a66c2?style=for-the-badge" height="30" alt="LinkedIn" /></a>
  <a href="https://x.com/therealmugar"><img src="https://img.shields.io/badge/therealmugar-1d1d1f?style=for-the-badge&logo=x&logoColor=white" height="30" alt="X" /></a>
  <a href="mailto:nicomg60@gmail.com"><img src="https://img.shields.io/badge/Email-1d1d1f?style=for-the-badge&logo=gmail&logoColor=white" height="30" alt="Email" /></a>
</div>

<br />

I study physics and spend much of the rest of my time building things: an app for finding papers, a research project on open mathematical problems, and a tool that tells me which film I can see and still get home on time.

## PaperTok

<a href="https://papertok.app/feed"><img src="assets/papertok.svg" width="100%" alt="PaperTok's desktop app open on the LIGO gravitational-wave paper, next to the feed on a phone" /></a>

A feed of scientific papers for when you don't know what to search for. Pick your fields and scroll. It learns from what you read, save and skip, and leaves some room for papers you wouldn't have looked for.

You can follow authors and topics, trace what a paper cites and what cites it, and read an AI adaptation of the full text written for a beginner, a university student or a researcher. The papers come from arXiv, OpenAlex, PubMed and other open sources. It's free, open source, and available in English and Spanish.

**[Open PaperTok](https://papertok.app/feed)** · [Source](https://github.com/mugar123/papertok) · <a href="https://github.com/mugar123/papertok"><img src="https://img.shields.io/github/stars/mugar123/papertok?style=flat&label=stars&color=ffd21e&labelColor=1d1d1f" align="absmiddle" alt="PaperTok stars" /></a>

## Mathematics

<a href="https://github.com/mugar123/math/tree/main/results/samberg-grid-walk"><img src="assets/math.svg" width="100%" alt="A 60-step grid walk with isolated revisits being drawn on a 6 by 6 grid, next to the formula for its maximum length" /></a>

I direct a research project on open problems and conjectures. OpenAI Codex agents carry out the proof search, the mathematics and the formalization in Lean. Four problems are resolved so far:

| Problem | Result | Lean |
| :--- | :--- | :--- |
| [Induced paws](https://github.com/mugar123/math/tree/main/results/paw-inducibility) | The maximum number of induced paws in a graph of any order, and every graph that reaches it | Partial, with a computer-assisted proof |
| [Entropy bounds](https://github.com/mugar123/math/tree/main/results/joint-entropy) | A single Wigner-positive state can violate both the Wigner and the quadrature entropy bounds | Full |
| [Poisson corner designs](https://github.com/mugar123/math/tree/main/results/kahle-poisson-redundancy) | The Kahle–Oelbermann–Schwabe inequalities have a finite cutoff at every positive interaction order | Full |
| [Samberg's grid walk](https://github.com/mugar123/math/tree/main/results/samberg-grid-walk) | The exact maximum length for every side and dimension, which refutes two predicted formulas | Full |

Erdős problems [688](https://github.com/mugar123/math/tree/main/erdos/688) and [810](https://github.com/mugar123/math/tree/main/erdos/810) are still open, with partial results. Lean coverage isn't journal peer review. Each result page says what has been verified and how to reproduce it.

**[Read the proofs](https://github.com/mugar123/math)** · [Full catalogue](https://github.com/mugar123/math/blob/main/CONTENTS.md)

## CINES

<a href="https://github.com/mugar123/cines"><img src="assets/cines.svg" width="100%" alt="The CINES command line finding the one screening that fits between 19:00 and 23:30" /></a>

Cinema listings for Spain, in the terminal or through your AI agent. Tell it when you're free, how long the trip takes and when you need to be back, and it finds the screenings that fit. It can also compare cinemas, show guide prices and look for films in their original version.

The public MCP server needs no account or API key. To add it to Claude Code:

```sh
claude mcp add --transport http --scope user cines https://cines-mcp.papertok-mugar123.workers.dev/mcp
```

**[Source and setup](https://github.com/mugar123/cines)** (in Spanish) · <a href="https://github.com/mugar123/cines"><img src="https://img.shields.io/github/stars/mugar123/cines?style=flat&label=stars&color=30d158&labelColor=1d1d1f" align="absmiddle" alt="CINES stars" /></a>

## My website

[mugar123.github.io](https://mugar123.github.io) has the longer version: my studies, the tools I use, and how I turn handwritten lecture notes into LaTeX with a team of AI agents. The background of the first screen is two-source interference, computed live. ([Source](https://github.com/mugar123/mugar123.github.io))

## Elsewhere

I've also contributed to [casandra](https://github.com/joslfer/casandra), a prediction market for exam questions, and [Reforma Digital](https://github.com/samuelcorsan/reforma-digital), a community project to make dealing with the Spanish administration easier.

At the University of Salamanca I'm part of Supernova, a student astronomy association. We run outreach workshops open to anyone and observation outings for members.

## Tools

<img src="https://skillicons.dev/icons?i=py,ts,react,vite,astro,cloudflare,firebase,latex,matlab" height="44" alt="Python, TypeScript, React, Vite, Astro, Cloudflare, Firebase, LaTeX and MATLAB" />

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mugar123/mugar123/snake-output/snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/mugar123/mugar123/snake-output/snake.svg" />
  <img src="https://raw.githubusercontent.com/mugar123/mugar123/snake-output/snake.svg" width="100%" alt="A snake eating my GitHub contribution graph" />
</picture>

## Get in touch

I'm open to internships, junior roles and collaborations on scientific software, AI or science outreach. [Send me an email](mailto:nicomg60@gmail.com).
