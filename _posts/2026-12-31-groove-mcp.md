---
layout: post
title: "groove-mcp: giving an AI assistant a record collection to check"
date: 2026-12-31
author: "guiral Lacotte"
language: english
tags: MCP AI music Python Deezer MusicBrainz
---

It's 4 am, you're a bit drunk, and you absolutely need a playlist around that singer. You know, the Vietnamese one, who does K-pop and lives in the US. The name? Lisa? No, not this one. LiSA? No, not this one either. And so on.

Like all good drunk programmers since mid-2025, I open my AI coding assistant, because why not. Chatting turns out to be a surprisingly good way to make a playlist: you say what you want, you look at the result, you correct it. One of mine took three messages: "two hours of Covenant, the electronic band", "widen it to similar artists", "I like Prime Mover, add it". The song is called "Prime Movers", and nobody made a fuss about it. The other way is to look for 25 songs one by one, or to choose between two kinds of ready-made playlists: the ones made by the platform's curators, and the thousands made by fans.

Streaming apps are happy to choose for you, of course, but not only with you in mind. It is written in [Spotify's terms of use](https://www.spotify.com/us/legal/end-user-agreement/):

> In any part of the Spotify Service, the Content that you access, including its selection and placement, may be influenced by commercial considerations, including Spotify's agreements with third parties.

Its page about [recommendations](https://www.spotify.com/us/safetyandprivacy/understanding-recommendations) gives an example, Discovery Mode. An artist or a label picks a song to push, "Spotify charges a commission on streams of that song", and this "increases the likelihood of the selected songs being recommended". Not in the playlists made by its editors, it says. I use Deezer. They do the same thing, but in a more subtle way, by promoting the playlists of their own curators.

So [groove-mcp](https://github.com/berettavexee/groove-mcp) comes from a real need: asking for music in my own words, half-remembered names included, and getting a playlist whose rules I can read, and change. It connects an AI assistant to Deezer, MusicBrainz, ListenBrainz, Wikipedia and a few other catalogs.

![The groove-mcp mascot](/assets/img/groove-mcp-mascot.png)
*The Dude abides. He also checks his sources.*

## Christmas Eve, 56 calls

AI agents know a lot about music, but their knowledge is far from perfect. Ask them about a niche genre or the latest albums, and they will mostly end up running dozens of internet searches, with a significant risk of getting it wrong. It takes time, and it breaks the flow of the conversation.

The first request, on Christmas Eve, was a playlist around [aisagasu eye shadow](https://www.deezer.com/artist/218680965), a Japanese solo project that calls its own music "emotional loud / digital mixture rock". It worked: 42 songs by twelve bands, 2 h 34 of guitars and screaming, in a file ready for Deezer.

It was also a waste of resources. That playlist took 56 calls and about 50,000 tokens, many of them spent on things like the addresses of album covers. Nobody wants to pay several cents in tokens for each playlist, or to wait forever for it. So most of the work on groove-mcp since then has gone into saving resources: fewer calls, shorter answers, requests in parallel, and a cache.

The other issue was reliability. Left to itself, an assistant works from memory, and it sounds just as confident when that memory is wrong: a song doesn't exist, another is by someone else, and the "1994 original" is actually a 2011 remaster.

All of this is very common in music. Humans sort it out by intuition, from the context and from how well known an artist or a song is. But outside of mainstream music, an LLM has very little to go on.

## What is an MCP server?

The [Model Context Protocol](https://modelcontextprotocol.io) is an open standard for connecting AI assistants to external tools. A server describes what it can do ("look up a song", "build me a playlist"), and the assistant calls it when a question needs it. groove-mcp is a small Python program that runs on your own computer, next to the assistant.

## What I ask it

My real test requests were barely more reasonable than the one at 4 am:

- **"A playlist for a Romanian wedding."** 50 songs, 2 h 54, in the order of the evening: farewell to the bride, dinner, first dance, folk dances, and *manele* at the end of the night, grouped together because some Romanians can't stand them. You know those songs with cringeworthy music videos that mix a violin, a synthesizer, and a dancer in tights with holes in them? That is *manele*.
- **"The gayest playlist possible, mostly from the last twenty years."** 46 songs, from Diana Ross to Chappell Roan, with a Eurovision break.
- **"Two hours of Powerwolf and Beast in Black, but no Orden Organ."** 28 songs, 2 h 00 min 49 s. The band is called Orden Ogan, and the assistant understood. Despite all the platforms' efforts, I don't like the German guy who dresses up as a cowboy to play power metal ballads, and the assistant respects that.
- **"20 songs by artists close to Shaârghot (French industrial metal)."** 20 industrial metal bands, three of them with fewer than 400 fans on Deezer. Because I like to support local bands that rock out live, even if they're not very well known.
- **"Czarface really sounds like MF DOOM. Is it the same artist?"** No, but they made two albums together. The next request was for three hours of both, with DOOM's other masks and half of the Wu-Tang Clan. Because when it comes to masked characters, boom bap is the Marvel of rap.

![The covers of "Czarface Meets Metal Face" and "Super What?", drawn like comic books](/assets/img/groove-mcp-czarface-doom.jpg){: width="640"}
*Not the same artist, but the same taste in masks. "Czarface Meets Metal Face" (2018) and "Super What?" (2021), © Silver Age.*

For Powerwolf, the server does nearly everything: two names go in, a playlist comes out. For the wedding, the assistant chooses every song, because no catalog knows that the bride has to say her goodbyes first. The server then finds each one, in the right version.

## Why not let the assistant call the APIs?

It could. Most of these catalogs have a public API, and a good model can write the requests. But finding the right recording takes a lot of small, boring steps: compare the versions, discard the live and karaoke ones, find the *original* release date, wait because MusicBrainz accepts one request per second, and try again when it is down.

None of that needs an AI. It needs ordinary code, written once and tested. All of these requests have a cost in tokens and latency. So the work is split:

- **the assistant** does the smart things: understands the request, and chooses the songs when taste is involved;
- **the server** does the legwork: searches, checks, sorts, and returns a short answer.

![How groove-mcp splits the work](/assets/img/groove-mcp-architecture.svg)
*A playlist from 25 albums, with an empty cache: one call for the assistant, 52 requests for the server.*

## The hard part is naming things

Give an agent a search tool, and it will most likely search, take the first plausible result and move on. The first versions of groove-mcp did much the same, and almost every playlist I asked for broke something. The mistakes are hard to spot, because the answer always *looks* right at first.

For a style, groove-mcp looks at what people put in their public playlists. Asked for *muzica de nunta*, "wedding music" in Romanian, Deezer came back with *música de ninar*: lullabies, in Portuguese, along with a playlist called "Aladdin Português".

Its search is fuzzy, and nobody was reading the names. A playlist now only counts if its name contains the words of the style. When there are too few, the server tries a simpler name, here *nunta*, and says so.

### Different artists, same name

I asked for Lisa, "the former member of BLACKPINK". Genius still lists her as a member, so the first mistake was mine. The answer was right, but only by luck. There is also LiSA, who sings anime themes in Japan, and asking for her returned her biography and her albums, with the photo, the fans and the songs of the other one. Each catalog had been searched by name, and nothing said that the answers were about two different artists.

![The covers of "Alter Ego" by LISA and "LEO-NiNE" by LiSA](/assets/img/groove-mcp-lisa.jpg){: width="640"}
*LISA, "Alter Ego" (© Lloud Co./RCA Records), and LiSA, "LEO-NiNE" (© Sony Music Labels). One small "i", two careers.*

The fix is to stop trusting names. MusicBrainz often knows the Deezer page of an artist, so groove-mcp asks *who has this page?* rather than *who is called Lisa?* When the page is unknown and the name is shared, it looks for an album in common, and leaves the data out if there is none.

![Matching by name or by page](/assets/img/groove-mcp-homonyms.svg)
*Find the right page first, then the artist.*

This isn't an isolated case. I tested 100 artists taken from my own playlists, and two of them turned into someone else. Jupiter, a visual kei band, became a Romanian singer (them again!). Havok, an American thrash metal band, became a Swedish death metal band. There are also a bunch of bands called "Covenant", including a Swedish one that plays EBM and a Norwegian one that plays black metal. The Norwegians had the good sense to rename themselves The Kovenant, but it's still a mess when it comes to their older albums.

![The covers of "In Times Before the Light" and "Northern Light", both signed Covenant](/assets/img/groove-mcp-covenant.jpg){: width="640"}
*Two bands called Covenant, two albums with "Light" in the title. "In Times Before the Light" (1997, © Nuclear Blast) is the black metal one. "Northern Light" (2002, © KA2) is the electronic one, despite the snow.*

It's complicated for a human, so imagine what it is for an LLM. Now a few words are enough to tell the bands apart, by genre or by country: "Covenant (black metal)". Without a description, the most popular artist wins. If the description fits nobody, groove-mcp lists the ones it knows. There are at least two bands called Nirvana. Have you ever heard of the British one, from the '60s? Me neither.

The assistant is careful about this too. When I asked for a playlist inspired by Barthezz, it made a point of telling me that it had understood the Dutch trance project, not the goalkeeper. (Is that even a real Dutch name?)

### Same song, three times

That Barthezz playlist had another problem: "Luvstruck", by Southside Spinners, was in it three times, as the original, "2005" and "2010". It also had "Turn the Tide", by Sylver, in a version of eight minutes.

The first one was easy: a year at the end of a title no longer makes it another song. For the second, my first rule was to lower the score of long extended versions. It fixed Sylver, and broke other things.

### Same song, different spelling

Deezer writes "Bitter Sweet Symphony" for the studio version, and "Bittersweet Symphony" for a live one. Ask for the second spelling, and the closest title is the live version: one space changes the recording. Titles that only differ by their spaces are treated as equal, and the usual version wins most of the time. I had used this trick in another project, and it's worth sharing: removing the spaces, the punctuation and all the special characters from a title makes matching much better.

I expected typos to be worse, but in the end I had to make some up for the tests. The days of manually tagged files and 25 different spellings for the same band name seem to be over.

### Same song, different alphabet

While I was after visual kei in the spirit of X Japan, a karaoke track got through: the filter knew the word "karaoke", but not カラオケ.

Titles are harder. People write "Kino - Gruppa krovi"; the catalog has "Группа крови". Deezer does know the transcription, but only when it is asked for the title *without* the artist, which is not what anyone would try first. groove-mcp tries it, asks ListenBrainz as well, and suggests the original title. It does not pick it by itself, since a transcription cannot be verified. This is where the assistant is useful: it can read both, and confirm.

### Same album, several times

I gave groove-mcp the best albums of 2024, a list that DZplaylist (another personal project, which generates playlists) had already turned into a playlist in July, and had the two compared. For Kendrick Lamar's "GNX", Deezer had several copies, and groove-mcp had taken a censored one (for when your mom bought the wrong version of the album, or when all you have is the radio, I guess). Explicit versions now come first, then the most popular copy.

So I had to test it with music that was likely to be censored. Since nobody cares about Norwegians who want to burn down churches, I dove into boom bap, with its masked rappers and its lyrics that scare the bourgeoisie. It was not that simple, because the tracks of a censored album are not always marked as censored.

But now, with groove-mcp, you can listen to a playlist of Czarface, Ghostface Killah and MF DOOM in the original versions, as intended.

Other cases came up on the way:

- **Editions and sequels.** "Midnights" returned the *3am Edition*, and "Alfredo" returned "Alfredo 2". The original is now preferred, unless you name another one.
- **Singles.** "Starboy" is an album and a single. The album wins when you ask for an album.
- **Albums named after the artist.** I wanted the 2026 album by American Football, and groove-mcp took the one from 1999. The year now decides: "Weezer (1994)" is the blue one.

### Right song, wrong season

On Christmas Day, I asked for something inspired by Nouvelle Vague, the French band that plays punk and new wave as bossa nova (family Christmas playlist, don't judge me). Among Air, Koop and Astrud Gilberto came "Santa Baby", by Pink Martini. During the holidays, the popularity of songs is turned upside down: Mariah Carey goes through the charts with a killdozer.

So one of the first features was to recognize Christmas songs.

### What an agent alone would have to do

| Problem | The easy answer | What groove-mcp does |
|---|---|---|
| Artists with the same name | The most famous one, or a mix of both | Matches the pages, then the albums |
| Spelling | The closest title, even if it is live | Ignores spaces, prefers the usual version |
| Another alphabet | "Not found" | Suggests the original title |
| Several editions | The first result | The original edition, uncensored |
| A song that does not exist | A confident answer | "Not found", with real songs of the artist |

A good agent could work all this out, with enough calls, tokens and patience. But it would start from zero in every conversation, and might do it differently each time. In the server, each lesson is learned once, then covered by a test. There are about 600 of them.

## When a catalog is down

MusicBrainz is a wonderful resource, run by a non-profit and open to all. It is also really busy: it accepts one request per second, and often answers "503, try again later". On Christmas Day, for a playlist around Gojira, it turned down 5 requests out of 7. A single answer could take up to 8 attempts and about ten seconds. For an agent calling the API directly, that means a slow conversation, or a missing answer that it may be tempted to fill from memory.

groove-mcp keeps what it finds in a cache on your computer, and uses it in two ways:

- **To ask less.** The code of a recording and its date on Deezer never change, so they are kept for good. The original year of a song is kept for a year, and popularity for a day.
- **To keep answering.** An expired entry is not thrown away, but kept for 90 days. When MusicBrainz is saturated, it is asked once, then the older answer is used, with a warning. A genre or a release year from last month is almost always still right, and much better than nothing.

To measure it, I took the same six requests (a song, an album, an artist and three playlists) and moved the clock forward, with the earlier version of the cache and with this one:

| Asked again after | Earlier version | Now |
|---|---|---|
| 2 hours | 91 API requests | 3 |
| 40 days | 440 API requests | 132 |

It gets better with use, because listeners are creatures of habit. It is also a matter of courtesy: these services are free, and the best way to thank them is not to hammer them with the same request twice.

The cache cannot help with an artist you have never asked about. In that case the other catalogs still answer, and the result says which ones did.

## What else it brings

**Fewer invented songs.** Every track of a playlist is looked up on Deezer. "Radiohead - Purple Elephant Sunrise" comes back as not found, along with real Radiohead songs.

**The right recordings, all the way to Deezer.** Each song comes with its [ISRC](https://en.wikipedia.org/wiki/International_Standard_Recording_Code), the international code of a recording. The Barthezz playlist, once imported into Deezer, had the same 28 recordings in the same order, even when a title was written differently. Another one, with 190 songs, arrived just as complete.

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

Homonyms still get through when nobody says which one is meant. I asked for a playlist around Vive la Fête and Bagarre, French-language electro-pop with bad manners, and the assistant added Magenta to the list of similar bands. There are at least two: a French electro-pop band, the one it wanted, and a Welsh progressive rock band. It gave the name and nothing else, so groove-mcp took the page called exactly "Magenta" with the most fans on Deezer: the Welsh one, with 146. The French band has 11,000, but its page is called "Magenta Club". That is how three songs of progressive rock, one of them nine minutes long, landed in the middle of my electro-pop. The assistant noticed, and chose the songs one by one instead.

![The covers of "Seven", with statues in the dark, and "Long Feu", with a neon frame, both signed Magenta](/assets/img/groove-mcp-magenta.jpg){: width="640"}
*Same name, different medicine. "Seven" (2004, © F2 Music) is Welsh progressive rock. "Long Feu" (2020, © SUNATA) is French electro-pop, with a box of tranquilizers.*

Asking for "Magenta (French band)" finds the right one, but only MusicBrainz knows these descriptions. When it is down, groove-mcp cannot tell the two bands apart, and returns an error rather than the wrong one.

An EP with the same title as an album has no rule of its own yet.

groove-mcp is not neutral either. It goes by what is popular on Deezer, so the artists who get pushed everywhere keep a head start. But the rule is in the code, and nobody can pay to change it.

MCP has a cost as well: many clients load the description of every tool into every conversation. That is why groove-mcp can be limited to its four main tools, which are enough for most uses.

## Enjoy it while it lasts

![Lieutenant Colonel Kilgore, in his cavalry hat, after the napalm strike in "Apocalypse Now"](/assets/img/groove-mcp-kilgore.jpg){: width="640"}
*"Someday this war's gonna end." Kilgore sounds sorry about it, and I feel the same about free APIs. ("Apocalypse Now", Francis Ford Coppola, 1979, © American Zoetrope.)*

All this may not work for long, because music services are closing their APIs one after the other. Since December 1st, reading Last.fm's metadata through its API, or creating a new key, [requires a Pro subscription](https://linuxundich.de/en/lastfm-api-pro-navidrome-scrobbling/), at [€49.99 a year](https://www.last.fm/pro) (who pays that for Last.fm?). Spotify [asks for a Premium account](https://developer.spotify.com/blog/2026-02-06-update-on-developer-access-and-platform-security) to use its API in development mode. Deezer no longer accepts new applications. Its catalog can still be read without a key, which is what groove-mcp does, but Deezer says it is ["reviewing the timeline and future approach"](https://en.deezercommunity.com/features-feedback-44/deezer-api-shutdown-in-january-2027-why-has-there-been-no-formal-announcement-83774) of its public API, and some developers expect it to close as early as January 2027. Without Deezer, the playlists would have to be rebuilt on something else. The open projects, MusicBrainz and ListenBrainz, look like the safest foundation, and one more reason to support them.

## Try it

With [uv](https://docs.astral.sh/uv/) and Claude Code:

```bash
claude mcp add groove --scope user --env GROOVE_SERVICES=music \
  -- uvx --from git+https://github.com/berettavexee/groove-mcp groove-mcp
```

Then ask for *"a two-hour playlist of Eurodance hits released between 1992 and 1998"*. You get a CSV file and, if you ask for it, a [Soundiiz](https://soundiiz.com) link to import the playlist into Deezer, Spotify and others.

The code is [on GitHub](https://github.com/berettavexee/groove-mcp) under the MIT license, and the [findings](https://github.com/berettavexee/groove-mcp/blob/main/finding.md) tell what was measured, including what did not work.

One last thing, since this is New Year's Eve. When it delivered the Vive la Fête playlist, the assistant warned me that some of the lyrics were crude, and that I should perhaps skip it at the family dinner on the 31st.

It said so from memory, but it could have checked: groove-mcp can fetch the lyrics of a song, when [LRCLIB](https://lrclib.net), a free lyrics database, has them. For that playlist, it has all 50. Deezer only marks three of the songs as explicit. So the lyrics are in a catalog. Knowing not to play "Petite Putain" in front of the family is not. Still, groove-mcp could save you some embarrassment at the family dinner.
