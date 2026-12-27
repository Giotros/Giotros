<p align="center">
  <img src="banner.svg" alt="George Trochidis. A wet road through fog and tall trees, one yellow light ahead." width="100%"/>
</p>

I work with people all day and build software the rest of the time. The two are not as separate as they sound. Most of what I make starts as a conversation: someone describes a problem in plain words, and I go looking for the mechanism underneath it.

Right now I am a Sales Account Manager at e-avenue in Thessaloniki. I started there in a technical role, which is probably why I still read the logs before I read the pitch deck.

### Selected work

<table>
<tr>
<td width="50%" valign="top">

**[VERA, AI content detector](https://github.com/Giotros/vera-ai-content-detector)**

Checks whether an image or video looks AI generated, and it does the whole thing locally. No uploads, no account, no waiting on someone else's server. I wanted a tool I could hand to a person and say: your files never leave your machine.

`Python` `OpenCV` `PyQt5`

</td>
<td width="50%" valign="top">

**[Serverless RAG](https://github.com/Giotros/Serverless-Rag)**

Ask questions over your own documents without running a server for it. The interesting part was never the chat window. It was making retrieval cheap enough that a small team could actually keep it switched on.

`Python` `AWS` `RAG`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[obsidian-security](https://github.com/Giotros/obsidian-security)**

A small, transparent security suite for Linux servers. Plain Bash, zero dependencies, readable end to end. If a security tool asks for blind trust, it has already failed at its job.

`Bash` `Linux` `Security`

</td>
<td width="50%" valign="top">

**[b2bdata](https://github.com/Giotros/b2bdata)**

Reads demand out of supplier stock. Compare two snapshots of a catalogue and the rate at which stock disappears tells you what is selling, even when nobody shares sales data with you.

[Live demo](https://b2bdata.pages.dev)

`JavaScript` `Data` `Snapshot diffing`

</td>
</tr>
<tr>
<td width="50%" valign="top">

**[jarvis-digital-twin](https://github.com/Giotros/jarvis-digital-twin)**

A personal AI assistant experiment with one rule I care about: its memory stays inspectable. You can open it, read what it remembers, and correct it. Assistants you cannot audit are just confident strangers.

`Python` `AI` `Memory`

</td>
<td width="50%" valign="top">

**[markoten](https://markoten.com)**

A marketplace for buying and selling SaaS products, with listings, claiming, comparison and pricing. Built with Next.js and Postgres, and currently moving to a new home so it stays up without drama.

`TypeScript` `Next.js` `Postgres`

</td>
</tr>
</table>

### Projects at a glance

| Project | What it does | Stack |
| --- | --- | --- |
| [VERA](https://github.com/Giotros/vera-ai-content-detector) | Checks whether an image or video looks generated, entirely on your own machine | Python, OpenCV, PyQt5 |
| [InfoTracker](https://github.com/Giotros/infotracker) | Tracks supplier product data from XML feeds, with history | FastAPI, PostgreSQL, Next.js |
| [xml-change-tracker](https://github.com/Giotros/xml-change-tracker) | Snapshots an XML feed and shows what changed between two dates | Python, pandas, Streamlit |
| [Serverless RAG](https://github.com/Giotros/Serverless-Rag) | Questions over your own documents without running a server | Python, AWS |
| [obsidian-security](https://github.com/Giotros/obsidian-security) | A small, readable security suite for Linux servers | Bash, Linux |
| [b2bdata](https://github.com/Giotros/b2bdata) | Reads demand out of how fast supplier stock disappears | JavaScript, data |

### How I work

I like small tools that do one thing honestly. I would rather ship a rough version people can touch than a perfect plan nobody sees. When something breaks, I want the error message to tell the truth. When a number goes in a README, it should be a number I measured.

A few habits that show up across these repos:

- Local first when privacy matters, cloud when it earns its place
- Secrets in environment variables, never in code, and example files with placeholders only
- Documentation written for the next person, who is usually me in six months

### Elsewhere

[LinkedIn](https://www.linkedin.com/in/george-trochidis/) is the formal version of this page. This one is closer to how I actually think.

If you found something here useful, or you think one of these ideas should exist in a different shape, open an issue. I read them.
