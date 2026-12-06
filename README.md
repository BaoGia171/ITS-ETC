# ITS-ETC
Kho làm việc nhóm tiểu luận ITS — phân tích và so sánh các công nghệ nhận diện phương tiện trong hệ thống ETC.

## Bản tổng hợp trên main

Nhánh `main` tổng hợp các phần đã có trên TV1–TV5. Các nhánh thành viên được giữ lại cùng lịch sử đóng góp.

| Thành viên | Vị trí code | Phần mô phỏng |
|---|---|---|
| TV1 | `TV1/mo_phong_rfid.py` | 6.2 - RFID |
| TV2 | `TV2/tao_du_lieu.py` | 6.1 - Dữ liệu chung |
| TV3 | `TV3_ITS/mo_phong_anpr.py` | 6.3 - ANPR |
| TV4 | `mo_phong_phoi_hop.py` | 6.4 - Phối hợp |
| TV5 | `tong_hop_ket_qua.py` | 6.5 - Tổng hợp, biểu đồ |

## Chạy chương 6

Chạy các lệnh sau tại thư mục gốc của repo, theo đúng thứ tự. Cần Python 3.10 trở lên.

```bash
python -m pip install pandas matplotlib
python TV2/tao_du_lieu.py
python TV1/mo_phong_rfid.py --xe-dang-ky TV2/du_lieu/xe_dang_ky.csv --luot-xe TV2/du_lieu/luot_xe.csv --output ket_qua_rfid.csv
python TV3_ITS/mo_phong_anpr.py --xe-dang-ky TV2/du_lieu/xe_dang_ky.csv --luot-xe TV2/du_lieu/luot_xe.csv --output ket_qua_anpr.csv
python mo_phong_phoi_hop.py --luot-xe TV2/du_lieu/luot_xe.csv --rfid ket_qua_rfid.csv --anpr ket_qua_anpr.csv
python -c "import shutil; shutil.copyfile('TV2/du_lieu/luot_xe.csv', 'luot_xe.csv')"
python tong_hop_ket_qua.py --data-dir .
```

Phần 6.5 sử dụng dữ liệu chung TV2 và đối chiếu kết quả với các file do TV1, TV3, TV4 tạo ra. Hai bảng CSV tổng hợp và biểu đồ được lưu tại thư mục gốc.

## Kiểm thử

```bash
python -m unittest discover -s TV1/test -v
python -m unittest discover -s TV3_ITS/tests -v
python -m unittest discover -s . -p test_phoi_hop.py -v
```

Trên bộ dữ liệu 12 lượt: RFID và ANPR đều có 5 lượt đúng tự động, 3 chấp nhận sai, 4 chuyển xác minh; phối hợp có 2 lượt đúng tự động, 1 chấp nhận sai, 9 chuyển xác minh. Đây là kết quả trên dữ liệu giả lập, không phải độ chính xác thực tế của thiết bị.
