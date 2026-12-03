---
title: Kết nối agent với MCP và làm việc với server15
sidebar_position: 2
last_update:
  date: "2026-11-16"
  author: vuhoang001
---

# Kết nối agent với MCP và làm việc với server15

Tài liệu dùng cho đồng nghiệp cần kết nối một trợ lý AI (agent) với MCP của AnalytiX, rồi giao việc phân tích dữ liệu trên **server15**. Quản trị viên cần bật dịch vụ MCP trước; xem [Bật dịch vụ MCP](./bat-mcp.md).

## 1. Thông tin cần xin từ quản trị viên

Trước khi cấu hình agent, cần có:

- Địa chỉ MCP đầy đủ, thường có dạng `https://<may-chu>/mcp` hoặc `http://127.0.0.1:5008/mcp`.
- Cách xác thực và thông tin đăng nhập/token nếu server yêu cầu.
- Tên MCP muốn hiện trong agent, ví dụ `server15`.
- Quyền AnalytiX được cấp cho tài khoản MCP. MCP chỉ thấy những gì tài khoản đó được phép thấy.

Không dùng địa chỉ localhost nếu agent chạy trên máy khác: `127.0.0.1` luôn trỏ về chính máy đang chạy agent. Dùng địa chỉ do quản trị viên cung cấp; nếu server chỉ nghe nội bộ, kết nối qua VPN hoặc đường hầm SSH theo hướng dẫn của quản trị viên.

## 2. Thêm MCP vào agent

Trong phần cấu hình MCP của agent, thêm một server HTTP. Với client dùng cấu hình kiểu `mcpServers`, mẫu là:

```json
{
  "mcpServers": {
    "server15": {
      "type": "http",
      "url": "https://<may-chu>/mcp"
    }
  }
}
```

Thay URL bằng endpoint thật. Nếu client yêu cầu header xác thực, thêm header theo đúng tên và định dạng do quản trị viên cung cấp; không ghi token vào tài liệu dùng chung, Git, hay đoạn prompt của agent. Một số agent có giao diện thêm MCP riêng thay vì đọc JSON: chọn loại kết nối **HTTP/Streamable HTTP**, nhập URL và thông tin xác thực tương ứng.

Sau khi lưu cấu hình, khởi động lại hoặc tải lại agent nếu client yêu cầu. Kiểm tra danh sách công cụ của agent; server15 nên cung cấp các công cụ như `describe_instance`, `list_dashboards`, `list_charts`, `list_datasets`, `get_dataset`, `list_databases` và `run_sql`. Nếu không thấy MCP hoặc công cụ, kiểm tra URL, quyền truy cập mạng, xác thực và trạng thái dịch vụ với quản trị viên.

## 3. Hướng dẫn agent dùng server15

Có thể dán khối dưới đây vào phần hướng dẫn/instructions của agent dùng chung:

```text
Khi cần tra cứu hoặc phân tích AnalytiX trên server15, hãy dùng các công cụ MCP server15; không bịa dữ liệu hoặc giả vờ đã truy vấn.

Quy trình:
1. Gọi describe_instance trước để kiểm tra server có kết nối được không và biết số lượng dashboard, chart, dataset, database.
2. Chọn đúng nguồn: dùng list_dashboards để tìm dashboard; list_charts để tìm chart; list_datasets rồi get_dataset để xem bảng, cột, kiểu dữ liệu và metric; list_databases để tìm database.
3. Khi hỏi số liệu trên chart, tìm chart bằng list_charts rồi dùng get_chart_data để lấy giá trị đã tính. Không đọc số bằng cách đoán từ tên chart hoặc ảnh dashboard.
4. Khi cần truy vấn SQL, xác nhận database/schema/table/column bằng công cụ liệt kê và metadata trước. Ưu tiên câu SELECT có tổng hợp, điều kiện rõ ràng và giới hạn kết quả. Gọi estimate_sql trước nếu truy vấn có thể nặng; sau đó dùng run_sql.
5. run_sql chạy dưới tài khoản server15, có giới hạn số dòng và có thể thực thi câu lệnh ghi nếu database cho phép. Chỉ dùng truy vấn đọc. Không chạy INSERT, UPDATE, DELETE, CREATE, DROP, ALTER hay câu lệnh ghi khác. Trước khi chạy SQL, trình bày câu SQL dự kiến cho người dùng xem.
6. Phân quyền của tài khoản server15 vẫn có hiệu lực. Nếu không tìm thấy tài nguyên, nói rõ có thể tài khoản không có quyền xem; không kết luận tài nguyên không tồn tại.
7. Trả lời bằng tiếng Việt, nêu nguồn (dashboard/chart/dataset/database), khoảng thời gian và bộ lọc đã dùng khi có. Phân biệt số liệu đã kiểm chứng với suy luận. Nếu thiếu thông tin hoặc kết quả bị giới hạn, nói rõ.
8. Không tạo, sửa hoặc xóa dashboard, chart, dataset, truy vấn lưu, hay dữ liệu trừ khi người dùng yêu cầu rõ ràng và xác nhận thao tác cụ thể. Không suy ra yêu cầu ghi chỉ từ câu hỏi phân tích.
```

## 4. Ví dụ giao việc

**Tìm dashboard**

> Tìm dashboard có tên liên quan đến doanh thu trên server15. Liệt kê tên và đường dẫn/slug nếu có.

Agent nên gọi `describe_instance`, sau đó `list_dashboards` với từ khóa phù hợp. Nếu tìm thấy dashboard, có thể dùng `get_dashboard` để xem chi tiết.

**Kiểm tra số trên biểu đồ**

> Tìm biểu đồ doanh thu tháng gần nhất trên server15 và đọc giá trị dữ liệu của biểu đồ. Cho biết tháng, số liệu và bộ lọc đang áp dụng.

Agent nên tìm chart bằng `list_charts`, đọc cấu hình bằng `get_chart`, rồi lấy giá trị đã tính bằng `get_chart_data`.

**Phân tích bằng SQL**

> Trên server15, tính tổng doanh thu theo tháng trong năm 2026. Trước tiên xác nhận dataset/cột và timezone hoặc cột ngày phù hợp; chỉ chạy SELECT, giới hạn kết quả và cho tôi xem câu SQL trước khi chạy.

Agent cần xác nhận metadata trước khi viết SQL. Nếu không xác định được bảng, cột hoặc kỳ thời gian, cần hỏi lại thay vì đoán.

## 5. Cách xử lý kết quả

- `describe_instance` không kết nối được: MCP/server hoặc mạng đang lỗi; báo quản trị viên kèm thông báo lỗi.
- Danh sách rỗng hoặc thiếu tài nguyên: kiểm tra bộ lọc tìm kiếm và phân quyền tài khoản server15.
- SQL trả lỗi hoặc vượt giới hạn: thu hẹp khoảng thời gian, lọc dữ liệu, hoặc dùng chart/dataset có sẵn.
- Agent trả lời không có nguồn hoặc không gọi công cụ: nhắc rõ “hãy dùng MCP server15 và dẫn nguồn kết quả”.
- Không gửi dữ liệu nhạy cảm vào prompt nếu không cần thiết. Quyền truy cập MCP là quyền của tài khoản kết nối; mọi người dùng chung một cấu hình có thể nhìn thấy cùng phạm vi dữ liệu.

## Tài liệu liên quan

- [Bật dịch vụ MCP](./bat-mcp.md) — cài đặt và chạy MCP phía AnalytiX.
- [Đổi xác thực MCP sang JWT](./mcp-doi-sang-jwt.md) — khi cần xác thực JWT.
- [Công cụ MCP](../../reference/mcp-cong-cu.md) — danh sách công cụ của dịch vụ MCP AnalytiX.
- [Tạo biểu đồ bằng lời](../../tutorials/tao-bieu-do-bang-loi.md) — bài thực hành end-to-end.
