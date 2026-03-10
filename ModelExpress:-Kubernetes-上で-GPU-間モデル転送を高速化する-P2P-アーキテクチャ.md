## はじめに

ModelExpress は、Kubernetes 環境で vLLM インスタンス間のモデルウェイト転送を劇的に高速化する Rust 製のキャッシュ管理サービスです。以下の `p2p_transfer_k8s` example を通じて、RDMA（Remote Direct Memory Access）を活用した GPU 間 P2P 転送の仕組みを解説します。

https://github.com/ai-dynamo/modelexpress/tree/main/examples/p2p_transfer_k8s

## 解決する課題

大規模言語モデル（LLM）の推論環境では、以下の課題があります。

- **モデルサイズの巨大化**: Llama 3.1 70B で約 140GB、DeepSeek-V3 では更に大きい
- **ダウンロード時間の長さ**: HuggingFace から直接ダウンロードすると数十分〜数時間
- **スケールアウト時の非効率**: 複数ノードで同じモデルを何度もダウンロード

ModelExpress の P2P 転送は、**一度ダウンロードしたモデルを他のノードへ RDMA 経由で直接転送**することで、この問題を緩和します。

## アーキテクチャ

```
Node A (Source)                               Node B (Target)
+----------------------------------+          +----------------------------------+
| vLLM + MxSourceModelLoader       |          | vLLM + MxTargetModelLoader       |
| - Loads weights from disk        |          | - Starts with dummy weights      |
| - Registers tensors with NIXL    |          | - Waits for source ready flag    |
| - Publishes metadata via MxClient|   RDMA   | - Receives weights via NIXL      |
| - Publishes ready flag           |=========>| - Runs FP8 processing            |
+----------------------------------+  NIXL    | - Serves inference               |
        |                                     +----------------------------------+
        |                                             |
        v                                             v
+--------------------------------------------------------------------+
|                    ModelExpress Server (gRPC + Redis)               |
|   - PublishMetadata / GetMetadata: tensor metadata coordination     |
|   - PublishReady / GetReady: source readiness coordination         |
+--------------------------------------------------------------------+
```

### 転送フロー

1. **ソースノード起動**
   - HuggingFace からモデルウェイトをディスクに読み込む
   - `MxSourceModelLoader` でメタデータを ModelExpress サーバーに公開

2. **ターゲットノード起動**
   - ダミーウェイト（fake weights）で起動
   - `MxTargetModelLoader` がソースの準備完了を待機

3. **メタデータ調整**
   - ModelExpress サーバー（Redis + gRPC）がテンソル形状やランク情報を調整

4. **RDMA 転送**
   - NIXL（NVIDIA InfiniBand 通信ライブラリ）経由で直接 GPU 間転送
   - ZMQ ソケットでテンソルデータをストリーミング

5. **推論準備完了**
   - ターゲットノードが実際のウェイトを受信完了
   - vLLM が推論リクエストを処理可能に

## 性能特性

### ベンチマーク結果

| モデル | サイズ | 転送時間 | スループット |
|--------|--------|----------|--------------|
| Llama 3.1 70B | 約 140GB | 4〜5 秒 | 約 300 Gbps |

### 特徴

- **FP8 対応**: 量子化前の生テンソルをそのまま転送
- **テンソル並列化（TP）対応**: 複数 GPU に分散されたモデルのランク対応転送
- **ゼロコピー転送**: CPU メモリを経由せず、GPU 間で直接転送

## 利用条件

```bash
# 必要なインフラ
- GPU 対応 Kubernetes クラスター（H100/H200 推奨）
- ノード間 InfiniBand ネットワーク
- NVIDIA Driver 560+
- CUDA 12.4+
- NIXL/ZMQ サポート付きコンテナイメージ
```