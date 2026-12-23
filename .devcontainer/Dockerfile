FROM temporalio/gitpod-edu:1.4

# Pin the Temporal CLI (bundles Server 1.33.0 and UI 2.61.0)
ARG TEMPORAL_CLI_VERSION=1.11.0

# The base image installs temporal via Homebrew, which isn't on the build-time PATH; replace that binary in place
RUN set -eux; \
    case "$(uname -m)" in \
      x86_64) arch=amd64 ;; \
      aarch64|arm64) arch=arm64 ;; \
      *) echo "Unsupported architecture: $(uname -m)" >&2; exit 1 ;; \
    esac; \
    dest=/home/linuxbrew/.linuxbrew/bin; \
    curl -fsSL "https://github.com/temporalio/cli/releases/download/v${TEMPORAL_CLI_VERSION}/temporal_cli_${TEMPORAL_CLI_VERSION}_linux_${arch}.tar.gz" \
      | tar -xz -C /tmp temporal; \
    rm -f "${dest}/temporal"; \
    install -m 0755 /tmp/temporal "${dest}/temporal"; \
    rm -f /tmp/temporal; \
    "${dest}/temporal" -v
