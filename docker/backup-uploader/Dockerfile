FROM rclone/rclone:1.76.0 as rclone

FROM ubuntu:noble-20261214@sha256:541f4bc68ba6724c7bbf055e3f8e9fd1be134f690a5521a22e7904249ed82f09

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
