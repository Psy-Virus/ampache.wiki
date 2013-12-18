## Ampache-doped...

  * is a fork from Ampache which is not maintained anymore (or at least not as it's supposed to be).
  * has been started by Afterster and SUTJael in order to rewrite/update all things missing/broken in Ampache.
  * is built for community: always opened to discussion / features proposal. Don't hesitate to help us.
  * uses only PHP/CSS.
  * a solution for accessing your music/video clip collection from any device.

## Few functionalities...

  * HTML5 and/or Flash web players (embedded or popup)
  * Subsonic backend (any subsonic client can play Ampache content transparently)
  * Plex backend (works only with servers without MyPlex authentication)
  * [Localplay](Localplay) [MPD](MPD), Stream, Democratic
  * 

  * a back-end for supplying the player of your choice (with http streaming support) with all of your music.
  * both a front-end and back-end for various [Localplay](Localplay) options meaning you can use Ampache to control [MPD](MPD) as well as supply [MPD](MPD) with the music it is to play.

## Ampache isn't...

  * a media converter. Ampache is designed to keep your media accessible to play anywhere, it doesn't provide options to convert between formats unless [transcoding](Transcoding) is required to play in your player of choice.
  * a universal player. Ampache doesn't use codecs. It simply streams the music to your player. If set up properly, it can convert music on the fly in case you use a player that doesn't read a specific format.  For instance, if your player doesn't support FLAC, Ampache can [transcode](Transcoding) it on the fly to mp3 or any other format.
