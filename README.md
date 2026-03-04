# プロジェクト名 (Developer Tools)

本プロジェクトでは、開発環境の差異をなくすため「**Dev Container**」を利用したコンテナリモート開発を採用しています。Docker Desktop（有償化の可能性あり）を回避し、完全無償で利用できる **WSL2 上への Docker Engine 直接インストール** の方法で環境を構築します。

以下の手順に沿って、各メンバーのローカルPCに環境を構築してください。

---

## 1. WSL2 (Ubuntu) のインストール

Windows端末にWSL2がインストールされていない場合、PowerShellを管理者権限で開き、以下のコマンドを実行してPCを再起動してください。
```powershell
wsl --install
```
※ デフォルトでUbuntuがインストールされます。

---

## 2. WSL2 内への Docker Engine インストール (Docker Desktop代替)

Docker Desktopを使用せず、WSL（Ubuntu）の中に直接オープンソース版のDocker Engineをインストールします。

1. **WSL（Ubuntu）のターミナルを起動**します。（スタートメニューから「Ubuntu」を開く）
2. 以下のコマンドを順に実行し、Docker Engineをインストールします。

```bash
# パッケージ一覧の更新と前提パッケージのインストール
sudo apt-get update
sudo apt-get install -y ca-certificates curl

# Dockerの公式GPGキーを追加
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Dockerリポジトリの設定
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Docker Engineのインストール
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

3. **sudo なしで docker コマンドを実行するための設定（必須）**
```bash
sudo usermod -aG docker $USER
```
> ※ 設定を反映させるため、**ここで一度Ubuntuのターミナルを閉じ、再度開き直してください**。

4. **Dockerデーモンの起動**
WSL上でDockerサービスを起動します。
```bash
sudo service docker start
```
> ※ PCを再起動するたびにこのコマンドでDockerを起動する必要があります。

---

## 3. Visual Studio Code の準備

1. Windows側へ [VSCode公式サイト](https://code.visualstudio.com/) からVSCodeをインストールします。
2. VSCodeを開き、左側の拡張機能アイコンから以下をインストールします。
   - **Dev Containers** (拡張機能ID: `ms-vscode-remote.remote-containers`)
   - **WSL** (拡張機能ID: `ms-vscode-remote.remote-wsl`)

---

## 4. プロジェクトの準備と起動（VSCode + Dev Container）

> **【重要】**
> 必ずWindowsのファイルシステム（`C:\Users\...`）ではなく、**WSL側のLinuxファイルシステム（`~` など）**にソースコードを配置してください。

1. WSL（Ubuntu）のターミナルを開き、リポジトリを `clone` します。
```bash
# 作業用ディレクトリを作成しcloneする例
mkdir -p ~/projects
cd ~/projects

# TODO: 本プロジェクトのGitリポジトリURLを指定
git clone <本プロジェクトのGitリポジトリURL>

# クローンしたディレクトリに移動
cd <プロジェクト名>
```

**【参考: クローン後のディレクトリ構造イメージ】**
WSL内で正しくクローンが行われると、以下のような構成になります。
```text
/home/<あなたのユーザー名>/projects/<プロジェクト名>/
 ├── .devcontainer/         # ★VSCodeがこのフォルダを検知してコンテナ化します
 │   ├── devcontainer.json  # VSCode用コンテナ設定
 │   ├── docker-compose.yml # コンテナ連携設定
 │   └── Dockerfile         # Java本体の定義
 ├── src/                   # 実際のソースコード
 └── README.md              # この手順書
```

2. 同じくWSLのターミナル上で、対象ディレクトリからVSCodeを起動します。
```bash
code .
```

3. **【重要: 確実にWSL内で開くための確認】**
   VSCodeが開いたら、画面の左下隅にある青色（または緑色）のアイコン領域に **`WSL: Ubuntu`** のように表示されていることを確認してください。
   もし表示されていない場合やWindowsのアラートが出た場合は、左下のアイコン `><` をクリックし、「**WSL 経由でフォルダーを開く... (Open Folder in WSL...)**」を選択して、`/home/<ユーザー名>/projects/<プロジェクト名>` を開き直してください。

4. **Dev Container の起動**
   正しいパスで開くと、VSCodeの右下に進捗やポップアップが表示されます。「フォルダに Dev Container 設定ファイルが含まれています…」という案内が出たら、**[コンテナで再度開く] (Reopen in Container)** をクリックします。
   > **手動で開く場合**: ポップアップが出ない場合は、VSCode左下隅にある緑色のアイコン `><` をクリック（または `F1` キーでコマンドパレットを開く）し、「**Dev Containers: コンテナーで再度開く (Reopen in Container)**」を選択します。

   *> ※ 注意: ここでエラーが出る場合は、WSL上でDockerが起動していない可能性があります。WSLターミナルで `sudo service docker start` を実行してから再試行してください。*

5. 初回はイメージのビルドとDocker Composeの起動が行われ、数分で開発環境が立ち上がります。画面右下の「Starting Dev Container (show log)」から進捗ログが確認できます。

6. 起動が完了したら、VSCodeのターミナルウィンドウ（`Ctrl+Shift+\`` またはメニュー `ターミナル > 新しいターミナル`）を開きます。
   プロンプトが `vscode@...` になっており、以下のコマンドでJavaのバージョンが表示されればコンテナへの接続は成功です。
```bash
java -version
```

---

## 5. 補足事項（Tips）

### WSLマシンのメモリリソース制限
Java開発はメモリを消費するため、必要に応じてWindows側に上限設定ファイルを作成することを推奨します。ホストの枯渇を防ぎます。
1. Windows側の `C:\Users\<（あなたのWindowsユーザー名）>\.wslconfig` ファイルを作成（または編集）
2. 以下を追記してWSL側を再起動 (`wsl --shutdown`)
   ```ini
   [wsl2]
   memory=8GB # またはマシンスペックに合わせて 16GB など
   ```
