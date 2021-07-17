### [AES 128 Encryption](https://docs.aws.amazon.com/mediaconvert/latest/ug/using-encryption.html)

AES encryption of HLS streams serves the purpose of in rest and in transit protection.

The basic steps are:
#### At rest
* Generate key file to encrypt streams with
* Configure encryption key with the encoder
* Each chunk of the HLS stream is encrypted with the key for storage

#### In transit
* In transit the encrypted chunks are transmitted
* The client receives the encrypted chunks and consumes them after decrypting

### [AES encryption on AWS MediaConvert](https://foliovision.com/player/securing-your-video/mediaconvert-encrypted-hls-guide)

### Key Security
The linchpin in this process is ensuring security of the encryption key.

By default, HLS playlist [holds a reference](https://github.com/Native-Health/hls-playground/blob/main/media/summit/720p.m3u8#L6) to the encryption key.
TLS provides a layer of security, but it can be compromised via [MITM](https://mitmproxy.org/) attacks.

#### Solutions
* **[SSL pinning](https://zhangqichuan.medium.com/explain-ssl-pinning-with-simple-codes-eaee95b70507)**
  * Will require client side modifications
  * Will improve overall security of client-server interactions

* Separate key from stream manifest
  * Will require client side modification, specifically to the player
  * Will need to implement secure storage and transport of key

Ideally a combination of both will give a very high confidence security.

#### Caveats
* AES decryption would run on software on the client, I suspect battery life will take a hit, probably a minor percentage
* A proper hardware DRM implementation like [Widevine L1](https://www.xda-developers.com/check-widevine-drm-status-android/)/Fariplay would prove to be most efficient