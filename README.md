# Azure AZ-900 学習ガイド

> [!TIP]
> **CBT 模擬試験シミュレーター（GitHub Pages）**: ブラウザからそのまま本試験モード・タイムアタックモード（5分/10分/15分）・学習モードを体験できます。  
> 👉 **[Azure AZ-900 模擬試験 (CBT) を今すぐ受験する](https://jtakasuryuji.github.io/Azure-AZ-900-Study-Guide-JA/)**

このスタディガイドは、**Microsoft Certified: Azure Fundamentals（AZ-900）** 試験に合格するための日本語学習ガイドです。最新の公式試験ガイド（2026年7月20日改訂準拠）に沿って、クラウド基礎・Azure コアサービス・管理とガバナンス、およびサービス名称変更を整理しています。同リポジトリ内の [practice-exam.html](practice-exam.html) をブラウザで開くと、実試験 CBT 風の想定模擬試験を受験できます。

## 目次
1. <a href="#introduction">はじめに (Introduction)</a>
2. <a href="#domain-1-describe-cloud-concepts">分野 1: クラウドの概念 (25–30%)</a>
3. <a href="#domain-2-describe-azure-architecture-and-services">分野 2: Azure のアーキテクチャとサービス (35–40%)</a>
4. <a href="#domain-3-describe-azure-management-and-governance">分野 3: Azure の管理とガバナンス (30–35%)</a>
5. <a href="#service-name-changes-tracking">サービス名称変更トラッキング</a>

## Introduction
- **公式試験ガイド**: <a href="https://learn.microsoft.com/ja-jp/credentials/certifications/resources/study-guides/az-900">Study guide for Exam AZ-900 (Microsoft Learn)</a>
- **試験形式**: 45 分 / 40〜60 問 / 合格スコア **700 / 1,000** / 有効期限なし（Fundamentals 資格）

## Domain 1: Describe Cloud Concepts
- **責任共有モデル**: オンプレミス → IaaS（Azure VM）→ PaaS（App Service / Azure SQL）→ SaaS（Microsoft 365）の順に Microsoft の管理範囲が拡大。顧客は常に**データ・エンドポイント・アカウント/アクセス管理**の責任を負います。
- **クラウドモデル**: パブリッククラウド、プライベートクラウド、ハイブリッドクラウド、マルチクラウド（Azure Arc で統合管理）。
- **消費ベースモデル（OpEx vs CapEx）**: 初期投資（CapEx）を抑え、従量課金（OpEx）で利用。
- **クラウドの利点**: 高可用性、スケーラビリティ（垂直/水平）、信頼性、予測可能性（パフォーマンス/コスト）、セキュリティ、ガバナンス、管理性。

## Domain 2: Describe Azure Architecture and Services
- **物理＆論理階層**: **管理グループ（Management Groups） → サブスクリプション（Subscriptions） → リソースグループ（Resource Groups） → リソース（Resources）**。リージョン、可用性ゾーン（Availability Zones）、リージョンペア、ソブリンリージョン。
- **コンピューティング**:
  - **Azure Virtual Machines (VM)** / **VM Scale Sets** / **Availability Sets**
  - **Azure Virtual Desktop (AVD)**: クラウド仮想デスクトップ
  - **Azure Container Instances (ACI)** / **Azure Kubernetes Service (AKS)** / **Azure Container Apps**
  - **Azure App Service**（Web アプリ PaaS）/ **Azure Functions**（サーバーレス）
- **ネットワーキング**: **Azure Virtual Network (VNet)**、VNet ピアリング、**Azure VPN Gateway**、**Azure ExpressRoute**（専用線）、**Azure DNS**、NSG（ネットワークセキュリティグループ）。
- **ストレージ**: **Azure Storage**（Blob / Files / Queues / Tables / Managed Disks）。冗長性オプション：**LRS**（単一データセンター3コピー）、**ZRS**（3可用性ゾーン）、**GRS**（ペアリージョンへ非同期コピー）、**GZRS**。アクセス層：ホット / クール / コールド / アーカイブ。移行ツール：**AzCopy**、**Azure Storage Explorer**、**Azure File Sync**、**Azure Migrate**、**Azure Data Box**。
- **ID・アクセス・セキュリティ**:
  - **Microsoft Entra ID（旧 Azure Active Directory / Azure AD）**: 認証・SSO・MFA・条件付きアクセス・Microsoft Entra Domain Services。
  - **RBAC（ロールベースのアクセス制御）**、**ゼロトラストモデル**（明示的に検証・最小権限・侵害を前提とする）、**多層防御**。
  - **Microsoft Defender for Cloud**（セキュリティ体制管理 CSPM・脅威保護）。

## Domain 3: Describe Azure Management and Governance
- **コスト管理**: **Azure 料金計算ツール**（事前見積もり）、**TCO 計算ツール**、**Microsoft Cost Management**（コスト分析・予算・アラート）、**タグ（Tags）**によるコスト配賦。
- **ガバナンスとコンプライアンス**: **Microsoft Purview**（データガバナンス・コンプライアンス）、**Azure Policy**（準拠状態の強制・評価）、**リソースロック（CanNotDelete / ReadOnly）**、**Service Trust Portal**。
- **管理とデプロイツール**: Azure Portal、Azure PowerShell、Azure CLI、Azure Cloud Shell、**Azure Arc**（オンプレミス/マルチクラウドの一元管理）、**ARM テンプレート / Bicep**（IaC）。
- **監視ツール**: **Azure Advisor**（コスト・セキュリティ・信頼性・運用・パフォーマンスの推奨事項）、**Azure Service Health**（Azure 障害・計画メンテナンス通知）、**Azure Monitor**（Log Analytics / Azure Monitor アラート / Application Insights）。

## Service Name Changes Tracking
| 旧名称 | 現名称（AZ-900 準拠） | 備考 |
| --- | --- | --- |
| Azure Active Directory (Azure AD) | **Microsoft Entra ID** | ID・アクセス管理サービス |
| Azure Security Center / Azure Defender | **Microsoft Defender for Cloud** | CSPM・クラウドワークロード保護 |
| Azure Sentinel | **Microsoft Sentinel** | クラウドネイティブ SIEM / SOAR |
| Azure Cost Management + Billing | **Microsoft Cost Management** | コスト分析・予算管理 |
