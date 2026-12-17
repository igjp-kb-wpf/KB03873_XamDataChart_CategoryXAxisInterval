# XamDataChartのCategoryXAxisでラベルが間引かれて表示される

XamDataChart の `CategoryXAxis` で、すべての項目に軸ラベルを表示するサンプルです。
軸ラベルの間隔は既定では自動で計算され、ラベルが間引かれることがあります。`Interval` プロパティに 1 を指定すると、すべてのカテゴリ項目にラベルが表示されます。

詳しい解説は、KB 記事「[XamDataChartのCategoryXAxisでラベルが間引かれて表示される](https://kb.jp.infragistics.com/?p=3873)」を参照してください。

## ポイント

- [MainWindow.xaml](XamDataChart_CategoryXAxis/MainWindow.xaml): `CategoryXAxis` に `Interval="1"` を指定しています。
- [MainWindow.xaml.cs](XamDataChart_CategoryXAxis/MainWindow.xaml.cs): 20 件のカテゴリ項目をもつデータを作っています。

## 実行方法

Visual Studio でソリューション `XamDataChart_CategoryXAxis.sln` を開いて実行してください。
ターゲットフレームワークは .NET Framework 4.6 で、Infragistics WPF 20.1 のアセンブリ (`InfragisticsWPF4.*`) を参照します。作成時点の版のまま保存してあるため、実行には Infragistics WPF 20.1 のインストールが必要です。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
