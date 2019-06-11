# 概要
## タイトル
AWSネットワーク実践入門〜OpenShiftの環境構築を通して学ぶAWSのネットワーク〜

## コンセプト
OKD(OpenShiftのコミュニティー版）の環境構築を進めながらAWSネットワーク関連の理解を深める。

> Red Hat OpenShift is an open source container application platform based on the Kubernetes container orchestrator for enterprise application development and deployment.

## 構築環境

### VPC
インターネットには面しない形で構築する。

AWSのClient VPNを使用して Workspace VM へ接続し、Workspace上で各VMへSSH接続して作業をする想定。

#### サブネット

サブネット間の通信の設定などもするため２つ

### EC2(VM)

- OpenShift Master VM
- OpenShift Node1 VM
- OpenShift Node2 VM
- Workspace

### その他構築・設定するリソース

- Route53
- ネットワークACL
- セキュリティーグループ
- Client VPN
- VPCエンドポイント

など

# 目次

## AWSのネットワーク

- AWSとは
- リージョンとAZ
- VPCの概要説明
- サブネットの概要説明
- ネットワークACLの概要説明
- セキュリティーグループの概要説明
- Route53 の概要説明
- AWSのVPN関連サービス

## 環境構築

### 構築する内容について

- VPCとサブネット、EC2の配置などの構成図
- 構築するアプリケーション（OpenShift）について

#### OpenShiftとは

#### Ansibleとは

### STEP1：VPCの作成〜EC2の作成

#### Client VPNの設定

EC2へSSH接続まで

### STEP2 Route53（AWSのDNSサービス）

Route53に設定したレコード名で名前解決して、Workspace VMからその他各VMへSSH接続するところまで

### STEP3 OpenShiftのインストール

Ansibleのインストールなどなど。必要なスクリプトはGitHub上に用意。

GitHubと通信ができないので、スクリプトをダウンロードしてS3へアップする。VPCにS3とプライベートに通信するためのVPCエンドポイントを作成して、Workspace VMからスクリプトを取得する。

### OpenShiftサンプルアプリケーション構築

せっかくなのでなにかアプリを立ててみる。curlで動作確認程度。

#### サービスブローカーを使ってみる
RDSとの通信経路確保

## 付録（できれば）
### STEP2までの環境構築用Terraformコード用意
