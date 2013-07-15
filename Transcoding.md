### Overview
Transcoding is used to convert between file types for streaming. This can be useful to re-encode file types that don't stream very well, to reduce bitrate ("downsampling") or when your player doesn't support some file types.

Basic transcoding setup is done in `ampache.cfg.php`, but user preferences can affect when it is applied. The transcode settings in the config file are merely examples, not recommended defaults, and blindly uncommenting them is unlikely to work.

To be clear, any programs referenced in your transcode commands must be 
* installed
* In PHP's search path (or referenced by their full path)
* executable by PHP

### Input formats

TYPE is the extension. 'allowed' certifies that transcoding works properly for this input format. 'required' further forbids the direct streaming of a format (e.g. if you store everything in FLAC, but don't want to ever stream that.)  There are no defaults.

    transcode_TYPE     = {allowed|required|false}

    transcode_m4a      = allowed
    transcode_flac     = required
    transcode_mp3      = allowed

### Default output formats

Ampache allows clients to request any output format, but when transcoding is needed and no format is specified it will choose the output format based on these values. You can set a default for all input types and override it for specific source formats.

    encode_target = mp3
    encode_target_flac = ogg

### Commands and arguments

Substitutions will be made as follows:
    %FILE% => filename
    %SAMPLE% => target sample rate

You can do fancy things like VBR, but consider whether the consequences are acceptable in your environment.

`transcode_cmd` should be a single command that supports multiple file types, such as `ffmpeg` or `avconv`. It's still possible to make a configuration that's equivalent to the old recommended setup, but if you find that necessary you should be clever enough to figure out how on your own.

    transcode_cmd = "ffmpeg -i %FILE%"
    transcode_cmd = "avconv -i %FILE%"
    transocde_cmd = "/usr/bin/neatokeen %FILE%"

It shouldn't be necessary in most cases, but you can override the transcode command for specific source formats.  It still needs to accept the encoding arguments, so the easiest approach is to use your normal command as a clearing-house via a pipe.

    transcode_cmd_mid = "timidity -Or -o – %FILE% | ffmpeg -f s16le -i pipe:0"

For each output format, you should provide the necessary arguments for your `transcode_cmd`. 

    encode_args_mp3 = "-vn -b:a %SAMPLE%K -c:a libmp3lame -f mp3 pipe:1"
    encode_args_ogg = "-vn -b:a %SAMPLE%K -c:a libvorbis -f ogg pipe:1"
