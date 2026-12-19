# MarioKart8u - TAS tools

[English](README.md)

Windows 向けの、オフライン専用マリオカート8 TAS（ツールアシステッド）実験ツールです。Wii U エミュレーター [Cemu](https://github.com/cemu-project/Cemu) の非公式フォークをベースに、一時停止と1フレーム送り、セーブステート、TAS 入力の保持、入力の記録と再生、読み取り専用のレーステレメトリー、入力と速度の画面表示、最大6つの記録をまとめて観戦・対戦できるタイムアタックのゴーストライブラリーを提供します。アプリ内では、エミュレーターは引き続き Cemu TAS と表示されます。

このフォークのソースコードはここでは公開していません。内容を確認したい場合は Issue で依頼してください。個別に共有できます。

> 任天堂および Cemu プロジェクトとは無関係で、承認も受けていません。アルファ版のソフトウェアのため、クラッシュやデータ消失が起こる可能性があります。

## ダウンロード

[リリースページ](https://github.com/Simon9991/MarioKart8u-TAS-tools/releases)から最新の ZIP を入手してください。各リリースには ZIP の SHA-256 を記載した `SHA256SUMS.txt` があります。PowerShell での確認方法:

```powershell
Get-FileHash .\MK8u-TAS-<version>-windows-x64.zip -Algorithm SHA256
```

ZIP を専用のフォルダーに展開し、`MK8u-TAS.exe` を実行します。

## 動作環境

- Windows x64。
- Vulkan。OpenGL ではセーブステートを使えません。動作確認は NVIDIA の GPU のみです。
- ご自身が所有する欧州版または北米版のマリオカート8（パッケージ版）。推奨は欧州版、アップデート v81、DLC 導入済み。日本版と体験版・店頭版はブロックされます。
- セーブステートを使う間は、同梱のゴーストライブラリーのパックを含め、グラフィックパックをすべて無効にしてください。

オンラインプレイは無効です。

## ドキュメント

- [USER_GUIDE.ja.md](USER_GUIDE.ja.md): はじめに、ホットキー、セーブステート、TAS 入力、記録、テレメトリー、画面上の表示、ゴーストライブラリー。
- [KNOWN_LIMITATIONS.ja.md](KNOWN_LIMITATIONS.ja.md): セーブステートを使う前に必ずお読みください。
- [CHANGELOG.ja.md](CHANGELOG.ja.md): リリースごとの変更点。

## 不具合の報告

[GitHub](https://github.com/Simon9991/MarioKart8u-TAS-tools/issues) で不具合報告フォームから Issue を作成してください（英語推奨）。ゲームファイル、鍵、本体データ、Wii U のセーブデータ、セーブステートは絶対に添付しないでください。ログは投稿前に個人情報が含まれていないか確認してください。

## クレジットとライセンス

TAS ツールのリード開発者: **Simon BERNABEU**。Cemu のオリジナル作者は Exzap と Petergov で、ほかにも多くの貢献者がいます。[CREDITS.md](CREDITS.md)、[NOTICE.md](NOTICE.md)、[LICENSE.txt](LICENSE.txt)（Mozilla Public License 2.0）を参照してください。サードパーティーのライセンス表記は、各リリース ZIP の `licenses` フォルダーにあります。
