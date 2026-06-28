# Go variant — adapted from the codegen skill (skill ships no native Go template).
# Hardcoded: owner=dpaia, repo=terraform, go version=1.14, project_root=/app.
# Only Jinja2 variable is {{ instance.base_commit }} (changes per datapoint).
FROM golang:1.14

ENV DEBIAN_FRONTEND=noninteractive

# EOL Debian (buster): repos moved to archive.debian.org.
RUN sed -i "s|deb.debian.org|archive.debian.org|g; s|security.debian.org|archive.debian.org|g; /buster-updates/d" /etc/apt/sources.list && \
    apt-get -o Acquire::Check-Valid-Until=false update && \
    apt-get install -y build-essential git curl wget python3 && \
    rm -rf /var/lib/apt/lists/*

# Test runner that emits JUnit XML (consumed by ee_bench_parser_junit.py)
# Go too old to `go install` gotestsum; fetch a prebuilt binary (arch-aware).
RUN ARCH=$(dpkg --print-architecture) && \
    curl -sSL https://github.com/gotestyourself/gotestsum/releases/download/v1.11.0/gotestsum_1.11.0_linux_${ARCH}.tar.gz | tar -xz -C /usr/local/bin gotestsum

WORKDIR /app
RUN git init && \
    git remote add origin https://github.com/dpaia/terraform.git && \
    git fetch origin --depth 1 {{ instance.base_commit }} && \
    git reset --hard FETCH_HEAD

# Pre-fetch/cache module dependencies
RUN go mod download

LABEL ee-bench.type="codegen"
LABEL ee-bench.version="1.0"
RUN rm -rf /app/.ee-bench/ 2>/dev/null || true
