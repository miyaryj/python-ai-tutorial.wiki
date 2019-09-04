### Homebrewをインストール

https://brew.sh/index_ja.html

### pyenvをインストール

Pythonの実行環境を使い分けられるようになる

```
$ brew install pyenv
```

- pyenvにpathを通す

`~/.bashrc`
```
export PATH="$HOME/.pyenv/shims:$PATH"
```

### minicondaをインストール

もろもろパッケージになったPython環境 (そしてanacondaより軽い)

```
$ pyenv install miniconda3-4.3.30
$ pyenv global miniconda3-4.3.30

$ conda --version
conda 4.7.11
$ python --version
Python 3.6.3 :: Anaconda, Inc.
```