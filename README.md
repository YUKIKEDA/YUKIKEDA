# Hi, I'm YUKIKEDA 👋

Rust / C# / Python / C++ / Go / TypeScript で、数値計算・科学計算、デスクトップアプリ、グラフィックス周辺のツールを作っています。
実務で困ったことや、既存のツールに足りないものを、ライブラリやアプリとして形にするのが好きです。

## 🧰 Tech Stack

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=rust&theme=dark">
  <img alt="Rust" src="https://skillicons.dev/icons?i=rust&theme=light" width="48" height="48">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cs&theme=dark">
  <img alt="C#" src="https://skillicons.dev/icons?i=cs&theme=light" width="48" height="48">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py&theme=dark">
  <img alt="Python" src="https://skillicons.dev/icons?i=py&theme=light" width="48" height="48">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=cpp&theme=dark">
  <img alt="C++" src="https://skillicons.dev/icons?i=cpp&theme=light" width="48" height="48">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=c&theme=dark">
  <img alt="C" src="https://skillicons.dev/icons?i=c&theme=light" width="48" height="48">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts&theme=dark">
  <img alt="TypeScript" src="https://skillicons.dev/icons?i=ts&theme=light" width="48" height="48">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=go&theme=dark">
  <img alt="Go" src="https://skillicons.dev/icons?i=go&theme=light" width="48" height="48">
</picture>

## 🔬 Numerical & Scientific Computing

- [convx](https://github.com/YUKIKEDA/convx): 任意次元の凸包、Delaunay 三角形分割、Voronoi 図を pure Rust で計算するライブラリ。述語の厳密な符号判定により、退化入力や重複点も扱います。
- [interpx](https://github.com/YUKIKEDA/interpx): 1変数、曲線、正則格子、散在データ向けの Rust 補間ライブラリ。並列評価とシリアライズにも対応します。
- [cxxinterp](https://github.com/YUKIKEDA/cxxinterp): C++23 の高性能補間ライブラリ。1D / N-D 補間、Qhull 連携の Delaunay 三角形分割、k-d tree、ゼロヒープのホットパス、適応 OpenMP 並列を備えます。
- [gprx](https://github.com/YUKIKEDA/gprx): Rust のガウス過程回帰ライブラリ。Exact GPR、Sparse GPR、SVGP、オンライン更新、距離行列入力を扱います。
- [cxxgpr](https://github.com/YUKIKEDA/cxxgpr): C++23 のガウス過程回帰ライブラリ。エラーを値で扱い、決定的な並列計算、複数のカーネル・最適化器・変換・永続化を備えます。
- [cxxgpr-lite](https://github.com/YUKIKEDA/cxxgpr-lite): `cxxgpr` の実務向け軽量版。Intel oneMKL と RFP 行列に絞り、コード規模を約 50% 削減しています。
- [barygrad](https://github.com/YUKIKEDA/barygrad): CUDA 非依存の C++23 微分可能ラスタライザ。クロスプラットフォームな CPU バックエンドと、Windows の Direct3D 12 GPU バックエンドを備えます。

## 🧱 Libraries & Platforms

- [AuraORM](https://github.com/YUKIKEDA/AuraORM): 型安全な .NET SQL クエリビルダー。C# の型システムで不正なクエリをコンパイル時に検出し、NativeAOT とトリミングに対応します。
- [Txfio](https://github.com/YUKIKEDA/Txfio): Windows の共有フォルダ向けトランザクションファイル I/O ライブラリ。コミットまで実ファイルを変更せず、クラッシュ後の回復にも対応します。
- [ElasticLM](https://github.com/YUKIKEDA/ElasticLM): .NET / C / C++ アプリ向けのソフトウェアライセンス基盤。オフライン検証、デバイスアクティベーション、浮動ライセンス、管理 UI を提供します。
- [Graft](https://github.com/YUKIKEDA/Graft): WPF アプリ向けのインプロセス GUI E2E テスト基盤（pre-1.0）。Windows named pipe で操作し、Visual Tree からスクリーンショットとタイムラインを取得します。
- [WorkbenchUI.Wpf](https://github.com/YUKIKEDA/WorkbenchUI.Wpf): .NET 10 / WPF 向けの高密度 UI ライブラリ。外部依存なしで、テーマ、エンジニアリング向けコントロール、CAE 用サンプルを備えます。
- [pytoolbox](https://github.com/YUKIKEDA/pytoolbox): Python の CLI とローカル Web GUI をまとめた個人用ツールボックス。ファイル操作、コード検査、生成、ネットワーク処理などのツールを提供します。

## 🖥️ Desktop Apps

- [meshpad](https://github.com/YUKIKEDA/meshpad): Windows 向けの軽量 STL / Nastran ビューア。単一の exe でモデルを開き、回転・パン・ズームできます。
- [ReleaseTrackerWpf](https://github.com/YUKIKEDA/ReleaseTrackerWpf): リリース間のディレクトリ構造をスナップショット化し、追加・削除・変更を比較する WPF アプリです。
- [askbox](https://github.com/YUKIKEDA/askbox): Windows 向け社内 Q&A ツール（RC1）。Go + Svelte の単一 exe で質問・回答、添付承認、通知、ローカルコード検索、バックアップを扱います。

## 📊 GitHub Stats

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=YUKIKEDA&layout=compact&theme=dark">
  <img alt="Top Languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=YUKIKEDA&layout=compact">
</picture>
