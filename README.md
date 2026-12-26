# Rice Signature Explorer v2.1

**Cross-dataset exploration of rice transcriptional signatures**

イネの発現変動シグニチャーを用いたデータセット横断型比較解析ツール

![Version](https://img.shields.io/badge/version-2.1-blue)
![Comparisons](https://img.shields.io/badge/comparisons-3009-green)
![Genes](https://img.shields.io/badge/RAP--DB_genes-37537-green)
![Data sources](https://img.shields.io/badge/data_sources-5-orange)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25662584.svg)](https://doi.org/10.5281/zenodo.25662584)

Developed by **Ohmori Lab**

## Access / アクセス

- [Launch Rice Signature Explorer (latest version)](https://5ww2cw2jb7-afk.github.io/Rice-Signature-Explorer/)
- [Launch Rice Signature Explorer v2.1 (fixed version)](https://5ww2cw2jb7-afk.github.io/Rice-Signature-Explorer/v2.1/)
- [Comparison Catalog — All 3,009 Comparisons / 全比較一覧](https://5ww2cw2jb7-afk.github.io/Rice-Signature-Explorer/rice_signature_ALL_3009_comparisons.html)
- [Data Sources, Methods, Citations and Caveats / 出典・解析方法・利用上の注意](https://5ww2cw2jb7-afk.github.io/Rice-Signature-Explorer/rice_signature_sources.html)
- [GitHub Release v2.1](https://github.com/5ww2cw2jb7-afk/Rice-Signature-Explorer/releases/tag/v2.1)
- [Zenodo Archive v2.1](https://doi.org/10.5281/zenodo.25662584)
- [License / 利用条件](LICENSE.txt)

## Overview / 概要

Rice Signature Explorer is a browser-based bioinformatics tool designed to explore similarities between rice transcriptional signatures across diverse experimental conditions and public gene expression datasets.

The tool compares user-provided gene expression changes with reference treatment–control signatures using Spearman's rank correlation. It facilitates the exploration of transcriptional responses associated with experimental treatments, environmental stresses, hormonal responses, and genetic perturbations.

Rice Signature Explorerは、イネの遺伝子発現変動シグニチャーを、多様な実験条件および公開遺伝子発現データセット間で比較するブラウザベースのバイオインフォマティクスツールです。

ユーザーが入力した遺伝子発現変動と参照シグニチャーとの類似性をSpearman順位相関により評価し、環境ストレス、ホルモン応答、各種処理、遺伝的変異などに関連する転写応答の探索を支援します。

## Reference Datasets / 参照データセット

Version 2.1 integrates **3,009 reference comparisons across five data sources**, covering a union of **37,537 RAP-DB gene IDs**.

v2.1では、5種類のデータソースに由来する3,009比較を統合し、37,537種類のRAP-DB遺伝子IDを対象としています。

| Data source | Expression data | Comparisons |
|---|---|---:|
| RED 2.0 | RNA-seq TPM | 328 |
| RiceXPro | Two-color microarray | 54 |
| NCBI GEO | Microarray | 1,805 |
| UGA/RGAP MSU7 | RNA-seq TPM | 7 |
| PPRD / PlantRNA DB | RNA-seq FPKM-derived | 815 |
| **Total** | | **3,009** |

The 37,537 gene IDs represent the union of genes across the integrated datasets. Not all genes are measured in every comparison. Missing values are not replaced with zeros.

37,537遺伝子は統合データセット全体の遺伝子IDの和集合です。すべての比較において全遺伝子が測定されているわけではありません。欠損値のゼロ補完は行っていません。

## Main Features / 主な機能

- Cross-dataset transcriptional signature comparison  
  データセット横断型の発現変動シグニチャー比較

- Spearman's rank correlation-based similarity analysis  
  Spearman順位相関に基づく類似性解析

- RAP-DB gene ID-based integration  
  RAP-DB遺伝子IDを基盤としたデータ統合

- Reporting of shared gene counts, directional concordance and quality-control information  
  共通遺伝子数、発現変動方向の一致率およびQC情報の表示

- Exploratory p-values and Benjamini–Hochberg-adjusted q-values  
  探索的p値およびBenjamini–Hochberg法による補正q値

- Searchable catalog of all 3,009 reference comparisons  
  全3,009参照比較のメタデータ検索

- Client-side, browser-based analysis  
  ブラウザ内での解析処理

## Analytical Framework / 解析手法

The analytical framework uses Spearman's rank correlation coefficient (ρ) to evaluate similarity between query and reference log2 fold-change (log2FC) profiles.

Only shared RAP-DB gene IDs with finite values in both profiles are used for each correlation calculation. Tied values are assigned average ranks.

本ツールでは、入力シグニチャーと参照シグニチャーのlog2FCプロファイル間の類似性をSpearman順位相関係数（ρ）により評価します。

各比較では、両プロファイルに共通して有限値が存在するRAP-DB遺伝子を使用し、同順位には平均順位を割り当てます。

### Fold-change definitions / FC算出方法

| Data source | log2FC definition |
|---|---|
| RED 2.0 | log2((mean TPM treatment + 1) / (mean TPM control + 1)) |
| RiceXPro | log2(Cy5 / Cy3) |
| NCBI GEO | Probe-level treatment–control log2FC, mapped and aggregated to RAP-DB gene IDs |
| UGA/RGAP MSU7 | log2((mean TPM treatment + 1) / (mean TPM control + 1)) |
| PPRD / PlantRNA DB | log2((mean FPKM treatment + 1) / (mean FPKM control + 1)) |

Detailed procedures for gene ID conversion, probe aggregation, comparison construction and quality control are provided on the [Data Sources and Methods page](https://5ww2cw2jb7-afk.github.io/Rice-Signature-Explorer/rice_signature_sources.html).

遺伝子ID変換、プローブの集約、比較条件の構築および品質管理の詳細については、出典・解析方法ページをご参照ください。

## Usage / 使用方法

1. Open Rice Signature Explorer in a web browser.  
   WebブラウザでRice Signature Explorerを開きます。

2. Prepare query gene IDs and corresponding expression-change values.  
   解析対象の遺伝子IDと発現変動値を準備します。

3. Enter the query signature using the application's input interface.  
   ツールの入力画面から解析対象のシグニチャーを入力します。

4. Run the similarity analysis against the reference comparisons.  
   参照比較に対する類似性解析を実行します。

5. Explore the correlation results and associated comparison metadata.  
   相関解析結果と対応する比較条件・メタデータを確認します。

6. Verify biologically relevant candidates against the original datasets and experimental designs.  
   重要な候補については、元データおよび実験デザインを確認してください。

## Technical Implementation / 技術仕様

Rice Signature Explorer is implemented as a standalone HTML/JavaScript application.

The original application contains the analytical interface and integrated reference data in a single HTML file of approximately 387 MiB.

For GitHub Pages deployment, the original HTML is divided into 20 binary chunks. The launcher retrieves and reconstructs these chunks in the browser before starting the application.

This deployment structure does not modify the original analytical algorithms or reference data.

Rice Signature Explorerは、HTMLおよびJavaScriptによる自己完結型の解析アプリケーションです。

元のHTMLファイルは約387 MiBであり、GitHub Pagesでの公開にあたり20個の分割ファイルとして格納しています。起動用ページがブラウザ内でこれらを読み込み、元のHTMLを再構築してアプリケーションを起動します。

この公開方式による解析アルゴリズムおよび参照データの変更はありません。

### Repository structure / リポジトリ構成

```
Rice-Signature-Explorer/
├── index.html
├── .nojekyll
├── README.md
├── LICENSE.txt
├── rice_signature_sources.html
├── rice_signature_ALL_3009_comparisons.html
└── data/
    ├── part_aa
    ├── part_ab
    ├── ...
    └── part_at
```

### System requirements / 動作環境

- A modern web browser with JavaScript enabled
- Sufficient available memory to load the integrated reference dataset
- A stable internet connection for initial loading

JavaScriptが有効な最新のWebブラウザ、十分な空きメモリ、および安定したインターネット接続を推奨します。

Due to the size of the integrated reference dataset, initial loading may take some time.

参照データセットの容量が大きいため、初回起動には時間がかかる場合があります。

## Scientific Limitations and Quality Control / 科学的な注意事項と品質管理

Rice Signature Explorer is intended for exploratory research and hypothesis generation.

Rice Signature Explorerは、探索的研究および仮説構築を目的とした解析ツールです。

- Correlation does not establish causality or demonstrate a shared biological mechanism.  
  相関は因果関係や共通の生物学的機構を証明するものではありません。

- Experimental designs, preprocessing methods, expression units and pseudocounts differ among data sources.  
  データソース間で実験デザイン、前処理方法、発現単位および擬似カウントが異なります。

- Absolute fold-change values should not be interpreted as directly comparable across heterogeneous datasets.  
  異なるデータソース間のFC絶対値を同一尺度として解釈しないでください。

- Missing expression values are distinct from valid log2FC values of zero.  
  欠損値と有効なlog2FC=0は区別されます。

- Approximate p-values and BH-adjusted q-values are exploratory statistics and do not fully account for gene dependencies, query gene selection or non-independence among reference comparisons.  
  近似p値およびBH補正q値は探索的指標であり、遺伝子間依存性、入力遺伝子の選抜、参照比較間の非独立性を十分に補正するものではありません。

### Important notice: 815 FPKM-derived comparisons

The 815 comparisons derived from PPRD / PlantRNA DB have been technically integrated, including fold-change calculation and strict one-to-one gene ID mapping.

However, the biological appropriateness of individual treatment–control assignments has not been systematically re-audited (**NOT_AUDITED**).

Users should independently verify the original sample metadata and experimental designs for comparisons of biological interest.

### 重要事項：FPKM由来815比較について

PPRD / PlantRNA DB由来の815比較については、FC算出および厳密な1対1遺伝子ID変換を含む技術的な統合が完了しています。

ただし、個々の処理群と対照群の生物学的な対応関係については、全件の再監査を実施していません（**NOT_AUDITED**）。

生物学的に重要な候補については、元サンプルのメタデータおよび実験デザインを個別に確認してください。

## Related Research Tools / 関連研究ツール

- **CROSSA Atlas** — Exploration of functional associations among rice transcriptional responses.
- **Rice QTL / GWAS Genome Browser V2** — Exploration of rice QTL/GWAS, genes and conserved elements.
- **GCIC** — Gene-centered cis-regulatory motif analysis.

For additional information, visit the [Ohmori Lab Research Tools page](https://ohmori-lab-website.pages.dev/#tools).

その他の研究ツールについては、研究室ホームページをご参照ください。

## Citation and Acknowledgments / 引用・謝辞

If you use Rice Signature Explorer in your research, please cite the specific software version used, as well as the relevant original datasets and publications.

Rice Signature Explorerを研究に使用した場合は、使用したソフトウェアのバージョン、および関連する一次データと原著論文を引用してください。

### Software / ソフトウェア

Ohmori, Y. (2026).
Rice Signature Explorer (Version v2.1) [Computer software].
Zenodo.
https://doi.org/10.5281/zenodo.25662584

Machine-readable software citation information is available in [CITATION.cff](CITATION.cff).

### Primary data resources / 主な一次データリソース

- Rice Expression Database (RED) 2.0
- RiceXPro
- NCBI Gene Expression Omnibus (GEO)
- UGA Rice Genome Annotation Project (RGAP/MSU7)
- Plant Public RNA-Seq Database (PPRD / PlantRNA DB)
- Rice Annotation Project Database (RAP-DB)

We gratefully acknowledge the researchers and database providers who generated, curated and made these valuable resources available.

貴重なデータの作成、整備および公開に携わった研究者とデータベース提供者に感謝いたします。

## Archived Versions / バージョン別アーカイブ

Rice Signature Explorer releases are archived in Zenodo to support research reproducibility.

研究の再現性を確保するため、Rice Signature Explorerのリリース版をZenodoに保存しています。

| Version | Online Application | GitHub Release | Zenodo DOI |
|---|---|---|---|
| v2.1 | [Launch](https://5ww2cw2jb7-afk.github.io/Rice-Signature-Explorer/v2.1/) | [GitHub](https://github.com/5ww2cw2jb7-afk/Rice-Signature-Explorer/releases/tag/v2.1) | [10.5281/zenodo.25662584](https://doi.org/10.5281/zenodo.25662584) |

For reproducibility, please cite the DOI of the specific version used.

研究の再現性を確保するため、実際に使用したバージョン固有のDOIを引用してください。

## Data Usage and Licensing / データ利用条件・ライセンス

Rice Signature Explorer is available free of charge for non-commercial academic research and educational purposes under [LICENSE.txt](LICENSE.txt).

Commercial use, modification and redistribution of the original software require prior written permission, except as otherwise permitted by applicable law or the applicable terms of the hosting platform.

The original datasets, publications, derived reference matrices and application software may be subject to different rights and usage conditions.

Public access to this application does not grant additional rights to redistribute or commercially exploit third-party data. Users must comply with the terms and citation requirements of the respective data providers.

Rice Signature Explorerは、[LICENSE.txt](LICENSE.txt) に定める条件のもと、非商用の学術研究・教育目的で無償利用できます。

オリジナルソフトウェアの商用利用、改変および再配布には、適用法令またはホスティングプラットフォームの利用規約により認められる場合を除き、事前の書面による許可が必要です。

一次データ、原著論文、派生参照行列および解析ソフトウェアには、それぞれ異なる権利・利用条件が適用される場合があります。

本ツールの公開は、第三者データの再配布や商用利用に関する追加の権利を与えるものではありません。各データ提供元の利用規約および引用条件に従ってください。

For licensing inquiries / ライセンスに関するお問い合わせ:

ayohmori@g.ecc.u-tokyo.ac.jp

## Developer / 開発

**Ohmori Lab**

Informatics × Molecular Genetics & Breeding

情報科学 × 分子遺伝学・育種学

- [Laboratory Website](https://ohmori-lab-website.pages.dev/)

---

Rice Signature Explorer v2.1 | 3,009 reference comparisons | 37,537 RAP-DB gene IDs | 5 data sources

Developed by Ohmori Lab.
