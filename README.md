# RLAIF-V-Dataset-part1（RLAIF-V，第 1／4 個）

這個 repo 放：`README.md`、`RLAIF-V-Dataset_000.parquet` part00～part21、`RLAIF-V-Dataset_001.parquet` part00～part21、`RLAIF-V-Dataset_002.parquet` part00～part18、`RLAIF-V-Dataset_003.parquet` part00～part17。

RLAIF-V 整份 12.71 GB，分成 4 個 repo，每個約 4 GB，給有大小限制的鏡像工具下載。要用某個檔案，放它的 repo 都要下載，對照表在下面。

## 資料集

| 項目 | 說明 |
|---|---|
| 內容 | 同一題的好答案與壞答案 |
| 訓練步驟 | DPO |
| 規模 | 83,132 組 |
| 用到的訓練框架 | ms-swift、TRL、Axolotl |
| 授權 | CC BY-NC 4.0，非商用 |

授權是 2026-12-17 從資料集頁面查的；「頁面沒標示」代表頁面沒寫授權，使用前要先確認。原作者的說明和引用方式在 `RLAIF-V-Dataset/README.md`（Hugging Face 上的 dataset card，原樣保留）。

## 來源

[openbmb/RLAIF-V-Dataset](https://huggingface.co/datasets/openbmb/RLAIF-V-Dataset)，revision `cdfc8c13778434e38afd538b0641ea942df4af78`，2026-12-18 下載，收錄 15 個檔案、12,708,917,402 bytes，內容沒有修改。每個檔案都核對了位元組數；Git LFS 檔案的 SHA-256 和 Hugging Face 公布的值相同，其他小檔案的 git blob SHA-1 和 Hugging Face 的值相同。`SHA256SUMS` 是下載時算的。

沒有收錄 Hugging Face 的 `.gitattributes`：它只是 Hugging Face 端的 Git LFS 設定，放進來反而會讓有裝 git-lfs 的電腦誤判檔案。

## 收錄範圍

| 檔案（`RLAIF-V-Dataset/` 底下） | 大小（bytes） | 放在 |
|---|---|---|
| `README.md` | 6,617 | part1 |
| `RLAIF-V-Dataset_000.parquet` | 1,109,434,826 | part1:00-21 |
| `RLAIF-V-Dataset_001.parquet` | 1,087,420,905 | part1:00-21 |
| `RLAIF-V-Dataset_002.parquet` | 969,918,022 | part1:00-18 |
| `RLAIF-V-Dataset_003.parquet` | 970,540,715 | part1:00-17,part2:18 |
| `RLAIF-V-Dataset_004.parquet` | 856,045,147 | part2:00-16 |
| `RLAIF-V-Dataset_005.parquet` | 754,848,327 | part2:00-14 |
| `RLAIF-V-Dataset_006.parquet` | 896,615,788 | part2:00-17 |
| `RLAIF-V-Dataset_007.parquet` | 867,592,584 | part2:00-16 |
| `RLAIF-V-Dataset_008.parquet` | 1,002,102,621 | part2:00-12,part3:13-19 |
| `RLAIF-V-Dataset_009.parquet` | 827,936,268 | part3:00-16 |
| `RLAIF-V-Dataset_010.parquet` | 961,804,543 | part3:00-18 |
| `RLAIF-V-Dataset_011.parquet` | 852,724,847 | part3:00-16 |
| `RLAIF-V-Dataset_012.parquet` | 826,333,432 | part3:00-16 |
| `RLAIF-V-Dataset_013.parquet` | 725,592,760 | part3:00-04,part4:05-14 |

超過 49 MiB 的檔案切成 49 MiB 的分割檔（`檔名.part00`、`.part01`……）；分割檔超過 100 個的，編號用三位數（`.part000`……）。每個 repo 另外都有：

- `MANIFEST.tsv`：每個檔案的路徑、大小、SHA-256、核對方式、存放位置和 Hugging Face 下載網址。`stored_as` 的 `part2:007-016` 表示 part2 放 `.part007`–`.part016`。
- `SHA256SUMS`：合併後各檔案的 SHA-256。

## 各 repo 內容

| Repo | 內容 | 大小 |
|---|---|---|
| [part1](https://github.com/chihyu-wang-tsmc/RLAIF-V-Dataset-part1) | `README.md`、`RLAIF-V-Dataset_000.parquet` part00～part21、`RLAIF-V-Dataset_001.parquet` part00～part21、`RLAIF-V-Dataset_002.parquet` part00～part18、`RLAIF-V-Dataset_003.parquet` part00～part17 | 4.09 GB |
| [part2](https://github.com/chihyu-wang-tsmc/RLAIF-V-Dataset-part2) | `RLAIF-V-Dataset_003.parquet` part18、`RLAIF-V-Dataset_004.parquet` part00～part16、`RLAIF-V-Dataset_005.parquet` part00～part14、`RLAIF-V-Dataset_006.parquet` part00～part17、`RLAIF-V-Dataset_007.parquet` part00～part16、`RLAIF-V-Dataset_008.parquet` part00～part12 | 4.09 GB |
| [part3](https://github.com/chihyu-wang-tsmc/RLAIF-V-Dataset-part3) | `RLAIF-V-Dataset_008.parquet` part13～part19、`RLAIF-V-Dataset_009.parquet` part00～part16、`RLAIF-V-Dataset_010.parquet` part00～part18、`RLAIF-V-Dataset_011.parquet` part00～part16、`RLAIF-V-Dataset_012.parquet` part00～part16、`RLAIF-V-Dataset_013.parquet` part00～part04 | 4.06 GB |
| [part4](https://github.com/chihyu-wang-tsmc/RLAIF-V-Dataset-part4) | `RLAIF-V-Dataset_013.parquet` part05～part14 | 468.7 MB |

## 還原

全部 4 個都下載後，疊到同一個資料夾再合併分割檔：

```bash
for i in $(seq 1 4); do git clone --depth 1 https://github.com/chihyu-wang-tsmc/RLAIF-V-Dataset-part$i.git; done
mkdir -p RLAIF-V-Dataset-full
for i in $(seq 1 4); do cp -r RLAIF-V-Dataset-part$i/RLAIF-V-Dataset RLAIF-V-Dataset-full/; done
cp RLAIF-V-Dataset-part1/{MANIFEST.tsv,SHA256SUMS} RLAIF-V-Dataset-full/
cd RLAIF-V-Dataset-full
for p in $(find RLAIF-V-Dataset -name '*.part00' -o -name '*.part000'); do f=${p%.part*}; cat "$f".part* > "$f" && rm "$f".part*; done
sha256sum -c SHA256SUMS
```

合併後的 `RLAIF-V-Dataset/` 和 Hugging Face 上的檔案結構相同，可以用 `datasets.load_dataset("./RLAIF-V-Dataset")` 讀，或直接讀裡面的檔案。
