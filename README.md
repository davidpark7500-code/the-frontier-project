# The Frontier Project

[The Frontier Project](https://thefrontierproject.org/) · [Research journal](https://thefrontierproject.org/journal/) · [How to review](https://thefrontierproject.org/review/)

Founded and directed by [David William Park](https://x.com/davidwilliamp) · Independent, AI-assisted research

Can someone with a background in software sales help advance an open problem? I started The Frontier Project to test that question in public. I choose the questions and direct the investigations. AI helps develop arguments, write code and look for mistakes. The test is whether other people can reproduce the work and find where it fails.

## Start with the mathematics

**Can 30 unit squares fit inside a square with side length less than six?** Each small square can rotate independently. A grid fits at six. On 13 December 2026, the Squares Project confirmed our improved lower bound. **The side length must exceed 5.8952.** Whether any arrangement fits below six remains open.

[Confirmed result T-394](https://squaremath.org/cases/30.html) · [Independent review](https://github.com/jlevy/squares/blob/2fd815a43c14283e21611a7ca05f268ae6b578a8/docs/project/reviews/review-2026-12-13-park-1226-n30-lower.md) · [Confirmation on issue 1226](https://github.com/jlevy/squares/issues/1226#issuecomment-7682247224)

Building on Hiroaki Hosono and Joost de Winter, we raised the verified lower bound from 5.89339001 to 5.8952. I initiated and directed the research. ChatGPT developed the arguments and verification programs. The Squares Project used Gemini to build a separate checker before reading our code. It verified all 4,473 angle intervals in Revision 2.

[Research files and reproduction instructions](https://github.com/davidpark7500-code/frontier-square-packing)

## Other investigations

- **Cancer research** explores prevention, early detection, treatment and survivorship. Research hypotheses here are exploratory and do not guide clinical care.
- **Frontier Science** explores open questions across disciplines, with an emphasis on tests that can be repeated using public data.

## How to contribute

For the square-packing study, start with the proof and describe a step that needs justification, report a failed verification with your environment and command, or share an independent implementation. Include the commit ID and file name so others can test the same version.

For questions about the broader project, [open a discussion in the issue tracker](https://github.com/davidpark7500-code/the-frontier-project/issues). Please keep private or sensitive data out of public issues.
