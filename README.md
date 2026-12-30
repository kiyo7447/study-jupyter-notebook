# Jupyter Notebookとデータ分析の学習用リポジトリ

書籍『Pythonによるデータ分析入門』を読みながら、Jupyter Notebookでデータ分析の基本を試したときのノートブックです。

## 構成

[`Introduction_to_Data_Analysis_with_Python/work/`](./Introduction_to_Data_Analysis_with_Python/work) に、次のフォルダーがあります。

| フォルダー | 内容 |
|---|---|
| `Numpy` | 1〜3次元の配列の作成と、形状の確認 |
| `pandas` | 乱数を使ったデータフレームの作成 |
| `Matplotlib` | 円グラフの描画 |
| `動作確認用` | ファイルの読み込み、日付の書式、棒グラフなどを試したメモ |

## 使い方

Dockerが必要です。リポジトリの一番上のフォルダーで、次を実行します。

```powershell
cd Introduction_to_Data_Analysis_with_Python
docker run -p 127.0.0.1:8888:8888 --rm --name jupyter-notebook -v "${PWD}/work:/home/jovyan/work" quay.io/jupyter/scipy-notebook
```

表示された `http://127.0.0.1:8888/lab?token=...` のURLをブラウザーで開き、`work` フォルダーのノートブックを選びます。止めるときは `Ctrl + C` を押します。

学習時に使ったイメージは `jupyter/scipy-notebook` です。現在は `quay.io/jupyter/scipy-notebook` で配布されています。学習時のメモは [`Introduction_to_Data_Analysis_with_Python/README.md`](./Introduction_to_Data_Analysis_with_Python/README.md) にあります。
