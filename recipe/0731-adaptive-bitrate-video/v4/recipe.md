## Use Case

You have video served via HTTP Live Streaming (HLS) rather than as a single progressive-download file, and you 
want to reference that stream in a IIIF Manifest so that playback quality adapts to the user's network conditions.

## Implementation Notes

Streaming media servers often deliver video and audio using HLS. HLS splits the source 
media into short segments and describes them in playlist files (`.m3u8`). A multivariant playlist can in
turn list several bitrate and resolution renditions of the same content. This allows an HLS-capable viewer to switch between 
them automatically as network conditions change.

To reference an adaptive HLS stream in a Manifest, the body of the painting Annotation is the multivariant playlist itself. 
The body has the `id` of the multivariant `.m3u8` file, a `type` of "Video", and a `format` of 
"application/vnd.apple.mpegurl". The renditions do not need to be listed in the Manifest; the viewer's HLS engine 
discovers them from the multivariant playlist and picks the quality best suited to the user's network conditions.

The Manifest does not need to, and should not, expose the individual HLS media segments.

The `format` tells a viewer to hand the resource to an HLS engine. See [Serving HLS Video Files][0257-4] for the valid 
HLS media types and why viewers should not rely on file extensions or server headers. Multivariant and single-rendition 
playlists share the same media type, so `format` alone does not tell a viewer whether a stream is adaptive.

A viewer may also offer manual quality selection using the renditions listed in the multivariant playlist, without any 
additional information in the Manifest. Publishers who want to list each quality explicitly in the Manifest have the option 
of using a `Choice` as the body of the painting Annotation, with the multivariant playlist listed first as the default 
and each single-rendition playlist as an additional item. See [Multiple Choice of Audio Formats in a Single View (Canvas)][0434] 
for an example of the `Choice` pattern with audio.

The multivariant playlist, every rendition playlist it lists, and every media segment referenced by each of those must be 
reachable by the viewer. Because HLS engines in browser-based viewers fetch playlists and segments themselves via 
JavaScript, cross-origin requests (CORS) must be enabled on all of these resources, not only on the one initially 
requested. A Manifest that resolves correctly can still fail to play if CORS is misconfigured on any playlist or segment.

Even though the video itself is delivered in segments, an associated caption or subtitle file does not need to be 
segmented to match. To make captions or subtitles available through the Manifest, reference a single WebVTT resource via
a `supplementing` Annotation on the Canvas, as in [Using Caption Files with Video Content][0219-4]. In IIIF Presentation
API 4, that Annotation should also carry a `provides` property (for example `["subtitles"]` or `["closedCaptions"]`) 
indicating the accessibility feature the WebVTT file supplies.

## Restrictions

Not all browsers support HLS natively (see [Can I use: HTTP Live Streaming][caniuse-hls] for current support). Viewers 
running in browsers without native support need a JavaScript-based HLS engine. A viewer with no HLS support will be 
unable to play the video even though the Manifest itself is valid.

## Example

This example uses the *Lunchroom Manners* excerpt from Indiana University served as HLS. The multivariant playlist lists 
three renditions that the viewer can switch between: high (1,200 kbps), medium (800 kbps), and low (400 kbps).

{% include manifest_links.html manifest="v4/manifest.json" version="4" %}

{% include jsonviewer.html src="v4/manifest.json" %}

## Related Recipes

* [Serving HLS Video Files][0257-4]
* [Multiple Choice of Audio Formats in a Single View (Canvas)][0434]
* [Using Caption Files with Video Content][0219-4]
* [Transcripts, Captions, and Subtitles - General Considerations][0231]

{% include acronyms.md %}
{% include links.md %}

[caniuse-hls]: https://caniuse.com/http-live-streaming "Can I use: HTTP Live Streaming (HLS)"
