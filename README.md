# Rob Linton

**Founder of SureDrop · Global Product Lead, Senetas**

I build systems that let organisations control where their data lives and how software uses it. My work spans encrypted file sharing, cloud infrastructure and tools for running AI workloads. I've spent thirty years building these systems and the teams behind them.

[Engineering and product history](https://roblinton.com/record/) · [Website](https://roblinton.com) · [Keybase](https://keybase.io/roblinton)

## Selected engineering work

| Project | Engineering question | Where to start |
| --- | --- | --- |
| [Blast Radius](https://github.com/rob-linton/blast-radius) · Python, AWS | How do you show which resources a set of AWS credentials can reach? | [See the example report](https://github.com/rob-linton/blast-radius/blob/main/docs/example.png) or run the offline demo below. |
| [Claw Machine](https://github.com/rob-linton/clawmachine) · Rust, Redis, Flutter | How do workers claim jobs, handle failures and pass results between pipeline steps? | [Follow a job from the queue to completion](https://github.com/rob-linton/clawmachine/blob/main/WALKTHROUGH.md). |
| [NIST/FIPS review skill](https://github.com/rob-linton/claude-skill-nist-fips) · Python, Claude Code | How can a reviewer trace a control mapping back to a reproducible reference catalogue? | [Inspect the source checks](https://github.com/rob-linton/claude-skill-nist-fips/blob/main/tests/test_oscal_source.py) and [CI runs](https://github.com/rob-linton/claude-skill-nist-fips/actions). This independent tool helps with review and does not confer certification. |

For a quick example, run this from a checkout of [Blast Radius](https://github.com/rob-linton/blast-radius). It creates an HTML report with synthetic data and makes no calls to AWS.

```sh
python3 blast_radius.py --selftest
```

## Product and engineering history

The [record page](https://roblinton.com/record/) provides sources for the awards and history below and explains the status of the patent filings.

- Originated **HAOS**, the governed AI data platform, at Senetas. Sole inventor on US
  patent filings (patent pending).
- Built **Podzy**, an encrypted, fully on-premise alternative to Dropbox. It won the
  2013 national iAward ahead of Fujitsu and CSIRO, was acquihired by Senetas in 2015
  (acquisition completed 2017), and became SureDrop, distributed globally by Thales.
- Wrote [one of the first practitioner guides to AWS migration](https://www.amazon.com/Amazon-Web-Services-Enterprise-Application/dp/1849681945)
  (Packt, 2011) and founded Australia's first AWS user group, now the country's oldest.
- Named an [AWS Community Hero](https://aws.amazon.com/blogs/aws/welcome-the-newest-aws-community-heroes-summer-2015/)
  by Amazon in 2015. Their words, not mine.
- Co-founder and CTO of LogicalTech SysTalk, winner of the 2010 Australian iAwards and
  an Asia-Pacific APICTA award.
- Australian land-speed record holder. The record is real. The speed was not the point.
