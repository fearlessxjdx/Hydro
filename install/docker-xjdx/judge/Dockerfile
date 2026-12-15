
FROM node:24

# go-judge CPU 架构，保持与官方一致
ARG GO_JUDGE_ARCH=amd64v3

COPY ./entrypoint.sh /root/entrypoint.sh

# 安装评测所需编译器及工具
RUN apt-get -qq update && \
    apt-get install -y \
        gcc \
        python3 \
        g++ \
        jq \
        wget && \
    chmod +x /root/entrypoint.sh && \
    ln -s /usr/local/bin/node /usr/bin/node && \
    rm -rf /var/lib/apt/lists/*

# 安装 HydroJudge，并自动下载 go-judge 最新正式版
RUN set -eux; \
    yarn global add pm2 @hydrooj/hydrojudge; \
    wget -qO /tmp/go-judge-release.json \
        https://api.github.com/repos/criyle/go-judge/releases/latest; \
    GO_JUDGE_TAG="$(jq -er '.tag_name' /tmp/go-judge-release.json)"; \
    GO_JUDGE_VERSION="${GO_JUDGE_TAG#v}"; \
    GO_JUDGE_ASSET="go-judge_${GO_JUDGE_VERSION}_linux_${GO_JUDGE_ARCH}"; \
    GO_JUDGE_URL="$(jq -er \
        --arg asset "$GO_JUDGE_ASSET" \
        '.assets[] | select(.name == $asset) | .browser_download_url' \
        /tmp/go-judge-release.json)"; \
    echo "Downloading go-judge ${GO_JUDGE_TAG}"; \
    wget --tries=3 --timeout=30 -q \
        "$GO_JUDGE_URL" \
        -O /usr/bin/sandbox; \
    chmod +x /usr/bin/sandbox; \
    rm -f /tmp/go-judge-release.json

ENTRYPOINT ["/root/entrypoint.sh"]
