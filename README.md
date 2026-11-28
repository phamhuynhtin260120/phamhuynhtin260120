## Xin chào, mình là Phạm Huỳnh Tín 👋

**Junior Full Stack Developer** tại TP. Hồ Chí Minh · Web, API, game nhiều người chơi và thiết kế hệ thống.

Hiện là 1 trong 2 lập trình viên xây dựng và vận hành website, ứng dụng khách hàng, trang quản trị và API của **DDX Express** (logistics, chuyển phát quốc tế).

*Full stack developer in Ho Chi Minh City — currently one of two engineers building and running DDX Express's website, customer app, admin and APIs.*

### 🛠 Tech stack

- **Frontend:** React 19, Next.js 16, TypeScript, Vue 3, Tailwind CSS
- **Backend:** Go (Gin), Node.js / Express 5, NestJS, Socket.IO, Spring Boot, Laravel
- **Database:** PostgreSQL, MySQL, Firestore
- **Cloud & DevOps:** Docker, Google Cloud (Cloud Run, App Engine, Cloud SQL, Secret Manager, Cloud Build)
- **Game:** Unity, C#, Photon Fusion 2, Input System, Timeline
- **AI tools:** Cursor, GitHub Copilot, Claude, ChatGPT

### 🏗 Thiết kế hệ thống / System design

| Dự án | Điểm kiến trúc |
| --- | --- |
| [BachYeuDaHanh](https://github.com/phamhuynhtin260120/BachYeuDaHanh) (đồ án tốt nghiệp) | Game mobile 1–4 người, Photon Fusion 2: 5 module Core/Net/UI/Cinematics/Editor, Master Client giữ luật trận và AI, 48 Networked + 26 RPC, ~12.400 dòng C#, build iOS |
| [server_game_nestjs](https://github.com/phamhuynhtin260120/server_game_nestjs) | Backend game realtime NestJS + Socket.IO: module theo domain, WebSocket theo phòng, tick 50ms, Jest, Docker Compose |
| [shop](https://github.com/phamhuynhtin260120/shop) (Pattern Store) | Spring Boot trên Cloud Run → Cloud SQL qua connector (không IP công khai), Secret Manager, service account quyền tối thiểu, 8 mẫu GoF |
| [express-admin](https://github.com/phamhuynhtin260120/express-admin) | Nền tảng vận hành & CRM logistics: tài liệu nghiệp vụ, mô hình phân quyền Permission + Role + Data Scope (đang phát triển) |

### 🤖 Làm việc với AI / How I work with AI

AI là công cụ tăng tốc, không thay cho tư duy kỹ thuật. Cách mình làm, tham khảo [spec-driven development](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) (Thoughtworks), [augmented coding](https://www.kentbeck.com/summaries/augmented-coding-beyond-the-vibes/) (Kent Beck) và [quy trình LLM coding của Addy Osmani](https://addyosmani.com/blog/ai-coding-workflow/):

1. **Đặc tả trước, code sau** — viết nghiệp vụ và kế hoạch rồi mới giao cho AI (ví dụ `express-admin/docs/BUSINESS_LOGIC.md`).
2. **Quy ước cho agent** — giữ ngữ cảnh, quy tắc code và cách kiểm thử trong `AGENTS.md` / rules của Cursor.
3. **Việc nhỏ, commit nhỏ** — mỗi bước một thay đổi dễ đọc, dễ quay lại.
4. **Đọc lại và test mọi thay đổi** — test, linter, phân tích tĩnh là chốt chặn; không đưa vào code mình không giải thích được.
5. **Kiến trúc do người quyết định** — AI lo phần lặp lại, mình chịu trách nhiệm thiết kế và chất lượng.

### 🌐 Sản phẩm đang chạy

- [goldifytech.vn](https://goldifytech.vn) — React 19 + Express 5, Cloud Run
- [baoxephuquoc.cloud.run](https://baoxephuquoc.cloud.run) — Next.js 16 landing page
- [nanghastore.cloud.run](https://nanghastore.cloud.run) — Next.js 16 shop, CI/CD Cloud Build

### 📫 Liên hệ

[LinkedIn](https://www.linkedin.com/in/hu%E1%BB%B3nh-t%C3%ADn-ph%E1%BA%A1m-3215b73aa/) · phamhuynhtin26012000@gmail.com
