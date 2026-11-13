# Upstream SearXNG with this extension's settings baked in, published as one
# pinned image every deploy shape pulls.
FROM searxng/searxng:2026.11.13-219b63b20@sha256:048e613ce4a7ddc35dfb05a0b8ede795a054187b3c3b89518adc37d5e03a8297

COPY settings.yml /etc/searxng/settings.yml
ENV SEARXNG_SETTINGS_PATH=/etc/searxng/settings.yml
