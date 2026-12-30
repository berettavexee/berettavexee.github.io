---
layout: post
title: "groove-mcp: giving an AI assistant a record collection to check"
date: 2026-12-31
author: "guiral Lacotte"
language: english
tags: MCP AI music Python Deezer MusicBrainz
---

Ask an AI assistant for a playlist and you will get one in seconds. It will look good, too. Then you try to play it: one song does not exist, another is by someone else, and the "1994 original" is a 2011 remaster.

The assistant knows a lot about music, but it works from memory, and it sounds just as confident when that memory is wrong. [groove-mcp](https://github.com/berettavexee/groove-mcp) gives it something to check against: Deezer, MusicBrainz, ListenBrainz, Wikipedia and a few other catalogs.

![The groove-mcp mascot](/assets/img/groove-mcp-mascot.png)
*The Dude abides. He also checks his sources.*

## What is an MCP server?

The [Model Context Protocol](https://modelcontextprotocol.io) is an open standard for connecting AI assistants to external tools. A server describes what it can do ("look up a song", "build a playlist"), and the assistant calls it when a question needs it. groove-mcp is a small Python program that runs on your own computer, next to the assistant.

## Why not let the assistant call the APIs?

It could. Most of these catalogs have a public API, and a good model can write the requests. But finding the right recording takes a lot of small, boring steps: search, compare the versions, discard the live and karaoke ones, find the *original* release date, wait because MusicBrainz accepts one request per second, and try again when it is down.

None of that needs an AI. It needs ordinary code, written once and tested. So the work is split:

- **the assistant** understands the request, and chooses the songs when taste is involved;
- **the server** searches, checks, sorts, and returns a short answer.

![How groove-mcp splits the work](/assets/img/groove-mcp-architecture.svg)
*A playlist from 25 albums, with an empty cache: one call for the assistant, 52 requests for the server.*

## The hard part is the names

Give an agent a search tool, and it will most likely search, take the first plausible result and move on. The first versions of groove-mcp did much the same, and that is how we found out how often it goes wrong. The mistakes are hard to spot, because the answer always *looks* right.

### Different artists, same name

LISA sings in BLACKPINK. LiSA sings anime themes in Japan. Asked about LiSA, an early version returned her biography and her albums, with the photo, the fans and the songs of the other one. Each catalog had been searched by name, and nothing said that the answers were about two people.

The fix is to stop trusting names. MusicBrainz often knows the Deezer page of an artist, so groove-mcp asks *who has this page?* rather than *who is called Lisa?* When the page is unknown and the name is shared, it looks for an album in common, and leaves the data out if there is none.

![Matching by name or by page](/assets/img/groove-mcp-homonyms.svg)
*The same name is not the same person: the page on Deezer settles it.*

When you want the less famous one, a few words are enough: "Covenant (black metal)" is the Norwegian band, now called The Kovenant, and not the Swedish electronic one. If no description fits, the known ones are suggested, instead of silently using the most famous artist.

### Same song, different spelling

Deezer writes "Bitter Sweet Symphony" for the studio version, and "Bittersweet Symphony" for a live one. Ask for the second spelling, and the closest title is the live version: one space changes the recording. Titles that only differ by their spaces are now treated as equal, and the usual version wins.

The opposite happens too: "9PM (Till I Come)" and "9 PM - Till I Come" are one song, and should not be twice in a playlist.

We expected typos to be worse. They are not: of 120 real songs with a mistake added, 118 gave the same version, 2 were not found, and none gave a wrong one.

### Same song, different alphabet

People write "Kino - Gruppa krovi"; the catalog has "Группа крови". Deezer does know the transcription, but only when it is asked for the title *without* the artist, which is not what anyone would try first. groove-mcp tries it, asks ListenBrainz as well, and suggests the original title. It does not pick it by itself, since a transcription cannot be verified. This is where the assistant is useful: it can read both, and confirm.

### Same album, several times

- **Editions.** "Midnights" returned the *3am Edition*. The original is now preferred, unless you name another one.
- **Sequels.** "Alfredo" returned "Alfredo 2".
- **Singles.** "Starboy" is an album and a single. The album wins when you ask for an album.
- **Albums named after the artist.** Weezer has made several albums called "Weezer". The year decides: "Weezer (1994)" is the blue one.
- **Censored copies.** Deezer had several copies of Kendrick Lamar's "GNX", and the first was a censored one that few people listen to. Explicit versions now come first, then the most popular copy.

### What an agent alone would have to do

| Problem | The easy answer | What groove-mcp does |
|---|---|---|
| Artists with the same name | The most famous one, or a mix of both | Matches the pages, then the albums |
| Spelling | The closest title, even if it is live | Ignores spaces, prefers the usual version |
| Another alphabet | "Not found" | Suggests the original title |
| Several editions | The first result | The original edition, uncensored |
| A song that does not exist | A confident answer | "Not found", with real songs of the artist |

A good agent could work all this out, with enough calls, tokens and patience. But it would start from zero in every conversation, and might do it differently each time. In the server, each lesson is learned once, then covered by a test. There are about 600 of them.

Those tests matter, because intuition is a poor guide here. To shorten overlong tracks, my first rule was to lower the score of long versions. It fixed the song I was looking at, and broke "Purple Rain". Rules are now checked on many songs before they are kept.

## When a catalog is down

MusicBrainz is a wonderful resource, run by a non-profit and open to all. It is also busy: it accepts one request per second, and on the day of my tests it answered "503, try again later" most of the time. A single answer could take up to 8 attempts and about ten seconds. For an agent calling the API directly, that means a slow conversation, or a missing answer that it may be tempted to fill from memory.

groove-mcp keeps what it finds in a cache on your computer, and uses it in two ways:

- **To ask less.** The code of a recording and its date on Deezer never change, so they are kept for good. The original year of a song is kept for a year, and popularity for a day.
- **To keep answering.** An expired entry is not thrown away, but kept for 90 days. When MusicBrainz is saturated, it is asked once, then the older answer is used, with a warning. A genre or a release year from last month is almost always still right, and much better than nothing.

To measure it, I took the same six requests (a song, an album, an artist and three playlists) and moved the clock forward, with the earlier version of the cache and with this one:

| Asked again after | Earlier version | Now |
|---|---|---|
| 2 hours | 91 API requests | 3 |
| 40 days | 440 API requests | 132 |

It gets better with use, since people come back to the same artists. It is also a matter of courtesy: these services are free, and the best way to thank them is not to ask the same question twice.

The cache cannot help with an artist you have never asked about. In that case the other catalogs still answer, and the result says which ones did.

## What else it brings

**Fewer invented songs.** Every track of a playlist is looked up on Deezer. "Radiohead - Purple Elephant Sunrise" comes back as not found, along with real Radiohead songs.

**Far less to read.** Everything a tool returns costs tokens. Here, most of the data never reaches the model:

| Request | API requests | Data received | Read by the assistant |
|---|---|---|---|
| All about a song | 7 | 136 kB | 2.2 kB |
| A playlist from 25 albums | 52 | 443 kB | 2.0 kB |
| An hour of city pop | 29 | 2.9 MB | 0.7 kB |

**Smaller models are often enough.** In a small test, Claude Haiku 5.5 answered the factual questions as well as Opus 5.6, for about $0.001 per request instead of $0.034. It fell short on "French songs about rain", where the model has to know the songs itself.

**It is not tied to one assistant.** The same server works with any client that can run a local MCP server. The API keys, all optional, stay in a file on your computer, and so does the cache.

## What it does not fix

Catalogs make mistakes too. On MF DOOM's album *Born Like This*, "Still Dope" is performed by Empress Stahhr, but Deezer files it under MF DOOM: ask for it under her name, and it is not found. The server suggests the MF DOOM entry, and it takes someone who knows the album to see that it is the right one.

Some cases remain open. An EP with the same title as an album has no rule of its own yet. And choosing between artists with the same name needs MusicBrainz: when it is down, you get an error rather than the wrong artist.

MCP has a cost as well: many clients load the description of every tool into every conversation. That is why groove-mcp can be limited to its four main tools, which are enough for most uses.

## Enjoy it while it lasts

All this may not work for long, because music services are closing their APIs one after the other. Since December 1st, reading Last.fm's metadata through its API, or creating a new key, [requires a Pro subscription](https://linuxundich.de/en/lastfm-api-pro-navidrome-scrobbling/), at [€49.99 a year](https://www.last.fm/pro) (who pays that for Last.fm?). Spotify [asks for a Premium account](https://developer.spotify.com/blog/2026-02-06-update-on-developer-access-and-platform-security) to use its API in development mode. Deezer no longer accepts new applications. Its catalog can still be read without a key, which is what groove-mcp does, but Deezer says it is ["reviewing the timeline and future approach"](https://en.deezercommunity.com/features-feedback-44/deezer-api-shutdown-in-january-2027-why-has-there-been-no-formal-announcement-83774) of its public API, and some developers expect it to close as early as January 2027. Without Deezer, the playlists would have to be rebuilt on something else. The open projects, MusicBrainz and ListenBrainz, look like the safest foundation, and one more reason to support them.

## Try it

With [uv](https://docs.astral.sh/uv/) and Claude Code:

```bash
claude mcp add groove --scope user --env GROOVE_SERVICES=music \
  -- uvx --from git+https://github.com/berettavexee/groove-mcp groove-mcp
```

Then ask for *"a two-hour playlist of Eurodance hits released between 1992 and 1998"*. You get a CSV file and, if you ask for it, a [Soundiiz](https://soundiiz.com) link to import the playlist into Deezer, Spotify and others.

The code is [on GitHub](https://github.com/berettavexee/groove-mcp) under the MIT license, and the [findings](https://github.com/berettavexee/groove-mcp/blob/main/finding.md) tell what was measured, including what did not work.
