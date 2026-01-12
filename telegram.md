# Hướng dẫn Setup Telegram Bots và Groups

Tài liệu này mô tả các Telegram bots và groups cần được cấu hình cho hệ thống LotteryGame.

## 📋 Danh sách Telegram Bots

### 1. BotToken
**Mục đích:** Bot chính dùng cho xác thực 2FA (Two-Factor Authentication) và gửi tin nhắn thông thường
- **Chức năng:**
  - Gửi mã OTP qua Telegram cho người dùng khi đăng nhập/đăng ký
  - Xác thực Telegram ID của người dùng thông qua webhook
  - Gửi các thông báo cá nhân đến người dùng
- **Cấu hình:** `TelegramSettings__BotToken` trong docker-compose.yml hoặc appsettings.json

### 2. BotSystem
**Mục đích:** Bot dùng để gửi các thông báo hệ thống đến các groups/channels
- **Chức năng:**
  - Gửi thông báo đến các groups: Account, Deposit, Game, Transaction, Withdrawal
  - Xử lý queue thông báo với rate limiting (40 messages/giây)
  - Tự động retry khi gửi thất bại
- **Cấu hình:** `TelegramSettings__BotSystem` trong docker-compose.yml hoặc appsettings.json

### 3. BotAuto
**Mục đích:** Bot nhận lệnh từ người dùng để điều khiển game tự động
- **Chức năng:**
  - Lắng nghe và xử lý các lệnh từ người dùng trong group ChatId_Auto
  - Điều khiển game tự động theo lệnh người dùng
  - Xử lý các update từ Telegram (polling mode)
- **Cấu hình:** 
  - `TelegramSettings__BotAuto` - Token của bot
  - `TelegramSettings__ChatId_Auto` - Chat ID của group nhận lệnh

### 4. BotAutoFormular
**Mục đích:** Bot gửi thông báo phân tích và công thức tự động từ game
- **Chức năng:**
  - Gửi thông báo phân tích kết quả game
  - Gửi các công thức tự động (formular) được tính toán từ hệ thống
  - Thông báo đến group TelegramGameBot
- **Cấu hình:** `TelegramSettings__BotAutoFormular` trong docker-compose.yml hoặc appsettings.json

---

## 📋 Danh sách Telegram Groups/Channels

Các groups/channels này được cấu hình trong Admin Portal (System Configuration > Chatbot Settings) và lưu trong Redis.

### 1. Telegram Account (TELEGRAM_ACCOUNT)
**Mục đích:** Nhận thông báo về hoạt động tài khoản
- **Loại thông báo:**
  - Thông báo đăng ký tài khoản mới
  - Thông báo đăng nhập
  - Cảnh báo tài khoản nghi vấn (suspicious accounts)
  - Thông báo các hoạt động bất thường liên quan đến tài khoản
- **Bot sử dụng:** BotSystem
- **Cấu hình:** System Config Type: `TELEGRAM_ACCOUNT` (value = 3)

### 2. Telegram Deposit (TELEGRAM_DEPOSIT)
**Mục đích:** Nhận thông báo về giao dịch nạp tiền
- **Loại thông báo:**
  - Thông báo nạp tiền thành công
  - Thông báo nạp tiền thất bại
  - Cảnh báo nạp tiền nghi vấn
  - Thông báo quét ví và xử lý nạp tiền tự động
- **Bot sử dụng:** BotSystem
- **Cấu hình:** System Config Type: `TELEGRAM_DEPOSIT` (value = 4)

### 3. Telegram Game (TELEGRAM_GAME)
**Mục đích:** Nhận thông báo về các hoạt động trong game
- **Loại thông báo:**
  - Thông báo khi admin set lại quỹ game
  - Thông báo khi thay đổi % bẻ cầu
  - Thông báo khi thay đổi mode bẻ cầu
  - Thông báo khi tiến hành cân lệnh
  - Các thông báo điều khiển game khác
- **Bot sử dụng:** BotSystem
- **Cấu hình:** System Config Type: `TELEGRAM_GAME` (value = 5)

### 4. Telegram Transaction (TELEGRAM_TRANSACTION)
**Mục đích:** Nhận thông báo về các giao dịch tổng quát
- **Loại thông báo:**
  - Thông báo các giao dịch hệ thống
  - Thông báo chuyển khoản giữa các tài khoản
  - Các thông báo giao dịch khác không thuộc nạp/rút tiền
- **Bot sử dụng:** BotSystem
- **Cấu hình:** System Config Type: `TELEGRAM_TRANSACTION` (value = 6)

### 5. Telegram Withdrawal (TELEGRAM_WITHDRAWAL)
**Mục đích:** Nhận thông báo về giao dịch rút tiền
- **Loại thông báo:**
  - Thông báo yêu cầu rút tiền mới
  - Thông báo xử lý rút tiền thành công/thất bại
  - Cảnh báo rút tiền nghi vấn
  - Thông báo trạng thái rút tiền
- **Bot sử dụng:** BotSystem
- **Cấu hình:** System Config Type: `TELEGRAM_WITHDRAWAL` (value = 7)

### 6. Telegram Game Bot (TELEGRAM_GAME_BOT)
**Mục đích:** Nhận thông báo phân tích và công thức tự động từ game
- **Loại thông báo:**
  - Thông báo phân tích kết quả game
  - Thông báo công thức tự động (auto formular)
  - Thông báo dự đoán và phân tích từ hệ thống AI
- **Bot sử dụng:** BotAutoFormular
- **Cấu hình:** System Config Type: `TELEGRAM_GAME_BOT` (value = 500)

### 7. Telegram Game Session (TELEGRAM_GAME_SESSION)
**Mục đích:** Nhận thông báo về các session game
- **Loại thông báo:**
  - Thông báo bắt đầu/kết thúc session
  - Thông báo thay đổi session
  - Thông báo trạng thái session
- **Bot sử dụng:** BotSystem
- **Cấu hình:** System Config Type: `TELEGRAM_GAME_SESSION` (value = 9)

### 8. Telegram Game Feature (TELEGRAM_GAME_FEATURE)
**Mục đích:** Nhận thông báo về các tính năng game
- **Loại thông báo:**
  - Thông báo về tính năng mới
  - Thông báo cập nhật tính năng
  - Thông báo về các thay đổi tính năng game
- **Bot sử dụng:** BotSystem
- **Cấu hình:** System Config Type: `TELEGRAM_GAME_FEATURE` (value = 8)

---

## 🔧 Hướng dẫn Setup

### Bước 1: Tạo Telegram Bots
1. Mở Telegram và tìm kiếm `@BotFather`
2. Gửi lệnh `/newbot` để tạo bot mới
3. Đặt tên và username cho bot
4. Lưu lại **Bot Token** được BotFather cung cấp
5. Lặp lại cho tất cả 4 bots: BotToken, BotSystem, BotAuto, BotAutoFormular

### Bước 2: Tạo Telegram Groups/Channels
1. Tạo các groups/channels tương ứng với danh sách trên
2. Thêm các bots vào groups/channels tương ứng:
   - **BotSystem** → Thêm vào tất cả groups (Account, Deposit, Game, Transaction, Withdrawal, Game Session, Game Feature)
   - **BotAuto** → Thêm vào group ChatId_Auto
   - **BotAutoFormular** → Thêm vào group TelegramGameBot
   - **BotToken** → Không cần thêm vào group (dùng cho 2FA cá nhân)

### Bước 3: Lấy Chat ID
1. Thêm bot `@userinfobot` vào group/channel
2. Bot sẽ hiển thị Chat ID của group/channel
3. Lưu lại Chat ID cho từng group/channel
