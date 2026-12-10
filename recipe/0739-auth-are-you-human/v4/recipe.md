## Use Case

You would like to put a gate up in front of your content to allow access only to requests made by a person. Though imperfect, an interstitial screen checking for whether the request is from a person can use IIIF Auth 2.0 can achieve this.

## Implementation Notes

Similar to Cloudflare or Anubis

Uses [IIIF Authorization Flow 2.0](https://iiif.io/api/auth/2.0/)

## Example

This example shows a gate in front of an image used frequently in Cookbook recipes, from the annual conference in Göttingen, Germany, in 2019.

Both people-driven and computationally automated requests encounter [the auth mechanism] that must be acknowledged to proceed. Clearing [the mechanism] allows access to the resource. Failing [the mechanism] stalls the request with a rejection message.

{% include manifest_links.html manifest="v4/manifest.json" version="4" %}

{% include jsonviewer.html src="v4/manifest.json" %}

# Related Recipes

* [Clickthrough Auth interaction pattern][0085-4] for a similar situation requiring ToS acknowledgement without excluding automated interactions

{% include acronyms.md %}
{% include links.md %}
