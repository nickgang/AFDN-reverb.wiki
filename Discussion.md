## Normalization of W Channel

## Spherical Harmonic Rotation

## Ambisonic to Binaural Decoding

The original test file was generated with a mono source file encoded into 3rd order Ambisonic channels and then passed to our AFDN algorithm for processing.  The final resulting 16 channels were then decoded to an 18 channel virtual spherical speaker array using an energy preserving in phase max_re decoder via the spat.decoder~ max object.  This virtual speaker array was then rendered into binaural using KEMAR HRTFs.  The final binaural demo file is an A/B playback comparison between our full algorithm (A) and a naive technique in which the mono signal is processed by an identical FDN prior to being encoded into Ambisonics (B).