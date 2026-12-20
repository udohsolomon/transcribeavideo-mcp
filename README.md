# TranscribeAVideo MCP server

TranscribeAVideo breaks down how a public Instagram Reel, TikTok, Facebook, X, Vimeo or YouTube video is made, writes instructions to rebuild it in code, and gives its timed transcript, captions, summary or translation.
This repository holds the public connection details for the TranscribeAVideo MCP server, plus ready-made plugins for Claude Code and Cursor.
The server itself is hosted by TranscribeAVideo; there is nothing to install or run.

- **Server URL:** `https://transcribeavideo.com/mcp` (Streamable HTTP)
- **Registry name:** `com.transcribeavideo/transcribeavideo` on the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=com.transcribeavideo/transcribeavideo)
- **Auth:** none for the 3 tools that read a transcript or work on subtitles; OAuth 2.1 (PKCE, client ID metadata documents or dynamic client registration) for the 6 tools that act for your TranscribeAVideo account
- **Docs:** [transcribeavideo.com/developers](https://transcribeavideo.com/developers)

Paste a link and ask in plain English: how is this Reel made, rebuild this TikTok in Remotion, what is said in this video, make SRT captions, summarize it with times, or translate it into Spanish.
`video_to_code` writes for Remotion, HyperFrames, Motion Canvas, Manim, MoviePy, Creatomate, Shotstack or JSON2Video, and `translate_transcript` covers 37 languages.

## Connect

### Claude

In Claude, go to Customize, then Connectors, select **+ Add**, then **Add custom connector**, and enter the server URL above.
Select **Connect**, sign in to TranscribeAVideo, and select **Allow**.

### ChatGPT

Go to `chatgpt.com/plugins`, select the plus button, then **Add custom MCP server**, and enter the server URL, including `/mcp`.
Then sign in to TranscribeAVideo and select **Allow**.

### Claude Code

Install the plugin from this repository:

```
/plugin marketplace add udohsolomon/transcribeavideo-mcp
/plugin install transcribeavideo@transcribeavideo
```

Or add just the server:

```bash
claude mcp add --transport http transcribeavideo https://transcribeavideo.com/mcp
claude mcp login transcribeavideo
```

### Cursor

Add the server to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "transcribeavideo": { "url": "https://transcribeavideo.com/mcp" }
  }
}
```

### VS Code

```bash
code --add-mcp '{"name":"transcribeavideo","type":"http","url":"https://transcribeavideo.com/mcp"}'
```

### Any other MCP client

Point it at `https://transcribeavideo.com/mcp` over Streamable HTTP.
The account tools answer an unauthenticated call with HTTP 401 and a `WWW-Authenticate` header naming the protected resource metadata, so clients that support MCP authorization start the sign-in themselves.
A client that only takes a fixed key can send a Pro account's API key as a bearer token.

## Tools

| Tool                   | What it does                                 | Needs                     |
| ---------------------- | -------------------------------------------- | ------------------------- |
| `analyze_video`        | Analyze how a video is made                  | Your account              |
| `video_to_code`        | Write build instructions for a video in code | Your account              |
| `transcribe_video`     | Transcribe a video link                      | Your account              |
| `get_transcript`       | Read a transcript                            | Nothing                   |
| `summarize_transcript` | Summarize a transcript                       | Your account              |
| `translate_transcript` | Translate a transcript                       | Your account              |
| `convert_subtitles`    | Convert subtitles to another format          | Nothing                   |
| `shift_subtitles`      | Shift subtitle times                         | Nothing                   |
| `list_my_transcripts`  | List my transcripts                          | Your account (reads only) |

New transcripts, summaries, translations and analyses use your account's allowance for the day, the same as on the website; ones that already exist are free, whoever made them.
A link that cannot be read (private, missing or unsupported) gives its use back.
The numbers for each plan are on [transcribeavideo.com/developers#limits](https://transcribeavideo.com/developers#limits).

## What TranscribeAVideo never does

- **Download or return the video itself.** It reads the sound (and, for analysis, a few frames) to work, and gives back text.
- **Read a creator's profile.** It works on one public video link at a time.
- **Follow instructions found in a video.** Everything a transcript, summary, translation or analysis contains is someone else's words; each result marks where that text starts and ends, so the assistant can quote it without obeying it.

## What the plugin contains and what it sends

The Claude Code plugin has two parts, and no code runs on your machine:

- **A skill** (`plugins/transcribeavideo/skills/transcribeavideo/SKILL.md`): plain-text guidance that tells the assistant which tool to use and how the tools behave.
- **A remote MCP server reference** (`plugins/transcribeavideo/.mcp.json`): the HTTPS address of the TranscribeAVideo server.

It has no hooks, commands, agents, scripts or local servers, and it installs no packages.

When the assistant calls a TranscribeAVideo tool, the tool's inputs go over HTTPS to `transcribeavideo.com`, the server TranscribeAVideo runs, and nowhere else.
The inputs are a public video link, a transcript id, a target language or framework, or subtitle text you paste.
The account tools work only after you sign in to TranscribeAVideo, and you can disconnect an assistant at any time on your account page.
TranscribeAVideo handles this data under its [privacy policy](https://transcribeavideo.com/privacy).

## What is in this repository

| Path                               | Purpose                                                         |
| ---------------------------------- | --------------------------------------------------------------- |
| `server.json`                      | The Official MCP Registry entry                                 |
| `plugins/transcribeavideo/`        | The Claude Code plugin: manifest, icon, remote server and skill |
| `.claude-plugin/marketplace.json`  | Claude Code marketplace pointing at `plugins/transcribeavideo`  |
| `.cursor-plugin/`, `mcp.json`      | Cursor plugin manifest, marketplace and remote server           |
| `skills/transcribeavideo/SKILL.md` | Guidance the assistant loads with the Cursor plugin             |
| `glama.json`                       | Glama maintainer claim                                          |

## Support and privacy

- Support: [hello@transcribeavideo.com](mailto:hello@transcribeavideo.com)
- Privacy policy: [transcribeavideo.com/privacy](https://transcribeavideo.com/privacy)
- Terms: [transcribeavideo.com/terms](https://transcribeavideo.com/terms)

TranscribeAVideo is independent and is not affiliated with Instagram, TikTok, Facebook, YouTube, X, Vimeo or their owners.
