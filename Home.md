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

