# ==========================================================
#  SecureCloud - Prowler + AWS CLI Base Image (Stable)
#  Maintained by: lokeshtk / SecureCloud_PWN
# ==========================================================

FROM python:3.12.11-slim-bookworm AS build

LABEL maintainer="SecureCloud <SecureCloud_PWN>"
LABEL org.opencontainers.image.source="https://github.com/thaadur/prowler"
LABEL description="SecureCloud Base Image with AWS CLI and Prowler"

ARG GIT_USER=thaadur
ARG GIT_TOKEN

# ----------------------------------------------------------
# Install base dependencies
# ----------------------------------------------------------
RUN apt-get update && apt-get install -y --no-install-recommends \
    wget curl unzip gnupg ca-certificates jq git && \
    rm -rf /var/lib/apt/lists/*

# ----------------------------------------------------------
# Install AWS CLI v2
# ----------------------------------------------------------
RUN curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "/tmp/awscliv2.zip" && \
    unzip /tmp/awscliv2.zip -d /tmp && \
    /tmp/aws/install && \
    ln -sf /usr/local/bin/aws /usr/bin/aws && \
    rm -rf /tmp/aws /tmp/awscliv2.zip && \
    aws --version

# ----------------------------------------------------------
# Add prowler user
# ----------------------------------------------------------
RUN addgroup --gid 1000 prowler && \
    adduser --uid 1000 --gid 1000 --disabled-password --gecos "" prowler

# ----------------------------------------------------------
# Clone Prowler from your GitHub repo
# ----------------------------------------------------------
RUN if [ -n "$GIT_TOKEN" ]; then \
      git clone https://${GIT_USER}:${GIT_TOKEN}@github.com/${GIT_USER}/prowler.git /opt/prowler; \
    else \
      git clone https://github.com/${GIT_USER}/prowler.git /opt/prowler; \
    fi

# ----------------------------------------------------------
# Install Poetry + dependencies (as root)
# ----------------------------------------------------------
WORKDIR /opt/prowler
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir poetry colorama boto3 && \
    poetry install --compile && \
    rm -rf ~/.cache/pip

# ----------------------------------------------------------
# Verify AWS CLI + Poetry + Prowler
# ----------------------------------------------------------
RUN echo "🔒 SecureCloud AWS Base Environment Verification:" && \
    aws --version && \
    poetry --version && \
    echo "✅ AWS CLI and Prowler setup complete!"

# ----------------------------------------------------------
# Switch to prowler user
# ----------------------------------------------------------
USER prowler
WORKDIR /home/prowler
ENV HOME=/home/prowler
ENV PATH="/usr/local/bin:/usr/bin:/opt/prowler:${PATH}"

# ----------------------------------------------------------
# Entrypoint
# ----------------------------------------------------------
ENTRYPOINT ["bash", "-c", "echo '🔒 SecureCloud AWS Environment Ready ✅'; poetry run prowler \"$@\"", "--"]
