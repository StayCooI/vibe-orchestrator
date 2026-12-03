# Quy tắc cho coding agents

## Onboarding bắt buộc
Đọc README, PROJECT_STATUS, PRODUCT_SPEC, ARCHITECTURE, REQUIREMENTS, ROADMAP, API_CONTRACTS, TESTING, CONTRIBUTING và ADR liên quan. Kiểm tra git status, branch, issue, commit hiện tại. Nếu công cụ không tự đọc AGENTS.md, yêu cầu người dùng nạp file này. Không dựa vào lịch sử chat riêng.

## Bất biến
- Agent, model, provider, role độc lập; không hardcode Antigravity/Codex/Claude/Kilo. Lead, Worker, Reviewer có thể đổi nếu capability và quyền cho phép. Một Lead có quyền điều phối tại một thời điểm.
- Rust runtime độc lập UI; macOS ARM64 và Windows x64 là P0. Không phụ thuộc shell hoặc đường dẫn tuyệt đối cá nhân. Không yêu cầu WSL nếu native được hỗ trợ.
- Free-first cloud, không LLM local; không tự phát sinh phí, không né quota, không dùng token không được hỗ trợ. Chỉ dùng auth/CLI/API được phép. Quota thiếu bằng chứng phải là Unknown/Estimated.
- Runtime là nguồn state duy nhất. Không ghi cùng worktree từ nhiều attempt. Handoff phải thu hồi quyền Lead cũ, tránh task trùng và giữ thay đổi chưa commit.
- Không tự động merge, xóa dữ liệu, force-push, đổi kiến trúc hay nâng dependency ngoài phạm vi; yêu cầu người dùng duyệt thao tác nhạy cảm. Không truyền secret lên AI, log hoặc Git.
- Không triển khai GUI trước PoC. Reuse khi có bằng chứng license, compatibility, maintenance.

## Làm việc
1. Tóm tắt issue, phạm vi file, tiêu chí nghiệm thu và blocker. Nếu contract mâu thuẫn, báo cáo trước khi sửa.
2. Chỉ sửa trong scope; ưu tiên thay đổi nhỏ, test được. Bảo toàn thay đổi của người khác.
3. Chạy kiểm thử phù hợp và ghi lệnh, exit code, OS, commit; không bịa log hay test. Phân biệt mock với tích hợp thật.
4. Báo cáo file đổi, diff, test, rủi ro, việc chưa làm, next action. Cập nhật tài liệu liên quan và PROJECT_STATUS khi thực sự thay đổi trạng thái.
5. Push branch riêng chỉ khi được giao; mở PR, không tự approve hay merge. Review chéo của con người là bắt buộc theo quy trình nhóm.

Phase 0 chỉ khảo sát/PoC trên repo thử; không tác động dự án thật như DB Studio. Codex là developer AI hiện tại, không phải mặc định sản phẩm. Antigravity hết quota thì ghi blocked.
