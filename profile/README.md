<div align="center">

<h1>Dango</h1>

<p><strong>Self-hosted tracking & scrobble sync ecosystem for anime, TV, movies, and reading.</strong></p>

[![Dango](https://img.shields.io/badge/Core-dango-ff8fab?style=for-the-badge&logo=go&logoColor=white)](https://github.com/dango-service/dango) [![Kodango](https://img.shields.io/badge/KOReader-kodango-ffd166?style=for-the-badge&logo=lua&logoColor=1e1e2e)](https://github.com/dango-service/kodango) [![mpv-dango](https://img.shields.io/badge/mpv-mpv--dango-8ecae6?style=for-the-badge&logo=mpv&logoColor=1e1e2e)](https://github.com/dango-service/mpv-dango) [![Docs](https://img.shields.io/badge/Docs-dango--docs-a7c957?style=for-the-badge&logo=readthedocs&logoColor=1e1e2e)](https://github.com/dango-service/dango-docs)

</div>

---

### Core — [dango-service/dango](https://github.com/dango-service/dango)

Pure-Go (`CGO_ENABLED=0`) sync daemon with an embedded web UI, transactional SQLite WAL outbox, reversible `Undo` snapshots, and community ID mappings.

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Sources & Scrobble API</h4>
      <ul>
        <li><b>Plex</b>, <b>Jellyfin</b> & <b>Silo</b> (webhooks, polling, routing)</li>
        <li>Universal <code>POST /api/v1/scrobble</code> endpoint</li>
        <li>Personal API Tokens (<code>dango_tok_...</code>) for external apps</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Trackers & Sync Engine</h4>
      <ul>
        <li><b>AniList</b> & <b>MyAnimeList</b> (Anime, Manga, Light Novels)</li>
        <li><b>Trakt.tv</b> & <b>Simkl</b> (TV, Movies, Anime, Ratings, Watchlists)</li>
        <li>Outbox queue, DLQ, Review Queue & <code>community-mapping</code></li>
      </ul>
    </td>
  </tr>
</table>

### Companion Clients

<table>
  <tr>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/dango-service/kodango">Kodango</a> · KOReader Plugin</h4>
      <p>Syncs manga, comics, and reading progress from e-readers and Android directly to Dango.</p>
      <ul>
        <li>Durable offline queue with chronological replay</li>
        <li>Per-folder & series metadata overrides</li>
        <li>Automatic sync via <code>/api/v1/scrobble</code></li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4><a href="https://github.com/dango-service/mpv-dango">mpv-dango</a> · mpv Plugin</h4>
      <p>Lightweight async scrobbler for local anime, TV series, and movies in <code>mpv</code>.</p>
      <ul>
        <li>LST.gg & SeaDex/TRaSH release filename parser</li>
        <li><code>dango.json</code> sidecars with per-season offsets</li>
        <li>Chronological offline queue with zero extra daemons</li>
      </ul>
    </td>
  </tr>
</table>

### Ecosystem & Go Libraries

<table>
  <tr>
    <td width="33%" valign="top">
      <b>Docs & Mappings</b><br /><br />
      <a href="https://github.com/dango-service/dango-docs">dango-docs</a><br />
      <a href="https://github.com/dango-service/community-mapping">community-mapping</a>
    </td>
    <td width="33%" valign="top">
      <b>Tracker Clients (Go)</b><br /><br />
      <a href="https://github.com/dango-service/go-anilist">go-anilist</a> ·
      <a href="https://github.com/dango-service/go-myanimelist">go-myanimelist</a> ·
      <a href="https://github.com/dango-service/go-trakt">go-trakt</a> ·
      <a href="https://github.com/dango-service/go-simkl">go-simkl</a>
    </td>
    <td width="34%" valign="top">
      <b>Media Server Clients (Go)</b><br /><br />
      <a href="https://github.com/dango-service/go-plex">go-plex</a> ·
      <a href="https://github.com/dango-service/go-jellyfin">go-jellyfin</a> ·
      <a href="https://github.com/dango-service/go-silo">go-silo</a>
    </td>
  </tr>
</table>
