# Image dérivée temporaire (ADR 0014) : postgres officielle sans gosu (binaire Go vulnérable). Retour à l'amont dès qu'il est vert.
FROM postgres:19.0-alpine@sha256:cac45fb483caee3668946088a1c0532db89d5285c28dbfeac889b4068296e06f
RUN rm /usr/local/bin/gosu /usr/local/bin/su-exec
USER postgres
