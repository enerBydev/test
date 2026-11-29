# Pin the base image (a tag, or better a digest) and every package version.
FROM ubuntu:24.04

# tmux is required: the agent works in a tmux session. Keep it in the image.
RUN apt-get update && apt-get install -y --no-install-recommends tmux && rm -rf /var/lib/apt/lists/*
WORKDIR /app
