FROM rclone/rclone:1.76.0 as rclone

FROM ubuntu:noble-20261110@sha256:73b999393d07f2bf65a40373778a44dc9a6d54ad7718d29247d8ff9413c4d6a8

ARG UNAME=hedera
ARG UID=2000
ARG GID=2000
RUN groupadd -g $GID -o $UNAME
RUN useradd -m -u $UID -g $GID -o -s /bin/bash $UNAME

COPY --from=rclone /usr/local/bin/rclone /bin/rclone

RUN apt-get update && \
  apt-get -y install \
    cron \
    ca-certificates \
    jq

# Create Application Folders
RUN mkdir -p "/app"

COPY cron /etc/cron.d/backup
COPY backup.sh /app/
COPY entrypoint.sh /app/
RUN chmod ugo+x /app/backup.sh /app/entrypoint.sh

COPY rclone.conf /root/.config/rclone/rclone.conf
COPY rclone.conf /home/hedera/.config/rclone/rclone.conf

ENTRYPOINT ["bash", "-c", "./app/entrypoint.sh"]

# Define Application Environment Variables
ENV RCLONE_CONFIG_BACKUPS_TYPE="s3"
ENV RCLONE_CONFIG_BACKUPS_PROVIDER="GCS"
ENV RCLONE_CONFIG_BACKUPS_REGION="us-central1"
ENV RCLONE_CONFIG_BACKUPS_ENDPOINT="https://storage.googleapis.com"
ENV AWS_ACCESS_KEY_ID=""
ENV AWS_SECRET_ACCESS_KEY=""
