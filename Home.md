後で整理するための雑なメモ

## Envoy のアクセスログを有効にする

インストール時に有効にしなかった場合、

`istio-system` namespace に `istio` という ConfigMapg があるのでこれを編集する

```
$ kubectl edit -n istio-system configmap istio
```

```
accessLogFile: "/dev/stdout"
accessLogEncoding: 'JSON'
```

Envoy はログを buffering して吐き出すのでちょっと遅れて出てくる。