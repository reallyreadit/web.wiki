The main documentation about `web` can be found in the readme.

This wiki contains additional architecture documentation.

## How the Readup extension communicates with the client & server

### Old model of ~June 2021

This diagram shows how the standalone reader extension version of around June 2021 used to communicate with the Readup API and Readup client through its own event page, under the deprecated manifest v2 model.

We changed this model around July 2021 when the Readup web app was stripped down and combined with a thinner extension that only activated the Readup app (the current version in October 2022). Now we're re-enabling Readup on the web (see https://github.com/reallyreadit/web/issues/50), under a new manifest v3 extension model.

![Communication diagram between extensions client (manifest v2)](https://user-images.githubusercontent.com/11543641/194745607-1810b7a1-d68d-4c7c-b376-afc994ffc23b.svg)
[✍️ Source Google Drawings link](https://docs.google.com/drawings/d/1fz1z0m5Bx1Kf23jzP_B5OXVC2UC9Cze3jag_Hbo_wU4/edit)