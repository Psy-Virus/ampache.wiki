### What happened to the website?

It was decided to migrate from the previous combination of services (tracker, wiki, etc.) hosted on a colocated server and Gitorious to GitHub. GitHub is shiny and offers most of the features we need, while requiring less administrative work.

### What about Gitorious, now?

The repositories on Gitorious are deprecated, and all development has moved to GitHub. While, all other things being equal, we would prefer the completely open-source Gitorious to the mostly closed-source GitHub, all other things are not equal. GitHub offers the features we need and isn't plagued with the performance issues we've encountered on Gitorious.

### I'm getting errors about memory limits being reached?

The most common cause of memory issues is a file (or files) with corrupt or malformed tags.  Enable logging to find the file causing the issue.

### I'm getting errors about execution time-outs?

Although Ampache uses `set_time_limit(0)` to attempt to override the PHP execution time limits during long-running processes such as cataloging and streaming, some PHP configurations do not allow runtime overrides. If possible you should update your PHP configuration and increase the global limits or enable run-time overrides. Don't panic if Ampache halts in the middle of a catalog action. You do not need to delete the catalog and start over, simply run the same process again and Ampache will pick up where it left off.

### Albums with the same title are being displayed as a single album?

This is a known limitation; the alternative is for Various Artist albums to display as multiple albums, which is unacceptable.  If your files are tagged with the correct year this will help cut down on the frequency of occurrence, but not 100%.  There is no way for Ampache to programmatically determine from the standard raw metadata whether "John Farnham, Greatest Hits, 1987" and "Richard Marx, Greatest Hits, 1987" are genuinely supposed to be separate albums or not, since ID3 (for instance) doesn't encode a concept of "Album Artist" which we could key on. Even if it did, it still wouldn't be 100%; I have seen cases where an album and an EP by the same title were released in the same year by the same artist.

All supported versions now have an additional constraint based on unique IDs from MusicBrainz metadata that will split them correctly if the albums were tagged using a tagger that writes the MBIDs to the file (such as [Picard[(http://musicbrainz.org/doc/PicardTagger|Picard)).

### Is there any way to browse songs based on the underlying directory structure?

No. However, with the filename metadata source you can use the directory and filename structure as the authoritative metadata that's imported into Ampache's database, then browse it using the normal methods.

### I lost my admin password?

You can temporarily disable authentication and reset the password. To do this, you should modify two variables in config/ampache.cfg.php:

    use_auth = "false"
    default_auth_level = "admin"

Don't forget to change them back after you've used the admin panel to reset the password!

Another option is to create a new admin account using the [command line tools](CLI)