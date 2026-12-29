# Building the desktop app

[Back to README](../README.md)

Install Node.js and Rust/Cargo on the build machine, then run `npm run desktop:dev` from `dashboard/` for the Tauri shell with a source Python backend. `npm run tauri build` builds the frontend and runs `scripts/build_desktop.mjs` to compile the backend into a self-contained Nuitka sidecar for the host target. The packaged app uses a random loopback port and platform application data directory; the installed machine does not need Python, Node.js, or npm. Cross-architecture packages must be built separately on their target architecture.

To limit build CPU usage, set `NUITKA_BUILD_JOBS=1 CARGO_BUILD_JOBS=1` before `npm run tauri build`; the Nuitka script defaults to one job when unset.

The **Desktop build matrix** GitHub Actions workflow accepts `arm64`, `macos-intel`,
`windows`, or `all`. Each completed target uploads installers only after packaged
backend smoke passes, with `release-manifest.json` and `SHA256SUMS` recording the
version, source commit and checksums. Artifacts are retained for 14 days. Verify
`SHA256SUMS` from the extracted artifact directory before installation. These are
internal alpha builds; signing/notarization and automatic updates have not been
accepted for public distribution. The License Hub `.env`, private keys, MongoDB
credentials and test data are not packaged into the Desktop app.

See [Desktop installation and recovery](DESKTOP_INSTALL.md) for package
selection, checksum verification, first launch and backup instructions.

## Release notes

Key updates in `v0.1.0-alpha.5` (Multi-Project Workspace Upgrade):
- **Project Workspace Switcher**: Bộ chọn ngữ cảnh dự án trên thanh điều hướng (`Tất cả dự án` hoặc từng Repository riêng lẻ), lưu trạng thái qua phiên làm việc.
- **Scoped Contracts (`repository_id`)**: CSDL và API hợp đồng (`/api/contracts`) hỗ trợ gắn hợp đồng riêng theo từng dự án hoặc đánh dấu `Global` dùng chung, loại bỏ tình trạng lẫn lộn hợp đồng khi quản lý nhiều dự án.
- **Workspace-Filtered Tasks & Modals**: Danh sách Task, Lịch sử và các dropdown Hợp đồng/Dependencies khi tạo Task mới tự động lọc chính xác theo dự án đang chọn.

Key updates in `v0.1.0-alpha.4`:
- **Task Cards & Title UX**: Tách riêng dòng tiêu đề tác vụ, hiển thị trọn vẹn 100% bề ngang không bị cắt cụt hay che chữ (`word-break: break-word`).
- **Sidebar Collapse**: Bổ sung nút thu nhỏ/mở rộng thanh bên trực quan trên thanh điều hướng topbar và đầu sidebar.
- **Layout Alignment**: Căn sát lề nội dung chính, loại bỏ khoảng trống thừa giữa thanh bên và trang.
- **Timezone Fix**: Chuẩn hóa hiển thị thời gian chính xác theo giờ địa phương Việt Nam (UTC -> Local), khắc phục độ lệch múi giờ.
- **Full Vietnamese Localization**: Đồng bộ hóa nhãn ưu tiên (`Ưu tiên: ...`), kết quả kiểm thử và tiêu chí nghiệm thu.
