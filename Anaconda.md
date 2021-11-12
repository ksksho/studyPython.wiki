# Anaconda

## インストールと初期設定
[Windows版Anacondaのインストール](https://www.python.jp/install/anaconda/windows/install.html)

### Jupyter Notebook使用時にCドライブ以外を使用
管理者権限で端末を開き，シンボリックリンクを作成すればよい
```
mklink /d <リンク> <ターゲット>
```

### パッケージ管理
```
// anaconda使用者
conda install package
```

## pipとconda
Python環境でパッケージを管理する標準ツールとしてpipがあり、pip install <package>とコマンドを打てば、依存関係も含めて考慮してThe Python Package Index(PyPI)から<package>をインストールできる。
一方で、Anacondaにはcondaという独自のパッケージマネージャーが付属しており、仮想環境の管理やpipと同様の機能を持ち、conda install <package>を使える。
よって、Anacondaユーザーはcondaを使い、pipを使うべきではない。pipをどうしても使いたい場合はpip専用の新しい環境を作る。condaは異なる環境間でも共通のパッケージはハードリンクを張ってしまうので、pip専用環境でcondaを使ってはいけない。
注意点として、condaとpipは互換性がない。condaとpipを混ぜてパッケージをインストールしても基本的には上書きされたりしない。しかし、pipとcondaによって、パッケージの名前や依存関係のバージョン違いなどにより、パッケージが上書きされてしまう場合がある。そして上書きが原因で依存関係がおかしくなりパッケージを使えなくなり、Anaconda環境が壊れて再インストールが必要になってしまう場合がある。

http://onoz000.hatenablog.com/entry/2018/02/11/142347

## パッケージのバージョン確認
```
// パッケージのバージョン確認
$ python -m numpy --version
// パッケージ一覧
$ conda list
$ conda list -n 環境名
```

## Anaconda仮想環境
```
// 仮想環境の確認
$ conda info -e
// 仮想環境の削除
$ conda remove -n [env_name] --all
// 仮想環境の作成
$ conda create -n 環境名 python jupyter
$ conda create -n 環境名 python=バージョン jupyter
// 仮想環境の使用
$ conda activate [env_name]
// jupyterに反映
$ conda install jupyter
$ conda install -c conda-forge jupyterlab
$ ipython kernel install --user --name=[env_name]
// 再起動
$ conda deactivate
$ conda activate [env_name]
$ jupyter lab
```

## アンインストール
アンインストール手順
```
$ conda install anaconda-clean
$ anaconda-clean --yes
// 手動でPythonのアンインストールも行う
```
アンインストール後にコマンドプロンプトが開けなくなってしまう場合がある．その場合は以下を実行．
```
$ Reg Delete "HKCU\Software\Microsoft\Command Processor" /v AutoRun /f
```
[Anacondaアンインストール後にcmdが起動しない](https://qiita.com/migihidari/items/9a07883f6ce03d6fd9c6)
