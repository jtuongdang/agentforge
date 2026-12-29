[English](README.md) | Tiếng Việt

[Giới hạn an toàn](docs/SAFETY.md) · [Tài khoản và CLI](docs/CONNECTIONS.md) · [Cài bản desktop](docs/DESKTOP_INSTALL.md) · [Đóng gói](docs/BUILDING.md)

# AgentForge

> **Chạy nhiều agent viết code trên cùng một repo mà không giẫm chân nhau.** Mỗi task có worktree Git riêng, phải qua kiểm tra của dự án, và chờ bạn đồng ý trước khi đẩy lên.

[![License: PolyForm Noncommercial](https://img.shields.io/badge/License-PolyForm%20NC%201.0.0-yellow.svg)](LICENSE)
[![Release](https://img.shields.io/github/v/release/jtuongdang/agentforge?include_prereleases)](https://github.com/jtuongdang/agentforge/releases)
![Python](https://img.shields.io/badge/Python-FastAPI-3776ab)
![React](https://img.shields.io/badge/React-TypeScript-3178c6)
![Tauri](https://img.shields.io/badge/Desktop-Tauri-24c8db)
![Status: alpha](https://img.shields.io/badge/Status-alpha-orange)

![Danh sách task kèm nhánh, phạm vi tệp và tiêu chí nghiệm thu](docs/screenshots/tasks.webp)

*Repo và task mẫu. Cửa sổ ứng dụng hiện tên DevAgent Orchestrator.*

---

## Tổng quan

AgentForge là ứng dụng chạy trên máy bạn, giao việc cho các agent CLI như Codex và Antigravity. Bạn mô tả công việc, các tệp được phép sửa và thế nào là xong. AgentForge lo phần nhánh, worktree, kiểm tra và hàng chờ duyệt.

```
Bạn: "Kiểm tra số điện thoại khi đăng ký", chỉ trong src/signup/**
  → Tạo nhánh và worktree mới từ nhánh gốc bạn chọn
  → Agent làm việc ở đó, thư mục code của bạn không bị đụng tới
  → Thay đổi ngoài src/signup/** bị từ chối
  → Chạy bộ kiểm tra của dự án
  → Bạn xem diff, rồi giữ trên máy hoặc duyệt tạo draft PR
```

AgentForge không merge và không force-push được. Hai thao tác này không có trong mã nguồn.

---

## Tính năng

- **Mỗi task một worktree**, nên các agent làm song song và thay đổi chưa commit của bạn không bị ảnh hưởng
- **Giới hạn tệp**: mỗi task khai báo tệp được sửa, phần ngoài phạm vi bị chặn trước khi commit
- **Kiểm tra thật**: tự nhận Maven; cấu hình được Node, Python, Go và lệnh riêng
- **Ưu tiên và phụ thuộc**, task trùng phạm vi phải chờ đến khi an toàn
- **Hai lần duyệt riêng**: một lần để đẩy nhánh, một lần để mở draft PR
- **Giới hạn tải**: số lượt chạy, số lượt build và dung lượng đĩa dự trữ
- **Bàn giao cho IDE**: xuất gói công việc cho agent không có CLI
- **Dữ liệu trên máy**: lưu bằng SQLite, API chỉ lắng nghe trên máy bạn

![Trang Fleet với giới hạn chạy, build và đĩa](docs/screenshots/fleet.webp)

### Agent được hỗ trợ

| Agent | Trạng thái |
|---|---|
| Codex CLI | Chạy task sau khi kiểm tra đăng nhập |
| Antigravity CLI | Chạy task sau khi kiểm tra đăng nhập, trong sandbox riêng |
| GitHub Copilot CLI | Đăng nhập được; tạm dừng chạy tự động |
| Agent chỉ có trong IDE | Dùng gói bàn giao xuất ra |

---

## Cài đặt

Tải bản thử **v0.1.0-alpha.4**:

| Nền tảng | Bộ cài |
|---|---|
| macOS, Apple silicon | [DMG](https://github.com/jtuongdang/agentforge/releases/download/v0.1.0-alpha.4/DevAgent-Orchestrator_0.1.0_macos-arm64.dmg) |
| Windows x64 | [EXE](https://github.com/jtuongdang/agentforge/releases/download/v0.1.0-alpha.4/DevAgent-Orchestrator_0.1.0_windows-x64-setup.exe) hoặc [MSI](https://github.com/jtuongdang/agentforge/releases/download/v0.1.0-alpha.4/DevAgent-Orchestrator_0.1.0_windows-x64.msi) |

Đây là bản alpha nội bộ, chưa được ký hoặc công chứng để phân phối rộng rãi. Hãy đối chiếu với [SHA256SUMS](https://github.com/jtuongdang/agentforge/releases/download/v0.1.0-alpha.4/SHA256SUMS) trước khi cài. Cách mở lần đầu và sao lưu có trong [Cài bản desktop](docs/DESKTOP_INSTALL.md).

Bạn cũng cần Git và ít nhất một agent CLI đã đăng nhập. Muốn chạy AI phải có giấy phép hoặc bản dùng thử gắn với thiết bị; không có thì vẫn xem được dự án.

---

## Sử dụng

1. **Đăng ký repo.** Chọn thư mục Git trên máy và nhánh gốc.
2. **Đặt lệnh kiểm tra**, ví dụ `npm test`.
3. **Thêm agent** ở trang Agents.
4. **Tạo task** với mục tiêu, tiêu chí nghiệm thu và các tệp được sửa.
5. **Xem kết quả**, rồi hoàn tất trên máy hoặc duyệt draft PR.

Task tốt là task nhỏ và có ranh giới rõ:

```
Tiêu đề:  Phân trang danh sách đơn hàng
Mục tiêu: Trả về 50 đơn mỗi trang với thứ tự sắp xếp ổn định.
Tệp:      src/orders/**
Xong khi: kiểm tra đạt, chỉ đổi tệp trong phạm vi
```

---

## Chạy từ mã nguồn

Cần Python 3, Node.js và Git.

```sh
git clone https://github.com/jtuongdang/agentforge.git
cd agentforge
./scripts/dev.sh
```

Script tạo `.venv`, cài thư viện, mở API tại `127.0.0.1:8765` và dashboard tại `127.0.0.1:5173`.

> **Lỗi đã biết:** khi mở bằng trình duyệt, dashboard có thể báo "Local API session could not be established", vì API đòi header `Origin` mà trình duyệt không gửi trong yêu cầu cùng nguồn. Hãy dùng bản desktop đã đóng gói.

Chạy kiểm thử và dựng dashboard:

```sh
.venv/bin/python -m pip install -r backend/requirements-dev.txt
sh scripts/test.sh
```

---

## Cấu trúc thư mục

```
agentforge/
├── backend/app/          # Dịch vụ FastAPI: điều phối, worktree, kiểm tra, PR
├── backend/tests/        # Kiểm thử Python
├── dashboard/            # Dashboard React và vỏ desktop Tauri
├── license-hub/          # Dịch vụ giấy phép và thiết bị (.NET)
├── deploy/license-hub/   # Hướng dẫn tự triển khai License Hub
├── scripts/              # Phát triển, đóng gói và bảo trì
└── docs/                 # An toàn, cài đặt, đóng gói và ghi chú thiết kế
```

---

## Xử lý sự cố

| Hiện tượng | Nguyên nhân | Cách xử lý |
|---------|-------|-----|
| Task bị chặn trước khi chạy | Dự án chưa có lệnh kiểm tra phù hợp | Đặt lệnh trong cấu hình repo |
| Thay đổi bị từ chối | Có tệp ngoài phạm vi của task | Mở rộng phạm vi hoặc tách task |
| Không tạo được draft PR | Nhánh gốc chỉ có trên máy | Đẩy nhánh gốc trước, hoặc hoàn tất trên máy |
| Lượt chạy báo lỗi sau khi khởi động lại | Lượt bị ngắt không tự chạy tiếp | Xem worktree được giữ lại rồi chạy lại task |

## Giấy phép

[PolyForm Noncommercial 1.0.0](LICENSE) © 2026 J Tuong. Thành phần bên thứ ba giữ giấy phép riêng, liệt kê trong [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
