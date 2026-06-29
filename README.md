# H-ng-d-n-t-o-m-t-bot-trong-server-Minecraft-c-b-n
HD Cách tạo một bot vào server
Bước 1: Cài đặt môi trường Node.js trong Termux
Trước tiên, hãy mở Termux và cập nhật các gói hệ thống, sau đó cài đặt Node.js:
1.Cập nhật hệ thống:
pkg update && pkg upgrade
2.Cài đặt Node.js và Git:
pkg install nodejs git
Bước 2: Tạo thư mục và cài đặt Mineflayer
Bạn cần tạo một thư mục cho dự án của mình và cài đặt thư viện cần thiết:
1.Tạo thư mục dự án:
mkdir my-bot
cd my-bot
2.khởi tạo dự án node.js
npm init -y
3.Cài đặt Mineflayer:
npm install mineflayer
Bước 3: Viết script cho bot
Bạn có thể sử dụng trình soạn thảo "nano" có sẵn trong Termux để viết code:
1.Tạo file bot.js
Nano bot.js
2.Dán đoạn mã mẫu sau vào:
(Thay đổi IP_SERVER, PORT, và TÊN_BOT cho phù hợp)

const mineflayer = require('mineflayer');

const bot = mineflayer.createBot({
  host: 'IP_SERVER', // Ví dụ: localhost hoặc địa chỉ IP server
  port: 25565,       // Cổng mặc định là 25565
  username: 'Tên_Bot',
  version: false     // false để tự động dò phiên bản
});

bot.on('spawn', () => {
  console.log('Bot đã vào server!');
  bot.chat('Xin chào mọi người, mình là bot!');
});

bot.on('error', err => console.log(err));
Bước 4: Chạy Bot
Để khởi động bot, bạn chỉ cần gõ lệnh sau trong Termux:
node bot.js
-Các lưu ý quan trọng

1.Đảm bảo điện thoại của bạn có kết nối mạng ổn định. Nếu bạn đang test server cục bộ (chạy trên máy tính), hãy đảm bảo điện thoại và máy tính cùng chung một mạng Wi-Fi và IP của máy tính là địa chỉ truy cập được.
2.Duy trì kết nối: Khi tắt ứng dụng Termux, bot sẽ bị ngắt kết nối. Để bot chạy ẩn, bạn có thể sử dụng công cụ như tmux hoặc nohup.
