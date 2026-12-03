# Báo cáo cá nhân — Lab 19

## 1. Thông tin

- Họ và tên: Phùng Quang Trà
- MSSV: 2A202604094
- Lớp: L3B
- Repo bài nộp: https://github.com/phungtr/K5-L3L4-Track2-DAY19-PhungQuangTra-2A202604094-Lakehouse-AI-Data
- Commit được nộp: 8911c76
- Python, hệ điều hành và phiên bản dependency thực tế: Python 3.12.10, Windows 11 Home, môi trường `.venv` cài từ `lab/config/requirements.txt` (numpy 2.0.2, pytest 8.4.2, pluggy 1.7.0).

## 2. Tóm tắt cách làm

Toàn bộ code nằm trong [lab/src/template.py](../../lab/src/template.py); không sửa engine, raw-data hay test (`python lab/tools/check_frozen.py` → `FROZEN OK: 17/17 protected files match.`). Ba hàm phụ dùng chung: `_resolve_base_dir` (dùng thư mục warehouse được truyền vào, hoặc tạo thư mục tạm), `_load_chunks` (đọc JSON trong raw-data và gắn `chunk_hash = compute_chunk_hash(text)`) và `_text_of` (lấy text theo `chunk_id`).

- **Run manifest + time travel (M1):** manifest ghim `snapshot_id` cùng model, dimension, prompt và index; được ghi ra đĩa, rồi đọc lại *từ đĩa* sau khi bảng đã lên v2 để đọc đúng snapshot cũ bằng `read_rows(snapshot_id=...)`.
- **Direct path vs catalog (M2):** `DirectPathTableReader` chỉ đọc file metadata; mọi lần ghi đi qua `LocalIcebergCatalog` (compare-and-swap con trỏ metadata).
- **Xóa logic/vật lý (M3):** chunk thu hồi được append ở commit riêng để có data file riêng, sau đó quan sát ba bước `logical_delete` → `expire_snapshots(keep_last=1)` → `remove_orphan_files()` bằng `Path.exists()`.
- **Re-embed tăng dần (M4):** khóa `(chunk_hash, model_id, dimension)`; giữ toàn bộ hàng vector cũ, chỉ gọi embedder cho khóa chưa có.
- **Partition pruning (M5):** bảng có `partition_spec={"depot_buckets": 4, "region_truncate": 2}`, mỗi bưu cục một lần append (một data file).

Checkpoint đã hoàn thành: M1–M5 và Stretch S1.

**Giới hạn mô phỏng:** engine lưu metadata/manifest/data bằng JSON/JSONL, không phải bảng Iceberg thật (DuckDB/Spark không mở được); "Puffin DV" chỉ là sidecar JSON; bucket dùng MD5 thay vì Murmur3 như Iceberg. `DeterministicMrlEmbedder` là test double sinh vector từ hash token, không phải model Qwen, nên vector không mang ngữ nghĩa — chỉ dùng để đếm số lần gọi và kiểm tra dimension.

## 3. Kết quả và bằng chứng

Lệnh chạy (từ root, trong `.venv`):

```bash
python lab/tools/check_frozen.py
python lab/src/template.py
python lab/tools/test_lab.py lab/tests/autograder -v -m "not stretch" 2>&1 | tee lab/results/pytest-core.txt
python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -v 2>&1 | tee lab/results/pytest-edge.txt
python lab/tools/test_lab.py lab/tests/autograder -v -m stretch 2>&1 | tee lab/results/pytest-stretch.txt
```

| Log | Kết quả |
|---|---|
| [pytest-core.txt](../../lab/results/pytest-core.txt) | `8 passed, 2 deselected` (exit 0) |
| [pytest-edge.txt](../../lab/results/pytest-edge.txt) | `20 passed` (exit 0) |
| [pytest-stretch.txt](../../lab/results/pytest-stretch.txt) | `2 passed, 8 deselected` (exit 0) |
| [run_manifest.json](../../lab/results/run_manifest.json) | do M1 tạo, sao chép bằng lệnh trong student_guide |

Smoke run `python lab/src/template.py`:

```text
[M1 Time Travel]        read_did_not_rollback=True
[M2 Direct vs Catalog]  direct_write_blocked=True
[M3 Delete-Still-There] exists_after_delete=True | exists_after_purge=False
[M4 Hash Re-Embed]      initial=8 | incremental=2
[M5 Partition Pruning]  files_pruned=3
[S1 Iceberg v2 -> v3]   format_version=3 | rows v2/v3=8/7
```

### M1 — Time Travel và Run Manifest

Kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q` → 2/2 passed (xem pytest-core.txt).

Giá trị quan sát được:

- `snap_v1 = 1001`, `snap_v2 = 1002`; manifest ghi `"snapshot_id": 1001`.
- Đọc `snapshot_id=1001` (lấy từ manifest đọc lại trên đĩa): `CHUNK-COD-01A` = "…Phi dich vu COD ap dung la **1.5%** gia tri don hang…"; 8 chunk_hash.
- Đọc latest: "…Phi dich vu COD cap nhat thanh **2.0%** gia tri don hang…".
- Sau khi time travel, `current_snapshot_id = 1002` → `read_did_not_rollback = True`.

Giải thích: `read_rows(snapshot_id=...)` chỉ đọc metadata và manifest list của snapshot cũ, không commit gì vào catalog, nên con trỏ `current-snapshot-id` vẫn là v2. Muốn quay về v1 phải gọi `rollback_to_snapshot` — một commit catalog riêng (test edge `test_explicit_rollback_creates_separate_catalog_commit` xác nhận việc này).

Nội dung [run_manifest.json](../../lab/results/run_manifest.json):

```json
{
  "run_id": "run-20261202-1610-001",
  "table": "logix.policy_chunks",
  "snapshot_id": 1001,
  "model_id": "Qwen3-Embedding-0.6B-LocalZeroKey",
  "dimension": 64,
  "prompt_version": "ops-assistant-v2.3",
  "index_version": "cosine-mrl64-v1"
}
```

### M2 — Direct Path và Catalog

Kiểm tra: `-k m2` → 1/1 passed.

Quan sát: `direct_read_count = 8`; `write_rows` ném `PermissionError` → `direct_write_blocked = True`; sau khi append chunk `CHUNK-SLA-04C` qua `catalog.load_table(...)`, `catalog_count_after_write = 9` và snapshot tiến từ 1001 lên 1002 (`catalog_snapshot_advanced = True`).

Giải thích: reader trực tiếp chỉ có đường dẫn tới một file metadata cố định, không có cơ chế compare-and-swap để công bố metadata mới, nên ghi qua đường này là không an toàn và bị chặn. Catalog giữ con trỏ `metadata_path` + `version`; mỗi commit tạo file metadata mới và chỉ thay con trỏ khi version còn khớp.

### M3 — Delete-But-Still-There

Kiểm tra: `-k m3` → 2/2 passed.

| Bước | Latest có chunk? | Snapshot cũ đọc được? | File thu hồi tồn tại? |
|---|---|---|---|
| Sau `logical_delete` | False | True | True |
| Sau `expire_snapshots(keep_last=1)` | False | False (KeyError) | True |
| Sau `remove_orphan_files()` | False | False | **False** |

`removed_orphan_files` trong lần chạy quan sát: `['data/part-df912bdcbf.jsonl']` (tên file ngẫu nhiên theo uuid, thay đổi mỗi lần chạy).

Giải thích: delete chỉ tạo snapshot mới không còn tham chiếu manifest của file thu hồi; snapshot cũ vẫn trỏ tới file đó. Expire xóa snapshot cũ khỏi metadata nên API không đọc được nữa, nhưng file vẫn nằm trên đĩa. Chỉ khi `remove_orphan_files` thấy không snapshot sống nào tham chiếu file, file mới bị xóa vật lý. Với yêu cầu xóa vĩnh viễn (dữ liệu pháp lý), phải chạy đủ cả hai bước.

### M4 — Hash-Keyed Incremental Re-Embed

Kiểm tra: `-k m4` → 2/2 passed.

Quan sát: `initial_embed_calls = 8`, `incremental_embed_calls = 2`, `cutover_dim128_calls = 8`, `total_embedding_rows = 18`, `has_both_dim64_and_dim128 = True`.

Giải thích: ở v2 chỉ `CHUNK-COD-01A` và `CHUNK-COD-01B` đổi text nên chỉ 2 hash mới → 2 lần gọi. Khi đổi sang 128d, khóa có `dimension` khác nên cả 8 chunk đều cần vector mới. Vì kết quả bắt đầu bằng `list(existing_embeddings)`, 8 + 2 hàng 64d vẫn còn bên cạnh 8 hàng 128d (8 + 2 + 8 = 18), cho phép cutover dần mà không mất index cũ.

### M5 — Partition Pruning

Kiểm tra: `-k m5` → 1/1 passed.

Partition của từng file (bucket MD5 mod 4, truncate 2 ký tự region):

| Depot | bucket(4) | truncate(2, region) | Kết quả với filter `depot_id=HN-CG`, `region_prefix=HN` |
|---|---:|---|---|
| HN-CG | 1 | HN | scan |
| HN-DD | 0 | HN | pruned (sai bucket) |
| SG-Q1 | 0 | SG | pruned |
| DN-HC | 3 | DN | pruned |

Plan: `total_files = 4`, `files_scanned = 1`, `files_pruned = 3`, `matched_chunk_ids = ['CHUNK-COD-01A', 'CHUNK-COD-01B']`. HN-DD cùng tiền tố `HN` nhưng bị loại nhờ bucket, cho thấy hai transform bổ sung cho nhau.

### Stretch S1: v2→v3 (tùy chọn, +5)

Kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q` → 2/2 passed ([pytest-stretch.txt](../../lab/results/pytest-stretch.txt)).

Quan sát: `format_version_after_upgrade = 3`; snapshot trước khi xóa đọc được 8 dòng, snapshot sau khi xóa `CHUNK-SLA-04B` đọc được 7 dòng; có file `puffin/dv-*.json`; mọi dòng đều có `_row_id`. Ở v3 engine không ghi lại data file mà ghi sidecar JSON liệt kê `deleted_row_ids` của data file bị ảnh hưởng; khi đọc, dòng có `_row_id` nằm trong danh sách bị bỏ qua. Snapshot v2 không tham chiếu sidecar nên vẫn thấy đủ 8 dòng.

## 4. Quyết định kỹ thuật

**Quyết định (M3):** chunk thu hồi `CHUNK-RECALL-01` được append ở commit riêng thay vì gộp chung với 8 chunk v1.

- **Đầu vào/đầu ra:** đầu vào là 8 chunk v1 và 1 chunk thu hồi (bảng format v2). Yêu cầu đầu ra: sau delete → expire → orphan cleanup, chunk thu hồi không còn nằm trên đĩa.
- **Thí nghiệm "phá":** gộp thành `append_rows(v1 + recalled)` (9 dòng/1 file) rồi chạy `-k m3`:

| | Commit riêng | Gộp chung |
|---|---|---|
| `logical_delete` ghi gì | bỏ manifest của file | giữ file, ghi thêm `pos-delete-*.jsonl` |
| `removed_orphan_files` | `['data/part-….jsonl']` | `[]` |
| `physical_file_exists_after_orphan_cleanup` | False | **True** |
| Test m3 | 2/2 pass | test `..._physically_purge_recalled_file` **fail** |

  Nguyên nhân: nhánh v2 của `logical_delete` chỉ bỏ file khi mọi dòng trong file đều bị xóa. File có lẫn dòng còn sống thì engine chỉ ghi position delete, file vẫn được snapshot hiện tại tham chiếu nên không bao giờ thành orphan.
- **Đánh đổi:** tách file thì xóa vật lý được sạch, nhưng mỗi commit lại sinh thêm file nhỏ và metadata (bài toán small files). Ngoài ra cách này phải biết trước dòng nào sẽ bị thu hồi.
- **Production:** Iceberg thật không tách file theo kiểu đoán trước. Bảng dùng copy-on-write thì ghi lại file mới không chứa dòng bị xóa. Bảng dùng merge-on-read thì chạy `rewrite_data_files` / `rewrite_position_delete_files` (compaction, gộp luôn file nhỏ), sau đó `expire_snapshots` rồi `remove_orphan_files` (có ngưỡng `older_than`). Ở v3, deletion vector (Puffin) cũng chỉ đánh dấu dòng, phải rewrite thì dữ liệu mới mất. Engine lab mô phỏng bằng JSON và xóa orphan ngay lập tức.


## 5. Khó khăn và cách xử lý

1. **Lệch phiên bản dependency.** Python toàn cục có `numpy 2.5.5 / pytest 9.2.0`, khác bản ghim `2.0.2 / 8.4.2`. Tái hiện: `python -c "import numpy, pytest; print(numpy.__version__, pytest.__version__)"`. Sửa: tạo `.venv` rồi `pip install -r lab/config/requirements.txt`. Kiểm tra: trong `.venv` in ra `2.0.2 8.4.2`, chạy lại các bộ test đều pass.
2. **Log PowerShell 5.1 bị lỗi.** `Tee-Object` ghi file UTF-16, còn `2>&1` bọc stderr thành `NativeCommandError`. Sửa: lưu log bằng `tee` trong Git Bash. Kiểm tra: log là UTF-8 và dòng cuối đúng kết quả pytest.
3. **M3 fail khi gộp file (thí nghiệm ở mục 4).** `physical_file_exists_after_orphan_cleanup = True` vì engine ghi position delete thay vì bỏ file. Sửa: hoàn tác về hai lần append riêng. Kiểm tra: `-k m3` 2/2 pass, `check_frozen.py` OK.

## 6. Tự đánh giá và sử dụng AI

| CP | Điểm tối đa | Trạng thái | Bằng chứng |
|---|---:|---|---|
| M1 | 25 | Đạt | 2/2 test m1, run_manifest.json |
| M2 | 10 | Đạt | 1/1 test m2 |
| M3 | 25 | Đạt | 2/2 test m3 |
| M4 | 25 | Đạt | 2/2 test m4 |
| M5 | 15 | Đạt | 1/1 test m5 |
| S1 | +5 | Đạt | 2/2 test stretch |

Sử dụng AI: Claude Code (VS Code) và Claude. Dùng để viết code cho 7 TODO trong `template.py`, tạo `.venv`, chạy test và lưu log, lấy số liệu, gợi ý thí nghiệm và soạn nháp báo cáo. Tự kiểm chứng bằng cách đọc lại từng hàm và đối chiếu với engine, tự chạy lại toàn bộ test, tự làm thí nghiệm ở mục 4 rồi hoàn tác cho test xanh lại.

## 7. Tài liệu tham khảo

- Đề bài trong repo: [docs/student_guide.md](../../docs/student_guide.md), [docs/exercises.md](../../docs/exercises.md), [docs/RUBRIC.md](../../docs/RUBRIC.md).
- [docs/references/README.md](../../docs/references/README.md) và [iceberg_duckdb_reference.sql](../../docs/references/duckdb/iceberg_duckdb_reference.sql) (đối chiếu cú pháp time travel của DuckDB Iceberg).
- Engine [lab/src/lakehouse_engine.py](../../lab/src/lakehouse_engine.py) (đọc để hiểu cơ chế snapshot, delete, expire, orphan cleanup).
