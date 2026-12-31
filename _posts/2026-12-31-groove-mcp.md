---
layout: post
title: "Making playlists at 4 am, with an AI assistant and a bit of Python"
date: 2026-12-31
author: "guiral Lacotte"
language: english
tags: MCP AI music Python Deezer MusicBrainz
---

**TL;DR:** I got a bit drunk over the holidays, and discovered by accident that an AI agent with a bit of Python is the best way to make playlists. Here is the 1,600-word version.

It's 4 am, you're a bit drunk, and you absolutely need a playlist around that singer. You know, the Vietnamese one, who does K-pop and lives in the US. The name? Lisa? No, not this one. LiSA? No, not this one either. And so on.

Like all good drunk programmers since mid-2025, I open my AI coding assistant, because why not. Chatting turns out to be a surprisingly good way to make a playlist: you say what you want, you look at the result, you correct it. "Two hours of Covenant, the electronic band." "Widen it to similar artists." "I like Prime Mover, add it." The song is called "Prime Movers", and nobody made a fuss about it. The other way is to look for the songs one by one.

Streaming apps are happy to choose for you, of course, but not only with you in mind. It is written in [Spotify's terms of use](https://www.spotify.com/us/legal/end-user-agreement/):

> In any part of the Spotify Service, the Content that you access, including its selection and placement, may be influenced by commercial considerations, including Spotify's agreements with third parties.

I use Deezer. They do the same thing, but in a more subtle way, by promoting the playlists of their own curators.

So I made [groove-mcp](https://github.com/berettavexee/groove-mcp), a small program that lets an AI assistant look things up in Deezer, MusicBrainz, Wikipedia and a few other music catalogs. I ask in my own words, half-remembered names included, and I get a playlist whose rules I can read, and change.

![The groove-mcp mascot](/assets/img/groove-mcp-mascot.png)
*The Dude abides. He also checks his sources.*

## What I ask it

My real requests were barely more reasonable than the one at 4 am:

- **"Two hours of Powerwolf and Beast in Black, but no Orden Organ."** The band is called Orden Ogan, and the assistant understood. I don't like the German guy who dresses up as a cowboy to play [power metal](https://en.wikipedia.org/wiki/Power_metal) ballads, and the assistant respects that.
- **"Czarface really sounds like MF DOOM. Is it the same artist?"** No, but they made two albums together. The next request was for three hours of both, because when it comes to masked characters, [boom bap](https://en.wikipedia.org/wiki/Boom_bap) is the Marvel of rap.

![The covers of "Czarface Meets Metal Face" and "Super What?", drawn like comic books](/assets/img/groove-mcp-czarface-doom.jpg){: width="640"}
*Not the same artist, but the same taste in masks. "Czarface Meets Metal Face" (2018) and "Super What?" (2021), © Silver Age.*

For Powerwolf, the program does nearly everything: two names go in, a playlist comes out. When taste is involved, the assistant chooses the songs, and the program finds each one, in the right version. That is the whole idea: the assistant has the taste, and the program checks the facts.

Left to itself, an assistant works from memory, and it sounds just as confident when that memory is wrong: a song doesn't exist, another is by someone else, and the "1994 original" is actually a 2011 remaster.

## The hard part is naming things

Almost every playlist I asked for broke something, and it was often for the same reason: in music, names are a mess.

Take Lisa. LISA sings in BLACKPINK, and LiSA sings anime themes in Japan. When I asked for the second one, I got her biography and her albums, with the photo, the fans and the songs of the first.

![The covers of "Alter Ego" by LISA and "LEO-NiNE" by LiSA](/assets/img/groove-mcp-lisa.jpg){: width="640"}
*LISA, "Alter Ego" (© Lloud Co./RCA Records), and LiSA, "LEO-NiNE" (© Sony Music Labels).*

There are also a bunch of bands called "Covenant", including a Swedish one that plays [EBM](https://en.wikipedia.org/wiki/Electronic_body_music) and a Norwegian one that plays [black metal](https://en.wikipedia.org/wiki/Black_metal). Now a few words are enough to choose: "Covenant (black metal)".

![The covers of "In Times Before the Light" and "Northern Light", both signed Covenant](/assets/img/groove-mcp-covenant.jpg){: width="640"}
*Two bands called Covenant, two albums with "Light" in the title. "In Times Before the Light" (1997, © Nuclear Blast) is the black metal one. "Northern Light" (2002, © KA2) is the electronic one, despite the snow.*

When I asked for a playlist inspired by Barthezz, the assistant made a point of telling me that it had understood the Dutch [trance](https://en.wikipedia.org/wiki/Trance_music) project, not the goalkeeper. It did better than me: I thought the goalkeeper was Dutch. He is French. The Dutch one is a DJ, and his name is Bart.

Even with the right name, a lot can go wrong:

- **The wrong version.** While I was after [visual kei](https://en.wikipedia.org/wiki/Visual_kei) in the spirit of X Japan, a karaoke track got through: the filter knew the word "karaoke", but not カラオケ.
- **The wrong copy.** Kendrick Lamar's "GNX" came back censored, as if my mom had bought the album.
- **The wrong season.** On Christmas Day, I asked for something inspired by Nouvelle Vague (family Christmas playlist, don't judge me), and got "Santa Baby". During the holidays, Mariah Carey goes through the charts with a killdozer.

Each of these mistakes became a rule in the program. An assistant alone would start from zero in every conversation.

## Why not just a long prompt?

I could have written all this down for the assistant, in a long prompt or in a skill, a set of instructions that it reads before a task. "Check whose page it is. Beware of カラオケ (karaoke). No Santa Baby, unless asked." But every problem I ran into would add a paragraph, with its exceptions. The assistant would have to read them all, apply them to hundreds of results, and forget none. Long, complex, and a waste of tokens.

groove-mcp is an [MCP server](https://modelcontextprotocol.io) instead: a program that the assistant uses as a tool. The rules are in the code, where it never has to read them, and they always apply in the same way. For a playlist from 25 albums, the program makes 52 requests and receives 443 kB of data. The assistant makes one call, and reads 2 kB.

## What it still gets wrong

I asked for French [electro-pop](https://en.wikipedia.org/wiki/Electropop) with bad manners, around Vive la Fête and Bagarre, and the assistant added a band called Magenta. There are at least two. groove-mcp took the page called exactly "Magenta" with the most fans on Deezer: a Welsh [progressive rock](https://en.wikipedia.org/wiki/Progressive_rock) band, with 146. The French one has 11,000, but its page is called "Magenta Club". That is how three songs of progressive rock, one of them nine minutes long, landed in the middle of my electro-pop. The assistant noticed, and chose the songs one by one instead.

One funny thing, since this is New Year's Eve. When it delivered the Vive la Fête playlist, the assistant warned me that some of the lyrics were really crude, and that I should perhaps skip it at the family dinner. The lyrics are in a catalog. Knowing not to play "Petite Putain" in front of the family comes from the agent.

groove-mcp is not neutral either. It goes by what is popular on Deezer, so the artists who get pushed everywhere keep a head start. But the rule is in the code, and nobody can pay to change it.

## Someday this API's gonna end

![Lieutenant Colonel Kilgore, in his cavalry hat, after the napalm strike in "Apocalypse Now"](/assets/img/groove-mcp-kilgore.jpg){: width="640"}
*"Apocalypse Now", Francis Ford Coppola, 1979, © American Zoetrope.*

All this may not work for long. An API is the door that a program uses to read a catalog, and music services are closing theirs one after the other. Last.fm now [requires a Pro subscription](https://linuxundich.de/en/lastfm-api-pro-navidrome-scrobbling/), Spotify [asks for a Premium account](https://developer.spotify.com/blog/2026-02-06-update-on-developer-access-and-platform-security), and some developers expect Deezer to [close as early as January 2027](https://en.deezercommunity.com/features-feedback-44/deezer-api-shutdown-in-january-2027-why-has-there-been-no-formal-announcement-83774).

The open projects, MusicBrainz and ListenBrainz, look like the safest foundation. MusicBrainz is also how groove-mcp tells one Covenant from the other. Both are run by the [MetaBrainz Foundation](https://metabrainz.org/about), a non-profit that lives on ["comparatively a shoestring budget"](https://blog.metabrainz.org/2026/12/29/overloaded-apis-503-responses-and-the-global-rate-limit/). But open does not mean safe. They are [short of money this year](https://blog.metabrainz.org/2026/11/20/state-of-metabrainz-2026/), and here is one of the reasons:

> AI agent traffic means we need more capacity, and AI demand has raised hardware and networking prices.

AI agent traffic is me, at 4 am, looking for Lisa. groove-mcp keeps a cache to bother them as little as possible, but a cache doesn't pay for servers.

**So if you use MusicBrainz or ListenBrainz, directly or through a tool like this one, please [give them some money](https://metabrainz.org/donate).** Just once or every month, by card, by bank transfer or through [GitHub Sponsors](https://github.com/sponsors/metabrainz). When a commercial API closes, I complain and I look for another one. If these two closed, it would be really sad: behind them, volunteers have been fixing the names of bands for more than twenty years, for everyone. And I would have to remember the singers' names by myself.

## Try it

It is free, and the code is [on GitHub](https://github.com/berettavexee/groove-mcp). With [uv](https://docs.astral.sh/uv/) and Claude Code, one command is enough:

```bash
claude mcp add groove --scope user --env GROOVE_SERVICES=music \
  -- uvx --from git+https://github.com/berettavexee/groove-mcp groove-mcp
```

Then ask for *"a two-hour playlist of Eurodance hits released between 1992 and 1998"*. You get a file and, if you ask for it, a [Soundiiz](https://soundiiz.com) link to import the playlist into Deezer, Spotify and others.
