# Product specification v0.1

## Tầm nhìn
Người dùng diễn đạt yêu cầu bằng ngôn ngữ tự nhiên; AI Lead phân tích, lập kế hoạch, chọn chiến lược, giao việc và review. Runtime local không dùng LLM riêng, chạy CLI/MCP, duy trì state và thực hiện chính sách.

## Trải nghiệm
- Lead tự chọn: Antigravity, Codex, Claude Code hoặc agent mới đủ capability. Profile riêng từng project; role bindings/fallback chain có thể chỉnh.
- Worker cloud miễn phí ưu tiên nếu đủ năng lực; premium khi được phép và cần thiết. Kilo chỉ là ứng viên, không bắt buộc.
- Một yêu cầu nhỏ chạy single agent; nhiệm vụ độc lập có thể chạy nhiều worker. Validation bằng test/lint/build, review chéo khi rủi ro cao.
- Khi quota/lỗi, giữ checkpoint, đổi agent hợp lệ, tiếp tục công việc; nếu không có lựa chọn hợp lệ, tạm dừng và báo người dùng.
- MVP CLI/MCP; kế tiếp VS Code extension với task/quota/profile; Tauri desktop tùy chọn, không fork IDE.
- macOS Apple Silicon và Windows x64 cùng ưu tiên. Mỗi người dùng tài khoản riêng. Branding tùy chỉnh tên/logo/icon/theme ở giai đoạn sau.

## Phạm vi
P0: registry/role, delegation thật, lifecycle, checkpoint, fallback/handoff, worktree, validation, MCP/CLI, cross-platform.
P1: task DAG, adaptive routing, dashboard quota/reset, profile, extension, setup wizard.
P2: desktop, branding, signed releases, updates, Linux và kiến trúc khác.
Ngoài MVP: swarm không kiểm soát, cloud sync, marketplace, tự merge, dùng chung tài khoản, né quota.

## Thước đo
Tỷ lệ task đạt acceptance/test, quota premium trên tính năng đạt chuẩn, thời gian, rework, số lần can thiệp, resume success. Chưa đặt mục tiêu số khi chưa benchmark. So sánh trên cùng workload.
