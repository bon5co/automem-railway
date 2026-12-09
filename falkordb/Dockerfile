# FalkorDB packaged for Railway.
#
# Two upstream defaults that matter on a hosted memory service:
#
#  1. The image does not read FALKOR_PASSWORD. It passes REDIS_ARGS through to
#     redis-server verbatim, so a template that generates a password and hands
#     it to the API service still boots a graph database that logs
#       "WARNING: Redis does not require authentication ..."
#     and answers every command from anything that can reach it.
#  2. BROWSER defaults to 1, so a Next.js graph browser runs on :3000 in every
#     container whether or not anybody asked for it.
# Rolling inside the FalkorDB v4 line: upstream publishes no `v4` tag (only exact `v4.x.y` and `latest`, which
# moved to the 6.0 engine on 2026-09-29, and AutoMem documents staying on v4.x, see docs/RAILWAY_DEPLOYMENT.md and its
# docker-compose.yml pin v4.20.7). The scheduled build in .github/workflows/publish.yml resolves the newest stable
# v4.x.y on Docker Hub, passes it as FALKORDB_TAG, and pushes ghcr.io/bon5co/automem-railway-falkordb:v4.
# The default below is the line, not a tag that exists: build through CI, or pass the arg.
ARG FALKORDB_TAG=v4
# upstream: FalkorDB/FalkorDB
FROM falkordb/falkordb:${FALKORDB_TAG}

ENV BROWSER=0

COPY railway-entrypoint.sh /usr/local/bin/railway-entrypoint.sh
RUN chmod +x /usr/local/bin/railway-entrypoint.sh

ENTRYPOINT ["/usr/local/bin/railway-entrypoint.sh"]
CMD []
