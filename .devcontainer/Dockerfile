# MCR (Microsoft Container Registry) の公式Java開発用イメージを利用
# VARIANTのデフォルトは "21" (devcontainer.json 側で変更可能)
ARG VARIANT="21"
FROM mcr.microsoft.com/devcontainers/java:1-${VARIANT}-bullseye

# [任意] プロジェクトで利用するパッケージなどを事前インストールしたい場合はここに追記します。
# デフォルトで Maven などのビルドツールはSDKMAN経由で利用可能です。
# 例: RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
#     && apt-get -y install --no-install-recommends postgresql-client

# [任意] Javaのグローバルなプロパティや各種ラッパーツールを入れたい場合は追記します。
# ユーザーは "vscode" で実行されるため、通常はパーミッションの対応が必要です。
USER vscode

# 必要に応じたプロファイル読み込み（エイリアスの追記など）
# RUN echo 'alias ll="ls -alF"' >> /home/vscode/.bashrc
