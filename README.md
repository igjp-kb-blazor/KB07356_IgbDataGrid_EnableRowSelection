# IgbDataGrid – 行選択機能を有効化する。

IgbDataGrid の行選択機能を有効にして、行を 1 行だけ、または複数行選択できるようにするサンプルです。
`IgbDataGrid` の `SelectionMode` に `GridSelectionMode.SingleRow` を指定すると単一行、`GridSelectionMode.MultipleRow` を指定すると複数行を選択できます。

詳しい解説は、KB 記事「[IgbDataGrid – 行選択機能を有効化する。](https://kb.jp.infragistics.com/?p=7356)」を参照してください。

## ポイント

- [Index.razor](KB7356_SampleApp1/Pages/Index.razor): 単一行選択と複数行選択の 2 つの `IgbDataGrid` を並べ、それぞれ `SelectionMode` を設定しています。

## 実行方法

Visual Studio でソリューション `KB7356_SampleApp1.sln` を開いて実行してください。
ターゲットフレームワークは net5.0 (Blazor WebAssembly) で、NuGet パッケージ `IgniteUI.Blazor` 21.2.22 を使います。`IgbDataGrid` は非推奨のコントロールのため、記事の作成時点の版のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
