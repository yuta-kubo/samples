# AWS EC2 + VSCode Remote開発環境 (SSM経由)

## 構成全体像

```
[Windows ローカル]                [AWS]
┌─────────────────┐              ┌──────────────────────┐
│ VSCode          │              │  EC2 Instance        │
│ Remote-SSH拡張  │──SSMトンネル─▶│  VSCode Server       │
│                 │              │  (自動インストール)   │
│ AWS CLI         │              │                      │
│ SSM Plugin      │              │  IAM Role            │
└─────────────────┘              │  (SSM権限)           │
                                 └──────────────────────┘
                                          │
                                 ┌────────▼─────────┐
                                 │ SSM Session Mgr  │
                                 │ (ポート22不要！) │
                                 └──────────────────┘
```

> ✅ セキュリティグループにSSH(22番)ポートを開ける必要なし
> ✅ EC2のパブリックIPも不要（NATまたはSSMエンドポイントがあれば）

---

## 前提条件

| 項目 | 内容 |
|---|---|
| OS | Windows 10/11 |
| AWSアカウント | IAM権限あり |
| EC2 AMI | Amazon Linux 2023 / Ubuntu 22.04 |

---

## STEP 1: IAM ロールの作成（EC2用）

AWSコンソール → IAM → ロール → ロール作成

```
信頼されたエンティティ: EC2
ポリシー: AmazonSSMManagedInstanceCore ✅
ロール名: ec2-ssm-role（任意）
```

---

## STEP 2: EC2 インスタンス起動

| 設定項目 | 推奨値 |
|---|---|
| AMI | Amazon Linux 2023 |
| インスタンスタイプ | t3.medium 以上（開発用） |
| キーペア | 新規作成 & `.pem`ダウンロード |
| ネットワーク | パブリックサブネット（または NATあり） |
| **セキュリティグループ** | **インバウンドルール: 不要** |
| IAMインスタンスプロファイル | `ec2-ssm-role` を選択 |

> ⚠️ セキュリティグループのインバウンドSSH(22番)は**不要**。これがSSMの大きなメリット。

---

## STEP 3: ローカルWindows環境の準備

### 3-1. AWS CLI v2 インストール

```powershell
# インストーラーをダウンロード後、実行
# https://aws.amazon.com/jp/cli/

# インストール確認
aws --version
# aws-cli/2.x.x ...
```

### 3-2. AWS 認証情報の設定

```powershell
aws configure
# AWS Access Key ID: AKIA...
# AWS Secret Access Key: xxxx...
# Default region name: ap-northeast-1
# Default output format: json
```

### 3-3. Session Manager Plugin インストール

```powershell
# 以下URLからダウンロードしてインストール
# https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html

# インストール確認
session-manager-plugin
# The Session Manager plugin was installed successfully.
```

### 3-4. OpenSSH 確認（Windows標準搭載）

```powershell
ssh -V
# OpenSSH_for_Windows_8.x ...
```

---

## STEP 4: SSH設定（SSMプロキシ経由）

`C:\Users\<ユーザー名>\.ssh\config` を作成・編集

```ssh-config
# SSM経由でEC2に接続する設定
Host dev-ec2
    HostName i-xxxxxxxxxxxxxxxxx        # EC2のインスタンスID
    User ec2-user                        # Amazon Linux2023の場合
    # User ubuntu                        # Ubuntuの場合
    IdentityFile C:\Users\username\.ssh\your-key.pem
    ProxyCommand C:\Windows\System32\cmd.exe /c aws ssm start-session --target %h --document-name AWS-StartSSHSession --parameters portNumber=%p
```

> ⚠️ Windowsの場合は `ProxyCommand` に `cmd.exe` を明示するのがポイント

---

## STEP 5: SSM接続の事前確認

```powershell
# まずSSMでセッション確立できるか確認
aws ssm start-session --target i-xxxxxxxxxxxxxxxxx

# 成功すれば EC2のシェルが開く
# sh-5.2$ ← これが表示されればOK
```

---

## STEP 6: SSH接続テスト

```powershell
# .pemファイルのパーミッション修正（Windowsの場合）
icacls "C:\Users\username\.ssh\your-key.pem" /inheritance:r /grant:r "%username%:R"

# SSH接続テスト
ssh dev-ec2

# 初回は fingerprint確認
# Are you sure you want to continue connecting (yes/no)? yes
```

---

## STEP 7: VSCode の設定

### 7-1. 拡張機能のインストール

```
拡張機能 (Ctrl+Shift+X) で以下を検索・インストール:

✅ Remote - SSH  (ms-vscode-remote.remote-ssh)
```

### 7-2. EC2へ接続

```
F1 キー → "Remote-SSH: Connect to Host..."
→ dev-ec2 を選択
→ Linux を選択（初回のみ）
→ VSCode Serverが自動インストールされる（数分待つ）
→ 接続完了！
```

> 🎉 VSCodeのウィンドウ左下に `SSH: dev-ec2` と表示されれば成功

---

## 最終的なフォルダ/ファイル構成

```
C:\Users\username\
├── .ssh\
│   ├── config          ← SSM ProxyCommand設定
│   └── your-key.pem    ← EC2キーペア
└── AppData\
    └── Local\
        └── Programs\
            └── (AWS CLI, SSM Plugin)
```

---

## トラブルシューティング

| 症状 | 原因・対処 |
|---|---|
| SSM接続できない | EC2のIAMロール確認 / SSMエージェント起動確認 |
| `aws ssm` コマンドが見つからない | AWS CLIのPATH設定確認 |
| SSH接続タイムアウト | `.ssh/config` のProxyCommand構文確認 |
| Permission denied (publickey) | `.pem`ファイルのパーミッション / Userが間違っている |
| VSCode Server インストール失敗 | EC2のアウトバウンド通信確認（インターネット疎通） |

---

## まとめ

```
メリット
  ✅ セキュリティグループにSSHポート不要
  ✅ パブリックIPなしでも接続可能（NATあれば）
  ✅ IAMで接続権限を細かく制御できる
  ✅ VSCode Serverは自動インストール（手動設定不要）
  ✅ 接続ログがCloudTrailに残る（監査対応）
```

何か詰まったところがあれば、エラーメッセージと一緒に教えて。