## Use Case

You have video served via HTTP Live Streaming (HLS) rather than as a single progressive-download file, and you 
want to reference that stream in a IIIF Manifest while also letting a user switch playback to a specific quality.

## Implementation Notes

Streaming media servers often deliver video and audio using HLS. HLS splits the source 
media into short segments and describes them in playlist files (`.m3u8`). A multivariant playlist can in
turn list several bitrate and resolution renditions of the same content. This allows an HLS-capable viewer to switch between 
them automatically as network conditions change, while the individual rendition playlists can also be served and linked
to on their own.

To reference HLS content in a Manifest, the body of the painting Annotation is a `Choice`. A `Choice` offers several 
alternative resources for the same content: a viewer presents one of them at a time and can let the user switch between 
them. Here, each item in the `Choice`'s `items` list is one HLS playlist as an `.m3u8` file. Each option has a `type` of "Video" and a `label` identifying the quality 
of the rendition (e.g., "auto", "high", "medium", "low").

The order of the items matters. A viewer treats the first item in a `Choice` as the default, so the "auto" option is 
listed first. It points at the multivariant playlist, so playback that starts without any action from the user gets 
adaptive bitrate switching handled by the viewer's own HLS engine, which picks the quality best suited to the user's 
network conditions. The remaining options are included to give the user a manual choice of which version to play. Each 
points at a single-rendition playlist, and selecting one locks playback to that quality rather than letting the viewer 
renegotiate mid-stream.

The Manifest does not need to, and should not, expose the individual HLS media segments.

Each item in the `Choice` must carry its own `format` of "application/vnd.apple.mpegurl" so that a viewer knows to hand 
that option to an HLS engine. See [Serving HLS Video Files][0257-4] for the valid HLS media types and why viewers should 
not rely on file extensions or server headers. Multivariant and single-rendition playlists share the same media type, so 
`format` alone does not tell a viewer which option is adaptive. The `label` is what tells a user that "auto" will switch 
between renditions while the others stay at a fixed quality.

Every playlist referenced from a `Choice` option, and every media segment referenced by each of those, must be reachable 
by the viewer. Because HLS engines in browser-based viewers fetch playlists and segments themselves via JavaScript, cross-origin 
requests (CORS) must be enabled on all of these resources, not only on the one initially requested. A Manifest that 
resolves correctly can still fail to play if CORS is misconfigured on any playlist or segment.

Even though the video itself is delivered in segments, an associated caption or subtitle file does not need to be 
segmented to match. To make captions or subtitles available through the Manifest, reference a single WebVTT resource via
a `supplementing` Annotation on the Canvas, as in [Using Caption Files with Video Content][0219-4]. In IIIF Presentation
API 4, that Annotation should also carry a `provides` property (for example `["subtitles"]` or `["closedCaptions"]`) 
indicating the accessibility feature the WebVTT file supplies.

## Restrictions

Not all browsers support HLS natively. Viewers running in those browsers need a JavaScript-based HLS engine. A viewer 
with no HLS support will be unable to play any of the options even though the Manifest itself is valid.

## Example

This example uses the *Lunchroom Manners* excerpt from Indiana University, also used as a progressive MP4 in 
[Simplest Manifest - Video][0003-4], here instead served as HLS. The `Choice` offers the adaptive multivariant playlist ("auto") 
alongside three fixed-bitrate renditions: high (1,200 kbps), medium (800 kbps), and low (400 kbps).

{% include manifest_links.html manifest="v4/manifest.json" version="4" %}

{% include jsonviewer.html src="v4/manifest.json" %}

## Related Recipes

* [Serving HLS Video Files][0257-4]
* [Multiple Choice of Audio Formats in a Single View (Canvas)][0434]
* [Using Caption Files with Video Content][0219-4]
* [Transcripts, Captions, and Subtitles - General Considerations][0231]
* [Simplest Manifest - Video][0003-4]

{% include acronyms.md %}
{% include links.md %}
