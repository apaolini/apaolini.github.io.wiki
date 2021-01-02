# Misc

## Multimedia

### Strip DRM from Google mp3

#### From all files

	cd "/Users/ap/Music/iTunes/iTunes Media/Music"
	LC_ALL='' eyeD3 --remove-frame PRIV ./

#### From selected files

	LC_ALL='' eyeD3 --remove-frame PRIV myfile.mp3

### Convert audio format with ffmpeg

	# wav to mp3
	ffmpeg -i audio.wav -acodec libmp3lame audio.mp3
	# mp3 to ogg
	ffmpeg -i audio.mp3  -acodec libvorbis audio.ogg

## Linux loop filesystem

### Open "old" cryptoloop AES

    # Use
    modprobe dm-crypt
    cryptsetup open -c aes --key-size=256 --type=plain myfile.cryptoloop secret
    mount /dev/mapper/secret /mnt
    # Remove
    umount /mnt
    cryptsetup close secret
    
