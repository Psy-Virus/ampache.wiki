## Ampache-doped...

  * is a fork from Ampache which is not maintained anymore (or at least not as it's supposed to be).
  * has been started by Afterster and SUTJael in order to rewrite/update all things missing/broken in Ampache.
  * is built for community: always opened to discussion / features proposal. Don't hesitate to help us.
  * uses only PHP/CSS.
  * a solution for accessing your music/video clip collection from any device.

## Few functionalities...

  * [Web Player](WebPlayer) (HTML5 and/or Flash web players) (embedded or popup)
  * [Subsonic Backend](SubsonicBackend) (any subsonic client can play Ampache content transparently)
  * [Plex Backend](PlexBackend) (works only with servers without MyPlex authentication)
  * [Localplay for Httpq/MPD/VLC/XBMC](Localplay), [Stream](Stream), [Democratic](Democratic)
  * [Live streams/Radio](LiveStream)
  * [Subsonic remote catalog](SubsonicCatalog) (you can import musics coming from an existing Subsonic instance)
  * [Dropbox remote catalog](DropboxCatalog)
  * [Soundcloud remote catalog](SoundCloudCatalog)
  * [GoogleMusic remote catalog](GoogleMusicCatalog)
  * [Another Ampache instance remote catalog](AmpacheCatalog)
  * [Get song lyrics from ChartLyrics and LyricsWiki](Lyrics)
  * [Import metadata from MusicBrainz](MusicBrainz)
  * [Get similar artists/biography/pictures asynchonously from Last.FM](Last.FM)
  * [Transcoding](Transcode) (Live transcoding fully configurable using ffmpeg, avconv, neatokeen or any other command)
  * ...

## Ampache-doped is not...

  * an universal player. Ampache doesn't use codecs. It simply streams the music to your player. If set up properly, it can convert music on the fly in case you use a player that doesn't read a specific format.  For instance, if your player doesn't support FLAC, Ampache can [Transcode](Transcode) it on the fly to mp3 or any other format.
