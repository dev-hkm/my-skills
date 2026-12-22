---
name: ARW
description: Android Release Workflow - Tự động tạo Git checkpoint, tạo/dùng repo private trên GitHub để push codebase sạch, build signed Release APK, kiểm tra kích thước (<=50MB gửi Telegram direct 1 message gồm APK kèm changelog trong caption, >50MB upload Cloudflare R2 / storage.to) sau mỗi task thay đổi project Android.
---

# Android Release Workflow (ARW)

Đọc kỹ workflow dưới đây. Tôi chỉ cung cấp các yêu cầu này một lần trong cuộc trò chuyện. Ở các prompt tiếp theo, tôi sẽ không nhắc lại chúng, nhưng bạn vẫn phải tự động thực hiện đầy đủ workflow này sau mỗi task có thay đổi project Android. Đây là một phần bắt buộc của task, không phải bước tùy chọn.

---

# ANDROID RELEASE & DELIVERY WORKFLOW

## 1. Telegram Configuration

Ưu tiên Telegram làm kênh gửi kết quả chính.

- `TELEGRAM_BOT_TOKEN=<YOUR_TELEGRAM_BOT_TOKEN>`
- `TELEGRAM_CHAT_ID=<YOUR_TELEGRAM_CHAT_ID>`

Các giá trị trên là credentials bí mật.

**Tuyệt đối:**
- Không hiển thị BOT_TOKEN trong chat, changelog, terminal output được trích lại, log, source code, commit hoặc artifact.
- Không hardcode BOT_TOKEN vào project.
- Nếu cần sử dụng trong command/script tạm thời, tránh echo token ra output.
- Không commit credentials vào Git.

---

## 2. Personal R2 Configuration

R2 chỉ là storage cho APK vượt quá giới hạn gửi trực tiếp qua Telegram hoặc khi workflow yêu cầu URL tải.

- **Account ID:** `<YOUR_R2_ACCOUNT_ID>`
- **Access Key ID:** `<YOUR_R2_ACCESS_KEY_ID>`
- **Secret Access Key:** `<YOUR_R2_SECRET_ACCESS_KEY>`
- **Bucket:** `filesend`
- **Public Access:** `<YOUR_R2_PUBLIC_URL>`

Giữ toàn bộ credentials bí mật. Tuyệt đối không để lộ chúng trong chat, log, Telegram message, source code, commit hoặc artifact.

---

# WORKFLOW BẮT BUỘC

Mỗi khi hoàn thành một prompt có thay đổi project Android, tự động thực hiện toàn bộ các bước sau mà không cần hỏi lại tôi.

### Step 1 — Git Checkpoint & Push GitHub Private

- Tạo ngay một Git checkpoint cho trạng thái hoàn chỉnh vừa thực hiện.
- Nếu project chưa có Git repository, tự khởi tạo.
- Đảm bảo `.gitignore` loại trừ `build/`, `.gradle/`, `local.properties`, `*.jks`, `*.keystore`, `.env*`, và các file credentials/artifacts nhạy cảm trước khi stage.
- Stage các thay đổi phù hợp.
- Commit với message ngắn gọn, mô tả đúng thay đổi vừa thực hiện.
- Không commit credentials, secrets, keystore hoặc file nhạy cảm.
- Commit message phải có ý nghĩa, không dùng các tên chung chung như:
  - `update`
  - `changes`
  - `fix`
  - `final`
- **Tự động push codebase lên GitHub (bắt buộc để đồng bộ khi làm việc remote):**
  - Kiểm tra remote bằng `git remote -v`.
  - **Nếu đã có sẵn remote** (ví dụ `origin`): push branch hiện tại lên remote đó (`git push -u origin HEAD` hoặc `git push`).
  - **Nếu chưa có remote:** tự tạo ngay một **private repository** mới trên GitHub khớp tên project (ví dụ `gh repo create <tên-project> --private --source=. --remote=origin --push`).
  - Tuyệt đối đảm bảo không push file chứa credentials, API key, keystore hay file build nặng lên repo. Nếu bước tạo repo/push thất bại (thiếu quyền/chưa login/lỗi mạng), báo lỗi rõ ràng thay vì âm thầm bỏ qua.

---

### Step 2 — Build Release APK

- Build Release APK.
- Không build Debug trừ khi Debug build thật sự cần thiết để chẩn đoán lỗi trước khi tạo Release.

**Signing configuration:**
- **Keystore location:** `<KEYSTORE_DIR>`
- **Keystore:** `<KEYSTORE_FILE>`
- **Alias:** `<KEY_ALIAS>`
- **Keystore password:** `<KEYSTORE_PASSWORD>`
- **Key password:** `<KEY_PASSWORD>`

Không tiết lộ password/signing credentials trong output cuối cùng hoặc changelog.

**Nếu build thất bại:**
1. Đọc lỗi.
2. Tự sửa lỗi có liên quan.
3. Build lại.
4. Lặp lại cho đến khi có Release APK hợp lệ hoặc gặp lỗi thực sự không thể giải quyết mà không cần thêm thông tin từ tôi.

Sau khi build thành công, rename APK bằng một tên ngắn gọn và có ý nghĩa dựa trên app + changelog hiện tại.

**Ví dụ:**
- `Kable-fix-schedule-import.apk`
- `Tonser-new-h2h-export.apk`
- `Pozix-quiz-rendering-fix.apk`

Không dùng tên vô nghĩa như: `app-release.apk`, `final.apk`, `new.apk` nếu có thể rename an toàn.

---

### Step 3 — Delivery Decision

Kiểm tra kích thước Release APK sau khi build.

#### CASE A — APK ≤ 50 MB
- Không upload R2.
- Gửi trực tiếp APK vào Telegram bằng Telegram Bot API (`sendDocument`).
- **BẮT BUỘC gửi trong ĐÚNG 1 message duy nhất:** đính kèm file APK và đặt toàn bộ changelog ngay trong `caption` của `sendDocument`.
- **Tuyệt đối KHÔNG tách thành 2 tin nhắn riêng** (không gửi changelog trước rồi nhả APK sau, cũng không gửi APK trước rồi gửi changelog sau).
- Vì Telegram Bot API giới hạn `caption` tối đa **1024 ký tự** (sau khi parse HTML/MarkdownV2), phải viết changelog súc tích, cô đọng để `caption` luôn nằm gọn trong **≤ 950 ký tự** mà vẫn đầy đủ các thay đổi chính.
- Không upload file lên R2 chỉ để tạo link khi Telegram có thể nhận trực tiếp APK.

#### CASE B — APK > 50 MB
- Không cố gửi APK trực tiếp qua Telegram.
- Thực hiện:
  $$\text{APK} \longrightarrow \text{Personal R2} \longrightarrow \text{Public Download URL} \longrightarrow \text{Telegram}$$
- Upload APK hoàn chỉnh vào bucket R2 được cấu hình phía trên.
- Chỉ coi upload thành công khi:
  - upload hoàn tất;
  - object tồn tại;
  - tạo được public URL;
  - public URL hợp lệ và trỏ đúng APK vừa build.
- Sau đó gửi changelog + public download URL vào Telegram.

**R2 fallback:**
Nếu R2 upload thực sự thất bại, mới fallback sang [storage.to](http://storage.to/).
Với [storage.to](http://storage.to/), sử dụng API/workflow hiện tại:
$$\text{Init} \longrightarrow \text{Upload qua presigned URL} \longrightarrow \text{Confirm} \longrightarrow \text{lấy file.url}$$
Nếu API, multipart workflow hoặc endpoint đã thay đổi, research documentation hiện tại thay vì tự đoán implementation.
Sau khi upload thành công, gửi URL cuối cùng qua Telegram.

---

### Step 4 — Telegram Changelog

Telegram là kênh thông báo mặc định của workflow.
Sau khi Release APK đã sẵn sàng, luôn gửi kết quả vào:
`TELEGRAM_CHAT_ID` thông qua bot được cấu hình bởi: `TELEGRAM_BOT_TOKEN`

#### Language
Có thể sử dụng tiếng Việt hoặc tiếng Anh tùy nội dung project/task.
Nếu dùng tiếng Việt:
- Phải viết tiếng Việt đầy đủ dấu.
- Không viết kiểu không dấu.
- Không viết tắt khó đọc.

*Ví dụ:*
- ❌ Sai: `Da fix loi import tkb va build apk moi.`
- ✅ Đúng: `Đã sửa lỗi import thời khóa biểu và tạo bản Release mới.`

#### Formatting
Sử dụng formatting được Telegram Bot API hỗ trợ để message dễ đọc.
Ưu tiên HTML hoặc MarkdownV2 và phải escape nội dung đúng theo parse mode đã chọn.
Có thể sử dụng hợp lý:
- **bold**;
- *italic*;
- `inline code`;
- ```code block```;
- bullet list;
- [link](http://example.com);
- > blockquote nếu phù hợp.

Không tự phát minh syntax mà Telegram không hỗ trợ.
Changelog phải ngắn gọn, súc tích (khi gửi kèm APK qua `sendDocument`, toàn bộ `caption` **bắt buộc ≤ 950 ký tự** để luôn nằm trong giới hạn 1024 ký tự của Telegram và gửi trọn vẹn trong **1 message duy nhất**) nhưng đủ thông tin để nhìn Telegram là biết bản build vừa thay đổi gì.

**Format gợi ý:**
```text
Release: <APK name>

Changes
• <thay đổi quan trọng 1>
• <thay đổi quan trọng 2>
• <bug fix hoặc cải tiến 3>

Build
• Release APK
• <file size>
• <delivery method>
```

Nếu APK > 50 MB:
```text
Download
<public URL>
```
*(Nếu APK ≤ 50 MB và được gửi trực tiếp thì không cần tạo download URL).*

---

### Step 5 — Completion Requirement

Không xem task Android là hoàn thành ngay sau khi code xong.
Một task chỉ được coi là hoàn thành khi tất cả bước áp dụng đã chạy xong:

```
Code/task hoàn tất
       ↓
Git checkpoint & Push GitHub private
       ↓
Build Release APK
       ↓
Kiểm tra kích thước
       ↓
┌──────≤ 50 MB──────┐
↓                   │
Telegram            │
1 message duy nhất: │
APK + caption       │
(changelog ≤950 kt) │
                    │
┌──────> 50 MB──────┘
↓
R2
↓
R2 lỗi? → storage.to
↓
Public URL
↓
Telegram
```

**Tóm tắt quy tắc delivery:**
- **GitHub Backup** $\longrightarrow$ Commit sạch + dùng remote có sẵn hoặc tạo **private repo** mới rồi push
- **APK ≤ 50 MB** $\longrightarrow$ **Telegram:** đúng **1 message** `sendDocument` gồm APK + changelog trong `caption` (≤ 950 ký tự)
- **APK > 50 MB** $\longrightarrow$ **R2** $\longrightarrow$ **Telegram:** changelog + download URL
- **R2 thất bại** $\longrightarrow$ **storage.to** $\longrightarrow$ **Telegram:** changelog + download URL

Không hỏi lại tôi có muốn build, commit, push GitHub, upload hay gửi Telegram hay không. Đây là workflow mặc định và bắt buộc sau mọi prompt làm thay đổi project Android.

Nếu một bước thất bại, hãy chủ động chẩn đoán và thử khắc phục thay vì bỏ qua bước đó rồi tuyên bố task đã hoàn thành.
