# swrp10 — Notebook bài học SWRP 10 "Advanced Robotics and Data Analytics"

Chương trình mẫu Python của khoá **SWRP 10** (các bài M1–M3, M6–M7), mỗi hoạt động là **một notebook**, kèm dữ liệu
ngay trong thư mục của bài. Học sinh mở là chạy được, **không phải chép code từ liên kết hay tự tải tệp `.csv` lên**
như hướng dẫn cũ trong khoá. Chạy được trong **PNote Lite** (trình duyệt, `litenote.pythaverse.space`) và trên
**PNote Server**. Pythaverse2026#674.

## Các thư mục

| Thư mục | Bài | Notebook | Dữ liệu đi kèm |
|---|---|---|---|
| `M1-python-co-ban/` | M1 L1–L6: print, input, vòng lặp, hàm, lớp | 24 | không cần |
| `M2-pandas-va-bieu-do/` | M2 L1–L6: DataFrame, đọc CSV/Excel, loc/iloc, biểu đồ, bảng điều khiển Panel | 26 | `SampleWork.xlsx`, `intro_data.csv`, `health_statistics.csv`, `health_statistics_new.xlsx`, `nba.csv`, `Call-Center-Sentiment-Sample-Data.xlsx`, `sample_sales_data.xlsx` |
| `M3-hoc-may/` | M3 L4: dự đoán giá nông sản (LinearRegression, ipywidgets) | 4 | `crop_prices.csv` |
| `M6-M7-du-lieu-cam-bien/` | M6 L3 con quay, M7 L3 âm thanh: vẽ và tìm đỉnh từ CSV | 4 | **dữ liệu của học sinh** (tệp tự ghi từ Serial Monitor; tải lên cùng thư mục) |

Tên notebook giữ nguyên tên tệp gốc (ví dụ `M2L3_Activity-2.ipynb`, kể cả lỗi chính tả `M1L5_Practce-Activity-1`) để
giáo viên dò theo hướng dẫn trong khoá.

## Mỗi notebook gồm
1. Một ô giới thiệu: bài, nguồn (tệp gốc, commit), những gì đã sửa, cách chạy.
2. Với bài cần `openpyxl` (đọc Excel), `ipywidgets` hay `panel`: **một ô cài đặt chỉ chạy trong PNote Lite**
   (`piplite`, tải từ PyPI qua trình duyệt). Trên PNote Server ô đó không làm gì, vì máy chủ đã có sẵn.
3. Code của bài, nguyên văn. Bài có phần "Section" thì mỗi phần là một ô.

## Đã sửa so với bản gốc (chỉ những điểm này)
- `!pip install ...` / `pip install ...` thành chú thích (ô cài đặt ở trên làm việc đó trong PNote Lite).
- `M3L4_Activity-2`, `M3L4_Practice-Activity-2`: `freq='M'` thành `freq=pd.offsets.MonthEnd()`. pandas 3 không còn nhận
  `'M'`, nên bản gốc **báo lỗi**; cách viết mới chạy trên mọi pandas từ 1.x đến 3.
- Xuống dòng CRLF thành LF (cả trong các tệp `.csv`). Phần còn lại giữ nguyên, kể cả các dòng `file_path = '/mnt/data/...'` không dùng tới.

## Không có trong thư mục này (và vì sao)
| Bài | Vì sao | Dùng ở đâu |
|---|---|---|
| M3 L1 (TensorFlow), M3 L2 (yfinance), M3 L3 (dự đoán giá cổ phiếu, LSTM) | TensorFlow và việc tải dữ liệu Yahoo **không chạy trong trình duyệt**; M3L3 bản gốc còn lỗi với yfinance hiện tại | PNote Server (sẽ có bản riêng sau) |
| M3 L4 Activity 2.1 | tệp `crop_prices_new.csv` không có trong kho nguồn | thêm khi có tệp |
| Các bài C++ (M4–M7, Leanbot) | không phải Python | Leanbot IDE (ide.pythaverse.space) |

`M2L6_Practice-Activity-2` đọc `sample_data.xlsx`, tệp do `M2L6_Practice-Activity-1` tạo: chạy bài 1 trước, trong
cùng thư mục. Trên PNote Server, `samples/` chỉ đọc, nên hãy sao chép thư mục sang chỗ của bạn trước (xem README gốc).

## Dữ liệu
Lấy nguyên văn từ kho nguồn. Tên người trong `intro_data.csv`, `SampleWork.xlsx`, `health_statistics*` và
`sample_sales_data.xlsx` là tên mẫu bịa. `nba.csv` là bảng cầu thủ NBA mùa 2015–16 công khai (tên, đội, lương) thường
dùng để dạy pandas. Không có dữ liệu học sinh.

## Đã kiểm tra (2026-12-12)
Cả 58 notebook chạy hết các ô trên CPython với **pandas 3**, matplotlib, scikit-learn, openpyxl, ipywidgets và panel.
`input()` được trả lời "5". M6/M7 dùng một tệp CSV bịa (3 trục). `M2L6_Practice-Activity-2` chỉ chạy sau bài 1, như
đã ghi ở trên. **Trong PNote Lite (Pyodide):** kiểm tra trên `litenote-qa` sau khi bản build Lite có thư mục này.
Kết quả ghi vào Pythaverse2026#674.

## Nguồn
PGit `ptvswrp/SWRP10_All`, commit `f3a300e` (2025-10-03). Bản chuyển đổi do `infra` lưu công cụ (xem PR của
Pythaverse2026#674); muốn làm lại thì chạy công cụ đó trên một bản sao mới của kho nguồn.
