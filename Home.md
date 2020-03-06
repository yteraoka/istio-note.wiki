後で整理するための雑なメモ

## namespace 単位で istio の injection を有効にする

```
kubectl label namespace NAMESPACE istio-injection=enabled
```

## Envoy のアクセスログを有効にする

インストール時に有効にしなかった場合、`istio-system` namespace に `istio` という ConfigMapg があるのでこれを編集する

```
$ kubectl edit -n istio-system configmap istio
```

```
accessLogFile: "/dev/stdout"
accessLogEncoding: 'JSON'
```

`istioctl manifest apply --set ...` を使うのが正解なのかもしれない。

セットアップ時のオプションに追加して apply する

```
istioctl manifest apply \
--set profile=default \
--set gateways.components.egressGateway.enabled=true \
--set values.global.proxy.accessLogFile="/dev/stdout" \
--set values.global.proxy.accessLogEncoding="JSON"
```

`--dry-run` で差分わかるのかな？

```
istioctl manifest --dry-run apply \
--set profile=default \
--set gateways.components.egressGateway.enabled=true \
--set values.global.proxy.accessLogFile="/dev/stdout" \
--set values.global.proxy.accessLogEncoding="JSON"
```

Envoy はログを buffering して吐き出すのでちょっと遅れて出てくる。

## 自動 mTLS の有効化

インストール時に有効にしなかった場合、`istio-system` namespace に `istio` という ConfigMapg があるのでこれを編集する

```
# If true, automatically configure client side mTLS settings to match the corresponding service's
# server side mTLS authentication policy, when destination rule for that service does not specify
# TLS settings.
enableAutoMtls: true
```

各 DestinationRule で `spec.trafficPolicy.tls.mode` を `ISTIO_MUTUAL` にする

## ServiceEntry

www.google.com のような沢山 IP アドレスがあって、毎回別の IP アドレスが返ってくるようなサービスの場合はうまく行かない。

