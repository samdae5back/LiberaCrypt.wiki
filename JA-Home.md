[English](EN-Home) · [한국어](KO-Home) · [日本語](JA-Home)

> このページは英語の原文をもとにした翻訳です。翻訳と英語文書の内容が異なる場合は、英語文書を正とします。

# LiberaCrypt ドキュメント

LiberaCrypt のリポジトリ `README.md` は、プロジェクトの性格と使い始めるための情報をすばやく把握できるよう、意図的に簡潔に保っています。詳しい使用方法、設計上の理由、セキュリティ上の注意、最適化の記録、ベンチマークの解釈は個別の文書で扱います。

## はじめに

- [LiberaCrypt のビルド](JA-getting-started-building)
- [LiberaCrypt の組み込み](JA-getting-started-integration)
- [API 概要](JA-api-overview)
- [アルゴリズム選択](JA-api-algorithm-selection)
- [アルゴリズム・ファミリ](JA-algorithms-overview)

## 設計

- [アーキテクチャ](JA-design-architecture)
- [移植性](JA-design-portability)
- [Constant-time ポリシー](JA-design-constant-time)

これらの文書は、基礎となる標準アルゴリズムの数学的定義ではなく、LiberaCrypt の実装をどのような方針で構成しているかを説明します。特に、移植性と timing 特性は付加的な機能ではなく、明示的に検討すべき実装上の性質として扱います。

## セキュリティ

- [セキュリティ上の考慮事項](JA-security-security-considerations)
- [レガシーおよび互換性アルゴリズム](JA-security-legacy-algorithms)

アルゴリズムを選択したり、低レベルの primitive を直接利用したりする前に、これらの文書を確認することを推奨します。

## アルゴリズム

- [アルゴリズム・ファミリ概要](JA-algorithms-overview)
- [鍵導出](JA-key-derivation)

関数シグネチャ、引数、戻り値、公開宣言については、生成される Doxygen API reference を基準とします。Markdown 文書では、各構成要素をどのように組み合わせて利用することを想定しているかを説明します。

## 最適化とベンチマーク

- [最適化文書インデックス](JA-optimization-README)
- [Bignum 最適化](JA-optimization-Bignum)
- [ECC 最適化](JA-optimization-ECC)
- [Ed25519 最適化](JA-optimization-Ed25519)
- [ML-KEM 最適化](JA-optimization-ML-KEM)
- [ML-KEM Barrett/Montgomery 実験](JA-optimization-ML-KEM-Barrett)
- [RSA 最適化](JA-optimization-RSA)
- [ベンチマーク構成](JA-benchmarks-README)

最適化文書には、基準実装、変更内容、検証条件、そして最終実装を選択した理由を記録します。実際のベンチマーク・プログラムは、リポジトリ直下の `benchmarks/` ディレクトリに置きます。

## 開発

- [テストと検証](JA-development-testing)

サードパーティ・コードの出典とライセンス情報は、リポジトリ直下の `THIRD_PARTY_NOTICES.md` に記録します。
