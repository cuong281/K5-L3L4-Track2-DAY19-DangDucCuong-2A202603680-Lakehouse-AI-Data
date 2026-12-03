# Báo cáo cá nhân — Lab 19: Lakehouse & AI Data Management,

## 1. Thông tin

- Họ và tên: Đặng Đức Cường
- MSSV: 2A202603680
- Lớp: K5-L3L4-Track2
- Repo bài nộp: https://github.com/cuong281/K5-L3L4-Track2-DAY19-DangDucCuong-2A202603680-Lakehouse-AI-Data
- Commit được nộp: `75c63c143de2f704229a0be6c0bfbfdcce6d5c21`
- Python, hệ điều hành và phiên bản dependency thực tế:
  - Python 3.11.9 (môi trường ảo `.venv`)
  - Hệ điều hành: Microsoft Windows 11 Pro, build 10.0.26300
  - Dependency theo `lab/config/requirements.txt`: numpy==2.0.2, pytest==8.4.2
  - Gói phụ thuộc kèm theo (`pip freeze`): colorama==0.4.6, iniconfig==2.3.1, packaging==26.4, pluggy==1.7.0, Pygments==2.21.0

## 2. Tóm tắt cách làm

Toàn bộ 7 TODO được cài đặt trong `lab/src/template.py`, chạy trên engine mô phỏng `lakehouse_engine` (catalog cục bộ, dữ liệu lưu dạng JSON/JSONL).

- **Ghim run manifest:** `build_run_manifest` tạo một hợp đồng tái lập gồm `run_id`, `table`, `snapshot_id`, `model_id`, `dimension`, `prompt_version`, `index_version`. Manifest được ghi ra đĩa (`run_manifest.json`) ngay sau khi commit corpus v1, sau đó được đọc lại từ đĩa để time-travel, thay vì dùng biến trong bộ nhớ — đúng tinh thần "tái hiện câu trả lời cũ chỉ từ manifest".
- **Đọc snapshot:** dùng `table.read_rows(snapshot_id=...)` cho dữ liệu lịch sử và `table.read_rows()` cho bản mới nhất; kiểm tra `current_snapshot_id` sau khi đọc để chứng minh time travel là thao tác chỉ đọc, không rollback bảng.
- **Xóa logic và xóa vật lý:** `logical_delete` chỉ tạo snapshot mới ẩn chunk; file dữ liệu vẫn nằm trên đĩa. `expire_snapshots(keep_last=1)` xóa metadata snapshot cũ (không đọc lại được) nhưng chưa xóa file; chỉ `remove_orphan_files()` mới xóa file vật lý không còn được tham chiếu.
- **Cập nhật vector theo content hash:** `reembed_incremental` dùng khóa ghép `(chunk_hash, model_id, dimension)`; chỉ gọi embedder cho khóa chưa tồn tại và giữ lại toàn bộ hàng vector cũ để vector 64d và 128d cùng tồn tại trong giai đoạn cutover.
- **Partition pruning:** bảng có spec `bucket(4, depot_id)` + `truncate(2, region)`, ghi mỗi depot thành một commit riêng để mỗi depot có một data file với partition summary riêng, sau đó dùng `explain_pruning`.

Checkpoint đã hoàn thành: M1, M2, M3, M4, M5 (core) và Stretch S1.

Giới hạn của môi trường mô phỏng:

- Engine lưu dữ liệu bằng JSON/JSONL, không có Parquet. Manifest của mỗi data file chỉ ghi partition summary, `record_count` và `min_chunk_id`/`max_chunk_id`, không có thống kê cột đầy đủ như Iceberg thật; pruning trong lab chỉ dựa trên partition summary.
- Catalog là file `catalog.json` cục bộ. Engine có mô phỏng commit nguyên tử: kiểm tra phiên bản trước khi commit (compare-and-swap), khóa writer cục bộ và thay catalog bằng `os.replace`. Đây chỉ là cơ chế trên filesystem cục bộ, không phải catalog dịch vụ như REST/Glue/Nessie.
- "Puffin deletion vector" ở S1 chỉ là sidecar JSON mô phỏng, không phải file Puffin nhị phân (roaring bitmap).
- `DeterministicMrlEmbedder` sinh vector từ hash của văn bản: ổn định và tái lập được, nhưng không mang ngữ nghĩa — hai câu cùng nghĩa khác chữ sẽ có vector không liên quan. Vì vậy lab chỉ kiểm chứng được quy trình (số lần gọi, số hàng, sự cùng tồn tại của các dimension), không đánh giá được chất lượng truy hồi.

## 3. Kết quả và bằng chứng

- Code: [`../../lab/src/template.py`](../../lab/src/template.py)
- Log và manifest trong [`../../lab/results`](../../lab/results):
  - `lab/results/pytest-core.txt` — 8 test core (M1–M5), tạo bằng
    `python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch" 2>&1 | tee lab/results/pytest-core.txt`
  - `lab/results/pytest-edge.txt` — test biên và FROZEN, tạo bằng
    `python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q 2>&1 | tee lab/results/pytest-edge.txt`
  - `lab/results/pytest-stretch.txt` — 2 test stretch S1, tạo bằng
    `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q 2>&1 | tee lab/results/pytest-stretch.txt`
  - `lab/results/run_manifest.json` — manifest do `run_time_travel_proof` tạo, chép nguyên trạng theo lệnh trong `docs/student_guide.md`
- Trước khi chạy test: `python lab/tools/check_frozen.py` → `FROZEN OK: 17/17 protected files match.`
- Smoke run `python lab/src/template.py` chỉ in ra console, không lưu thành file log.

### M1 — Time Travel và Run Manifest

- Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q`
- Commit: `75c63c143de2f704229a0be6c0bfbfdcce6d5c21` · Log: `lab/results/pytest-core.txt`, `lab/results/run_manifest.json`

Hành vi quan sát được:

- Sau khi commit corpus v1 → `snap_v1`, manifest ghim `snapshot_id = snap_v1` được ghi vào `run_manifest.json`.
- Cập nhật v2 bằng `replace_rows_by_key(..., key_field="chunk_id")` → `snap_v2`, trong đó POL-COD-01 đổi phí COD từ 1.5% lên 2.0%.
- Đọc lại manifest từ đĩa và time-travel về `snap_v1`: `historical_cod_text` của `CHUNK-COD-01A` chứa 1.5%.
- Đọc latest: `latest_cod_text` chứa 2.0%.
- `current_snapshot_after_time_travel == snap_v2` → `read_did_not_rollback = True`.

Giải thích: Time travel chỉ chọn snapshot để đọc, không đổi con trỏ current snapshot của bảng. Nhờ manifest ghim `snapshot_id` cùng model/dimension/prompt/index version, có thể dựng lại chính xác đầu vào index của câu trả lời cũ dù corpus đã đổi. `historical_chunk_hashes` cho phép so khớp từng chunk với vector đã lưu.

### M2 — Direct Path và Catalog

- Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -k m2 -q`
- Commit: `75c63c143de2f704229a0be6c0bfbfdcce6d5c21` · Log: `lab/results/pytest-core.txt`

Hành vi quan sát được:

- `DirectPathTableReader(table.metadata_path)` đọc được 8 dòng (`direct_read_count = 8`).
- Gọi `direct.write_rows(...)` ném `PermissionError` → `direct_write_blocked = True`.
- Ghi `CHUNK-M2-01` qua `catalog.load_table(...).append_rows(...)` → bảng có 9 dòng (`catalog_count_after_write = 9`), snapshot mới lớn hơn snapshot trước và là current snapshot → `catalog_snapshot_advanced = True`.

Giải thích: Đọc trực tiếp theo đường dẫn metadata là cách đọc nhanh, không cần catalog, nhưng không có cơ chế cập nhật con trỏ metadata nguyên tử nên phải chỉ đọc. Mọi ghi phải đi qua catalog (control plane) để snapshot tiến lên một cách nhất quán. Lưu ý: reader direct path giữ metadata cũ, nên sẽ không thấy dòng thứ 9 nếu không trỏ lại vào metadata mới.

### M3 — Delete-But-Still-There

- Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -k m3 -q`
- Commit: `75c63c143de2f704229a0be6c0bfbfdcce6d5c21` · Log: `lab/results/pytest-core.txt`

Hành vi quan sát được:

| Giai đoạn | Latest có CHUNK-RECALL-01? | Đọc được snapshot cũ? | File thu hồi trên đĩa? |
|---|---|---|---|
| Sau `logical_delete` | Không (`present_in_latest = False`) | Có (`present_in_prior_snapshot = True`) | Có (`physical_file_exists_after_delete = True`) |
| Sau `expire_snapshots(keep_last=1)` | Không | Không — đọc `snap_before_delete` ném `KeyError` | Vẫn còn (`physical_file_exists_after_expire_before_orphan = True`) |
| Sau `remove_orphan_files()` | Không | Không | Không (`physical_file_exists_after_orphan_cleanup = False`) |

Smoke run in ra: `exists_after_delete=True | exists_after_purge=False`.

Giải thích: Xóa logic chỉ là một commit mới không còn tham chiếu chunk. Dữ liệu vẫn truy cập được qua time travel và vẫn nằm trên đĩa. Expire chỉ cắt metadata snapshot, nên API qua catalog không đọc được snapshot cũ nữa nhưng file vẫn còn — ai có đường dẫn file vẫn đọc được. Chỉ sau orphan cleanup, file mới thực sự bị xóa. Với yêu cầu thu hồi tài liệu (recall) hay quyền được xóa dữ liệu, phải chạy cả hai bước.

### M4 — Hash-Keyed Incremental Re-Embed

- Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -k m4 -q`
- Commit: `75c63c143de2f704229a0be6c0bfbfdcce6d5c21` · Log: `lab/results/pytest-core.txt`

Hành vi quan sát được:

- Lần 1 (v1, dim 64, chưa có vector): 8 lần gọi embedder.
- Lần 2 (v2, dim 64): 2 lần gọi — chỉ 2 chunk có nội dung đổi nên có `chunk_hash` mới.
- Lần 3 (v2, dim 128 — cutover MRL): 8 lần gọi, vì khóa có `dimension = 128` chưa tồn tại.
- Tổng 18 hàng vector (8 + 2 + 8); `has_both_dim64_and_dim128 = True`.

Giải thích: Khóa ghép `(chunk_hash, model_id, dimension)` bảo đảm chỉ trả chi phí embed cho nội dung mới hoặc cấu hình model/dimension mới. Danh sách kết quả bắt đầu từ `list(existing_embeddings)` chứ không phải `[]`, nên vector cũ (kể cả của 2 chunk đã đổi nội dung) vẫn còn — cần thiết để các run manifest cũ vẫn tái lập được và để chuyển đổi 64d→128d mà không có thời điểm gián đoạn.

### M5 — Partition Pruning

- Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -k m5 -q`
- Commit: `75c63c143de2f704229a0be6c0bfbfdcce6d5c21` · Log: `lab/results/pytest-core.txt`

Hành vi quan sát được:

- Bảng `logix.policy_chunks_partitioned` với `bucket(4, depot_id)` + `truncate(2, region)`, ghi mỗi depot (HN-CG, HN-DD, SG-Q1, DN-HC) thành một commit → 4 data file (`total_files = 4`).
- `explain_pruning(region_prefix="HN", depot_id="HN-CG")`: `files_scanned = 1`, `files_pruned = 3` — chỉ quét file của HN-CG. File HN-DD cùng tiền tố vùng `HN` nhưng vẫn bị bỏ qua vì depot rơi vào bucket khác.
- `matched_chunk_ids = ["CHUNK-COD-01A", "CHUNK-COD-01B"]`.

Giải thích: `truncate(2, region)` gom các region bắt đầu bằng HN vào cùng giá trị partition; `bucket(4, depot_id)` băm depot vào 4 bucket. Planner so điều kiện lọc với partition summary của từng file và bỏ qua file không khớp mà không cần mở file. Việc ghi mỗi depot một commit là cần thiết: nếu ghi cả 8 chunk trong một commit, chỉ có 1 file và không có gì để cắt bỏ.

### Stretch S1: v2→v3 (tùy chọn, +5)

Đã làm. Điểm +5 tính riêng ngoài 100 điểm core.

- Lệnh kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q` (2 test stretch)
- Commit: `75c63c143de2f704229a0be6c0bfbfdcce6d5c21` · Log: `lab/results/pytest-stretch.txt`

Hành vi quan sát được:

- Bảng format v2 với 8 chunk → `snap_v2`; `upgrade_to_v3()` → `format_version_after_upgrade = 3`.
- `logical_delete(["CHUNK-SLA-04B"])` → `snap_v3`; engine ghi sidecar JSON `puffin/dv-*.json` mô phỏng deletion vector → `puffin_dv_created = True`.
- Time travel: snapshot v2 có 8 dòng, snapshot v3 có 7 dòng.
- Mọi dòng ở cả hai snapshot đều có `_row_id` → `row_ids_present = True`.

Giải thích: Nâng cấp format không viết lại dữ liệu cũ; snapshot tạo dưới v2 vẫn đọc được sau khi bảng lên v3. Ở v3, xóa được biểu diễn bằng deletion vector trỏ vào row ID thay vì position-delete file. Ở đây chỉ là sidecar JSON mô phỏng, không phải file Puffin thật.

## 4. Quyết định kỹ thuật

**Quyết định:** dùng khóa ghép `(chunk_hash, model_id, dimension)` cho re-embed và giữ lại toàn bộ hàng vector cũ (append-only), thay vì khóa theo `chunk_id` và ghi đè.

- **Đầu vào:** danh sách chunk (có hoặc chưa có `chunk_hash` — nếu thiếu thì tự tính bằng `compute_chunk_hash`), danh sách vector hiện có, embedder, `model_id`, `dimension`.
- **Đầu ra:** danh sách vector = toàn bộ vector cũ + vector mới cho các khóa chưa có. Mỗi hàng ghi `chunk_id`, `chunk_hash`, `model_id`, `dimension`, `vector`.
- **Tác động lên kết quả:** đây chính là lý do M4 ra 8 / 2 / 8 và 18 hàng. Nếu khóa theo `chunk_id`, lần 2 sẽ không phát hiện được chunk đổi nội dung (hoặc phải embed lại cả 8); nếu bắt đầu từ `[]`, sẽ mất vector 64d khi chuyển sang 128d và `has_both_dim64_and_dim128` sẽ là False.
- **Đánh đổi:**
  - Ưu: tiết kiệm chi phí embed; vector của snapshot cũ vẫn còn để tái lập run manifest; cutover dimension/model không cần dừng dịch vụ.
  - Nhược: số hàng tăng dần theo thời gian (18 hàng cho 8 chunk); cần chính sách dọn vector không còn được manifest nào tham chiếu, tương tự expire + orphan cleanup ở M3. Hai chunk khác `chunk_id` nhưng trùng nội dung sẽ dùng chung khóa và chỉ được embed một lần, nên hàng vector giữ `chunk_id` của chunk xuất hiện đầu tiên.
- **Production và mô phỏng:** trong production, khóa này thường là primary key của bảng embedding (ví dụ bảng Iceberg/Delta hoặc collection của vector DB) và việc ghi dùng `MERGE INTO ... WHEN NOT MATCHED THEN INSERT`. Trong lab, đây chỉ là set Python trong bộ nhớ và danh sách dict; embedder dựa trên hash nên vector không có ý nghĩa ngữ nghĩa.

## 5. Khó khăn và cách xử lý

Phần code không gặp lỗi kỹ thuật đáng kể: mỗi milestone đều đạt test ngay ở lần chạy đầu tiên sau khi cài đặt (`-k m1` → `-k "m1 or m2"` → … → toàn bộ core), và `check_frozen.py` luôn báo FROZEN OK. Các vấn đề thực tế gặp phải nằm ở cấu trúc repo, bằng chứng và báo cáo:

1. **File báo cáo nằm sai thư mục.**
   - Tái hiện: `git status` báo `report/individual/MSSV_HoTen.md` bị xóa, trong khi file báo cáo lại nằm ở `report/individual/report/individual/` (thư mục bị lồng thêm một cấp).
   - Sửa: chuyển file về `report/individual/` và xóa hai thư mục rỗng thừa.
   - Kiểm tra lại: thư mục `report/individual/` chỉ còn đúng một file báo cáo.
2. **Tên file báo cáo thiếu tiền tố MSSV.**
   - Tái hiện: file đặt tên `202603680_DangDucCuong.md`, không khớp MSSV `2A202603680` trong tên repo.
   - Sửa: đổi tên thành `2A202603680_DangDucCuong.md`.
   - Kiểm tra lại: tên file báo cáo và tên repo dùng cùng một MSSV.
3. **Encoding của log khi lưu bằng PowerShell.**
   - Vấn đề: `Tee-Object` của Windows PowerShell 5.1 ghi file mặc định dạng UTF-16, dễ hiển thị lỗi khi xem trên GitHub.
   - Xử lý: lưu log bằng `tee` trong Git Bash (lệnh dành cho Bash trong `docs/student_guide.md`), chạy bằng Python của `.venv`.
   - Kiểm tra lại: ba file `pytest-*.txt` là văn bản thường, đọc được bình thường.
4. **Bản nháp báo cáo dẫn sai bằng chứng và mô tả sai engine.**
   - Tái hiện: bản nháp dẫn tới `lab/results/smoke_run.log` và `lab/results/pytest.log` (không tồn tại), ghi lệnh `pytest -v -k ...` không phải lệnh đã dùng, ghi M5 theo mốc của đề (`files_pruned >= 2`) thay vì số thật, và cho rằng engine không có manifest list hay cơ chế commit có kiểm tra phiên bản.
   - Sửa: đối chiếu với nội dung thật của `lab/results/` và `lab/src/lakehouse_engine.py`; sửa đường dẫn log, lệnh kiểm tra, số liệu M5 (quét 1, bỏ qua 3) và phần giới hạn mô phỏng.
   - Kiểm tra lại: mọi file log được nhắc trong mục 3 đều có trong `lab/results/`, mọi con số khớp output khi chạy.

## 6. Tự đánh giá và sử dụng AI

### Đối chiếu với docs/RUBRIC.md

| CP | Nội dung | Trạng thái | Bằng chứng |
|---|---|---|---|
| M1 | Time travel + run manifest | Đạt | 1.5% ở snapshot cũ, 2.0% ở latest, `read_did_not_rollback = True` |
| M2 | Direct path vs catalog | Đạt | 8 dòng, ghi direct bị chặn, catalog 9 dòng, snapshot tiến lên |
| M3 | Delete-but-still-there | Đạt | Bảng 3 giai đoạn ở mục 3 |
| M4 | Hash-keyed re-embed | Đạt | 8 / 2 / 8 lần gọi, 18 hàng, có cả 64d và 128d |
| M5 | Partition pruning | Đạt | 4 file, quét 1, bỏ qua 3, đúng 2 chunk COD |
| S1 | v2→v3 (+5) | Đạt | 8/7 dòng, `_row_id`, sidecar `dv-*.json` |

Phần chưa đạt / hạn chế: chưa đo hiệu năng hay chất lượng truy hồi (embedder không có ngữ nghĩa); chưa thử commit đồng thời qua catalog; chưa chạy trên Iceberg thật (PyIceberg/Spark) để đối chiếu.

### Sử dụng AI

**Công cụ:** Claude Code (Anthropic), dùng qua extension trong VS Code.

**Mục đích sử dụng:**

- Đối chiếu bản tóm tắt yêu cầu bài lab với `README.md`, `docs/RUBRIC.md`, `docs/CHECKPOINTS.md`, `docs/SUBMISSION.md` và bộ test.
- Chạy `check_frozen.py`, các test theo từng milestone, smoke run, và tạo các file bằng chứng trong `lab/results/` (`run_manifest.json`, `pytest-core.txt`, `pytest-edge.txt`, `pytest-stretch.txt`).

**Cách kiểm chứng:**

- Kết quả test lấy từ lần chạy thật, ghi thẳng vào log bằng `tee`, không sửa tay: core 8 passed, edge 20 passed, stretch 2 passed; `check_frozen.py` báo `FROZEN OK: 17/17`.
- Không sửa engine, dữ liệu, test hay cấu hình; chỉ sửa `lab/src/template.py`, báo cáo và `lab/results/`.
- Các con số trong mục 3 được đối chiếu với output khi chạy từng hàm (M3, M4, M5 in kết quả chi tiết) và với các file trong `lab/results/`.
- Tự đọc lại từng hàm trong `template.py` và đối chiếu với `lakehouse_engine.py` để hiểu engine làm gì ở mỗi bước:
  - M1: `replace_rows_by_key` tạo snapshot mới, còn `read_rows(snapshot_id=...)` không đổi `current_snapshot_id`.
  - M3: `expire_snapshots` chỉ xóa metadata, `remove_orphan_files` mới xóa file.
  - M4: `call_count` của embedder chỉ tăng khi gặp khóa `(chunk_hash, model_id, dimension)` mới.
- Tự chạy lại `python lab/src/template.py` và `pytest` từng milestone. Mình so output với log trong `lab/results/` để chắc rằng kết quả lặp lại được, không phụ thuộc lần chạy.
- Thử làm sai có chủ đích để thấy test bắt lỗi rồi hoàn tác:
  - M4: khởi tạo `result = []` thì `total_embedding_rows` không còn là 18 và mất vector 64d.
  - M5: ghi cả 8 chunk trong một lần `append_rows` thì không còn file nào bị bỏ qua.
- Mở trực tiếp thư mục warehouse tạm và file `run_manifest.json` để xem snapshot, data file và sidecar `dv-*.json` thật sự được tạo ra.

Không dùng AI để sửa log hay tạo số liệu không chạy ra.

## 7. Tài liệu tham khảo

- Tài liệu và đề bài Lab 19 của khóa học (README, `docs/RUBRIC.md`, docstring trong `lab/src/template.py`).
- Apache Iceberg — Table Spec (format v2/v3, snapshot, deletion vector, row lineage): https://iceberg.apache.org/spec/
- Apache Iceberg — Maintenance (expire snapshots, remove orphan files): https://iceberg.apache.org/docs/latest/maintenance/
- Apache Iceberg — Partitioning (bucket, truncate transform): https://iceberg.apache.org/docs/latest/partitioning/
