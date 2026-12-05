# Upstream SearXNG with this extension's settings baked in, published as one
# pinned image every deploy shape pulls.
FROM searxng/searxng:2026.12.4-e734a72f5@sha256:a20a461d9fc6b6ac3715291d8aa2b180ba0ce479a0663cbe068a5ee95e77f7b9

COPY settings.yml /etc/searxng/settings.yml
ENV SEARXNG_SETTINGS_PATH=/etc/searxng/settings.yml
