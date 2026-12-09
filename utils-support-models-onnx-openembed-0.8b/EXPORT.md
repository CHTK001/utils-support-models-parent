# OpenEmbed-0.8B 文本分支 ONNX 导出说明

本模块的 `model.onnx` / `model.onnx_data` 由官方 `UCSC-VLAA/OpenEmbed-0.8B`
的 safetensors 权重**本地导出**得到（官方只发布 safetensors / Transformers 权重，没有官方 ONNX），
不是下载或伪造的模型。

## 许可

- 上游模型许可：**CC-BY-NC-4.0（非商业）**，见同目录 `LICENSE` / `NOTICE` / `MODEL_CARD.md`。
- 非商业使用约束随权重沿用；商用前请自行确认授权。

## 图契约

| 项 | 值 |
|---|---|
| 输入 | `input_ids` int64 `[1, 512]`、`attention_mask` int64 `[1, 512]` |
| 输出 | `embedding` float32 `[1, 1024]`（已做末位 token 池化 + L2 归一化） |
| opset | 20 |
| dtype | float32 |
| 预处理 | `<|im_start|>user\n{instruction + " " + text}<|im_end|><embedding>` |

## 为什么是固定 seq=512

Qwen3.5 文本主干是**混合线性注意力**（每 4 层一个 full attention，其余为 gated delta net）。
`torch_chunk_gated_delta_rule` 里的循环次数依赖序列长度，动态 seq 轴无法泛化到 ONNX。
因此导出的是 **静态 seq=512** 图：Java 侧把输入统一整理到 512（超长截头保尾，保留末尾
`<embedding>`；不足则右侧补 pad token，attention_mask 置 0）。

## 导出步骤（可复现）

```bash
# 1. 拉取官方权重与配置到 ./model
#    文件：model.safetensors(1.7GB)、config.json、tokenizer.json、tokenizer_config.json、
#          chat_template.jinja、embedding_chat_template.jinja、modeling_wemm_embedding.py、
#          1_Pooling/config.json、modules.json、sentence_bert_config.json、processor_config.json
# 2. 导出（fp32 + 静态 seq=512）
python export_prod.py     # torch.jit.trace + torch.onnx.export(dynamo=False, opset 20)
# 3. 合并外置权重（>2GB 会溢出成多个散落文件）成单个 model.onnx_data，并做 checker/parity
python build_final_onnx.py
```

导出脚本核心：

```python
model = AutoModel.from_pretrained(MODEL_DIR, dtype=torch.float32, trust_remote_code=True).eval()
class Wrapper(torch.nn.Module):
    def forward(self, input_ids, attention_mask):
        return self.model.embedding(input_ids=input_ids, attention_mask=attention_mask)
traced = torch.jit.trace(Wrapper(model).eval(), (ids, mask), strict=False)
torch.onnx.export(traced, (ids, mask), OUT,
                  input_names=['input_ids', 'attention_mask'],
                  output_names=['embedding'],
                  opset_version=20, do_constant_folding=False, dynamo=False)
```

## 校验结果

- `onnx.checker.check_model` 通过；图中 **0 个 complex Cast**。
- ONNX Runtime 可加载，输出 `[1,1024]`。
- 与官方 transformers `WeMMEmbedding.embedding()` 对比：**cosine = 1.00000000 / 1.00000012，
  maxabsdiff = 0.000000**（两个样例，fp32 权重，静态 seq=512，右填充）。

> 注：bf16 导出会产生 5 个 `Cast(to=COMPLEX128)` 节点，且 ORT 的 `Conv` 不接受 bf16，
> 因此不采用 bf16；fp32 图的两者问题都不存在。

## 已知限制

- 仅导出**文本分支**；视觉塔未导出，图像输入在 translator 层明确拒绝（`UnsupportedOperationException`）。
- 权重较大（`model.onnx_data` ≈ 2.8 GB），超出 GitHub LFS 单文件上限，**不随本仓库分发**；
  注册条目 `openembed-0.8b` 的 `downloadUrl` 指向公开上游 `UCSC-VLAA/OpenEmbed-0.8B`
  的 `model.safetensors`（CC-BY-NC-4.0，非 gated），`downloadFiles` 列出 tokenizer 与模板。
- 如需本地 ONNX 推理，请按上面脚本自行复现导出，或从部署侧制品库取得
  `model.onnx` + `model.onnx_data` 放到 `nlp/embedding/openembed-0.8b/` 后随 jar 内嵌。

## 产物校验值

| 文件 | 字节数 | SHA256 |
|---|---|---|
| `model.onnx` | 40600140 | `BFF017474A4DDE94692A071FA9A43C621594434E47BD5B37321E77741C3EF451` |
| `model.onnx_data` | 3012792320 | `C5FE6A2E29BF48EAA0AC44D0491EAE56A3F1BDB925163D2E13973925882CBA39` |
