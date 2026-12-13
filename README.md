# TOR AI Node

Public download host for the **OneNess TOR AI Node** installer.

The installer is about 118 MB, which is above GitHub's 100 MB limit for a blob
in git, so it is published as a release asset and never committed. The app
serves it through `GET /api/download/tor-ai-node`, which answers with a 307 to
the asset below when no copy exists in its own `promo/` folder.

## Download

https://github.com/onenesstechnologies/tor-ai-node/releases/latest/download/OpenSource-TOR-AI-Node.zip
