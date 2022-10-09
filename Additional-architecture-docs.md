The main documentation about `web` can be found in the readme.

This wiki contains additional architecture documentation.

## How the Readup extension communicates with the client & server

### Old reference model of ~June 2021

This diagram shows how the standalone reader extension version of around June 2021 used to communicate with the Readup API and Readup client through its own event page, under the deprecated manifest v2 model.

We changed this model around July 2021 when the Readup web app was stripped down and combined with a thinner extension that only activated the Readup app (the current version in September 2022). Now we're re-enabling Readup on the web (see https://github.com/reallyreadit/web/issues/50), under a new manifest v3 extension model.

![Communication diagram between extensions client (manifest v2)](https://user-images.githubusercontent.com/11543641/194745607-1810b7a1-d68d-4c7c-b376-afc994ffc23b.svg)
[✍️ Source Google Drawings link](https://docs.google.com/drawings/d/1fz1z0m5Bx1Kf23jzP_B5OXVC2UC9Cze3jag_Hbo_wU4/edit)

### New manifest v3 model

The following is the communication model we aim to implement in October 2022:

![Communication diagram between extensions   client (manifest v3)](https://user-images.githubusercontent.com/11543641/194746750-a3851128-45c8-4d74-857b-2845827d0c9b.svg)
[✍️ Source Google Drawings link](https://docs.google.com/drawings/d/1lgeQsqB4mLbBhOwIia7xBK0fvZp9poWK0b9v-Wc3QRE/edit)

The aim is to:
- Use an [Extension page](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/user_interface/Extension_pages) analogously to the WebView used in the iOS/macOS app and desktop apps. These pages/views don't request article content themselves, but they display the article content in the Reader.
- Modify the extension service worker/event page to take over the controller role that the framework Electron/NodeJS and Swift code already has in the desktop/iOS/macOS app. This controller requests the article HTML on behalf of the user without web fetch/CORS limitations, and then loads it into a WebView (soon: extension page). [Example code section](https://github.com/reallyreadit/desktop/blob/be381568bfe42f2be0de0eeb6962e1a80f879f55/src/articleViewController.ts#L458-L482).

We still need to create an Event Page next because [Firefox will only support manifest v3 Service Workers some time later](https://blog.mozilla.org/addons/2022/05/18/manifest-v3-in-firefox-recap-next-steps/)