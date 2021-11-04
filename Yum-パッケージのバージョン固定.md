
## バージョンを特定したいイメージが有る場合

docker-compose で `lambda` として管理されているなら、以下のよう。見つからなければ `docker images` して探す。

```bash
docker run --rm -it --entrypoint '' violet_lambda /bin/bash
```

## これからインストールする場合

```bash
$ yum search --showduplicates amazon-linux-extras
...
amazon-linux-extras-1.6.13-1.amzn2.noarch : Command line tool for managing Amazon Linux Extras
amazon-linux-extras-2.0.0-1.amzn2.noarch : Command line tool for managing Amazon Linux Extras
amazon-linux-extras-2.0.1-1.amzn2.noarch : Command line tool for managing Amazon Linux Extras
amazon-linux-extras-2.0.1-1.amzn2.noarch : Command line tool for managing Amazon Linux Extras
amazon-linux-extras-yum-plugin-1.5-1.amzn2.noarch : Yum plugin assists Extras discovery
amazon-linux-extras-yum-plugin-1.6-1.amzn2.noarch : Yum plugin assists Extras discovery
...
```

-> `amazon-linux-extras-2.0.1-1.amzn2.noarch`

## すでにインストールしているパッケージのバージョンを知りたい場合

おすすめ。先に動くよう調整して、後で固定する。

```bash
$ yum list installed amazon-linux-extras
amazon-linux-extras.noarch     2.0.1-1.amzn2     @amzn2-core
```

### ややこしいパターン

```bash
$ bash-4.2# yum list installed libreoffice
Loaded plugins: ovl
Installed Packages
libreoffice.x86_64            1:5.3.6.1-21.amzn2.0.3             @amzn2extra-libreoffice
```

-> `1:libreoffice-5.3.6.1-21.amzn2.0.3.x86_64`

```bash
bash-4.2# yum install 1:libreoffice-5.3.6.1-21.amzn2.0.3.x86_64
Loaded plugins: ovl
Package 1:libreoffice-5.3.6.1-21.amzn2.0.3.x86_64 already installed and latest version
Nothing to do
```

`already installed` の表示で判断できる。

## 例

- https://github.com/violet-ts/violet/pull/79
