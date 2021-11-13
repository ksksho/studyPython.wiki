# コマンドライン引数
```
import argparse

parser = argparse.ArgumentParser(description="help用プログラム説明")
# --------------------
# [引数定義]
# --------------------
# 必須引数
parser.add_argument("arg1", help="helpに表示するarg1説明")
parser.add_argument("--arg2", "-a", required=True)
# オプション引数
parser.add_argument("--arg3", type=int, help="helpに表示するarg2説明")
# --------------------
# [引数読み込み]
# --------------------
# 通常
args = parser.parse_args()
# jupyterでの動作確認時は引数を与える
args = parser.parse_args(args=["aaa", "--arg2", "bbb", "--arg3", 50])
print(args.arg1)
print(args.arg2)
print(args.arg3)
```

```
$ python sample.py aaa --arg2 3
$ python sample.py aaa --arg2 3 --arg3 10
```