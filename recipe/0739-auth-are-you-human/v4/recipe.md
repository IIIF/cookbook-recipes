## Use Case

You would like to put a gate up in front of your content to allow access only to requests made by a person. Though imperfect, an interstitial screen checking for whether the request is from a person can use IIIF Auth 2.0 can achieve this.

## Implementation Notes

[IIIF Authorization Flow 2.0](https://iiif.io/api/auth/2.0/) works like this ([https://iiif.io/api/auth/2.0/#simple-authorization-flow](https://iiif.io/api/auth/2.0/#simple-authorization-flow)):

+ Declaring authorization flow services on the Manifest or info.json cues a viewer that the resource may need authentication
+ Client opens the access service in a new tab
+ Consumer clears (or not) the access service
+ Access service sets a cookie to be used by the Auth token service
+ Consumer is returned to the viewer
+ Client triggered that the access service is completed
+ Client makes a request to the Auth token service
+ Auth token service evaluates cookie (or some other authorizing aspect) and returns an access token
	+ Client may take an action if the Auth token service returns an error
+ Client sends token to probe service
+ Probe service "indicates that the request for the access-controlled resource would succeed"
+ Client renders the resource
+ Alternately, if the probe service does not indicate success
	+ Client renders appropriate resource or error message
+ [optional] Consumer logs out at some point

+ "Authorization flow services are declared in IIIF API resources using the [prezi] service property, "
	+ Probe service on the Manifest (or other IIIF API resource, such as a Collection or Canvas)
		+ For a probe service on a IIIF Image API service, it "must be declared in the Image Information Document (info.json) and may additionally be declared in the Manifest with the image service
	+ Access service in the service property of the probe service
	+ Token and logout services in the service property of the access service
	
From the Auth's Flow Services Section

	Knowledge of the access token is of no value to a malicious client, because (for example) the access cookie (which the client cannot see) is the credential accepted for Content Resources. 

## Restrictions

Auth context must come before Presentation context, auth context is not in the `service`

### Goals Section

+ The spec specifically states "A IIIF client should not accept credentials and authenticate the user itself and should have no access to this information." That is, the viewer is only a conduit. Regardless of how a consumer is validated, the trust relationship is only between the IIIF Auth service and the validator. [Is this true? Seems like what the spec is saying, even though it conceptually needs to trust the validator.]
+ The validation step cannot cause the viewer to lose state.

### Flow Services Section

	Implementations must use HTTP over TLS, commonly known as HTTPS, for all communication.


## Example

This example shows a gate in front of an image used frequently in Cookbook recipes, from the annual conference in Göttingen, Germany, in 2019.

Both people-driven and computationally automated requests are presented with a lower-resolution version of the resource with no gate in front of it. In the manifest is information for viewers to present to consumers directing them to validate as human before presenting them with the full-resolution resource. For a person, actioning the GUI mechanism decided upon by the viewer developer takes them through a validation step. Presuming the step can only be completed by people, on return to the viewer they will be able to see the full-resolution resource. Failing validation step stalls at that step with a rejection message to a consumer that is presumably only computational.

{% include manifest_links.html manifest="v4/manifest.json" version="4" %}

{% include jsonviewer.html src="v4/manifest.json" %}

# Related Recipes

* [Clickthrough Auth interaction pattern][0085-4] for a similar situation requiring ToS acknowledgement without excluding automated interactions

{% include acronyms.md %}
{% include links.md %}
