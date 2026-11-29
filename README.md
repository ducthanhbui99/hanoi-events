# Hanoi Events

Static website hiển thị sự kiện Hà Nội trên **Map + List**, deploy bằng GitHub Pages.

## Kiến trúc

Repository hiện tách thành 3 file chính:

- `index.html` — giao diện, bộ lọc ngày, bản đồ và logic hiển thị.
- `events.json` — danh sách sự kiện; đây là file cần cập nhật thường xuyên.
- `locations.json` — thư viện địa điểm → latitude/longitude; tọa độ được tái sử dụng giữa các tuần.

Website tải `events.json` và `locations.json` khi mở trang, sau đó ghép tọa độ vào event bằng tên địa điểm.

## Dataset hiện tại

Xem metadata trong `events.json` và `locations.json` để biết số liệu mới nhất. Các event chưa có tọa độ vẫn xuất hiện trong danh sách.

## Quy tắc ngày

- Có ngày bắt đầu và kết thúc: sự kiện tồn tại trong toàn bộ khoảng ngày, tính cả hai đầu.
- Chỉ có ngày bắt đầu: sự kiện tồn tại từ ngày bắt đầu trở đi.
- Chỉ có ngày kết thúc: sự kiện tồn tại đến hết ngày kết thúc.
- Không có cả ngày bắt đầu và kết thúc: sự kiện luôn tồn tại.

## Category

Dữ liệu dùng 4 nhóm:

1. Triển lãm & Trưng bày
2. Trình diễn
3. Trải nghiệm, giao lưu
4. Tọa đàm, workshop, trao đổi

Category hiện không phải là filter trên giao diện nhưng vẫn được lưu trong `events.json`.

## Nguồn dữ liệu master

Google Sheet:
https://docs.google.com/spreadsheets/d/1ZRB-PNCzlr3oUZLuDVxXnS4odvZ5Vzp0u4cA-t8lpz8/edit?usp=sharing

- Sheet sự kiện: `Events`
- Sheet địa điểm: `Locations`
- Sheet lịch sử: `Archive` (không publish lên website)
- Output tương ứng: `events.json` và `locations.json`
- Google Sheet này là source of truth cho các lần publish hàng tuần.
## Lệnh: Publish Hanoi Events

Khi người dùng yêu cầu "Publish Hanoi Events", thực hiện theo thứ tự:

1. Đọc source-config.json và Google Sheet master trực tiếp. Xác định ngày chạy theo múi giờ Asia/Ho_Chi_Minh.
2. Kiểm tra header Events, Archive và Locations; đọc tất cả dòng dữ liệu. Tạo Archive nếu chưa có, với cùng header Events.
3. Chọn mọi dòng Events có End Date hợp lệ và nhỏ hơn ngày chạy. Giữ lại ngày kết thúc bằng ngày chạy, ngày tương lai và End Date trống (kể cả recurrence). Không suy diễn ngày kết thúc từ Start Date. Báo lỗi ngày không hợp lệ.
4. Append các dòng hết hạn vào Archive theo thứ tự gốc, giữ dữ liệu, kiểu ngày, link, định dạng; không ghi đè lịch sử. Kiểm tra nội dung đã sao chép và nguồn chưa thay đổi trước khi xóa các dòng nguồn từ dưới lên. Nếu lần trước gián đoạn, đối chiếu Archive để tránh append trùng; không xóa dữ liệu khi chưa xác minh bản sao.
5. Đọc lại Events và Archive, xác minh số dòng được bảo toàn và không còn End Date trước ngày chạy trong Events.
6. Generate events.json chỉ từ Events còn lại; giữ recurrence, ngày, giờ, status. Blank Status = Active; loại Cancelled/Canceled/Hidden khỏi website. Giữ category cũ khi phù hợp, tự phân nhóm nếu trống. Validate ngày, recurrence, duplicate và venue. Generate locations.json từ toàn bộ Locations, không xóa thư viện tọa độ cũ.
7. Fetch SHA hiện tại, commit hai JSON lên main; giữ nguyên index.html. Kiểm tra nội dung sau commit và báo số archived, remaining, published, mapped/unmapped, recurrence, lỗi và commit SHA.

Đây là quy trình cho lệnh chat, không phải job tự chạy theo lịch. Archive chỉ lưu trong Google Sheet, không export công khai. Website ghép tọa độ theo venue.

## Chạy local

Do website dùng `fetch()` để đọc JSON, không nên mở trực tiếp bằng `file://`.

Chạy local server:

```bash
python -m http.server 8000
```

Sau đó mở:

`http://localhost:8000`

## Stack

- HTML/CSS/JavaScript thuần
- CARTO Voyager raster basemap
- GitHub Pages
- Không có backend/database
