# 02 — Tera Term, SSH và Linux Shell

> Tài liệu thực hành SonySonpo | Phần 2/3: Kết nối Linux và xử lý file tự động

Điều kiện trước khi thực hành: đã hoàn thành [Phần 1 — WSL và Ubuntu](01_WSL_Ubuntu.md), Ubuntu đã khởi động và có quyền `sudo` để cài dịch vụ SSH.

## Mục tiêu

- Hiểu cách Tera Term kết nối vào Ubuntu thông qua SSH.
- Sử dụng các lệnh Linux cơ bản để làm việc với file CSV.
- Viết một Shell Script mô phỏng batch lọc đại lý bảo hiểm đang hoạt động.
- Biết lấy log/evidence và kiểm tra lỗi khi chạy batch.

## 1. Tera Term và SSH là gì?

| Thành phần | Vai trò |
| --- | --- |
| Tera Term | Ứng dụng terminal trên Windows, đóng vai trò SSH Client |
| SSH (Secure Shell) | Giao thức kết nối từ xa có mã hóa |
| OpenSSH Server (`sshd`) | Dịch vụ trong Ubuntu nhận kết nối SSH |
| Host | Địa chỉ máy chủ cần kết nối |
| TCP Port | Cổng của dịch vụ; SSH mặc định dùng cổng 22 |

```text
Windows (Tera Term / SSH Client)
          │ SSH — TCP port 22
          ▼
WSL Ubuntu (OpenSSH Server)
          │
          ▼
Bash / Shell Script / File Linux
```

Tera Term không tạo một hệ điều hành Linux riêng. Sau khi đăng nhập SSH, những lệnh gõ trong cửa sổ Tera Term được thực thi trong Ubuntu.

## 2. Thiết lập SSH Server trên Ubuntu

Trong Windows PowerShell, mở Ubuntu:

```powershell
wsl -d Ubuntu
```

Từ đây, các lệnh trong mục 2 chạy **trong Ubuntu**, không phải trong PowerShell.

### 2.1. Kiểm tra SSH

```bash
sudo service ssh status
```

Nếu dịch vụ chưa được cài đặt (ví dụ báo không nhận diện dịch vụ), chạy:

```bash
sudo apt update
sudo apt install openssh-server
```

| Thành phần | Tác dụng |
| --- | --- |
| `sudo` | Thực thi một lệnh với đặc quyền quản trị |
| `apt update` | Cập nhật danh sách thông tin các gói từ kho phần mềm |
| `apt install` | Cài gói phần mềm và phụ thuộc |
| `openssh-server` | Gói cung cấp SSH Server |

`apt update` chỉ cập nhật danh sách gói, không đồng nghĩa với nâng cấp toàn bộ phần mềm.

### 2.2. Khởi động và kiểm tra lại

```bash
sudo service ssh start
sudo service ssh status
sudo ss -ltnp
```

Kết quả mong đợi: dịch vụ SSH đang chạy và `sshd` đang lắng nghe trên cổng 22 (hoặc cổng cấu hình riêng). Lệnh `ss` hiển thị socket, trong đó `-l` là lắng nghe, `-t` là TCP, `-n` là địa chỉ/cổng dạng số, `-p` là tiến trình liên quan.

| Lệnh | Tác dụng |
| --- | --- |
| `sudo service ssh start` | Khởi động SSH Server |
| `sudo service ssh stop` | Dừng SSH Server; có thể ảnh hưởng kết nối |
| `sudo service ssh restart` | Khởi động lại dịch vụ |
| `sudo service ssh status` | Kiểm tra dịch vụ |
| `sudo sshd -t` | Kiểm tra cú pháp cấu hình SSH Server |

Tài liệu dùng `service` để phù hợp với môi trường WSL đã thực hành; nếu Ubuntu đã bật systemd, cũng có thể dùng `systemctl`. Không dừng/restart SSH từ phiên đang dùng nếu chưa có cách truy cập dự phòng qua WSL.

## 3. Kết nối bằng Tera Term (Windows)

1. Mở Tera Term, chọn kết nối mới (**New connection**).
2. Nhập các thông tin sau:

| Trường | Giá trị thực hành |
| --- | --- |
| Connection | TCP/IP |
| Host | `127.0.0.1` |
| Service | SSH |
| TCP Port | `22` |
| SSH Version | SSH2 (nếu có tùy chọn) |
| User name | `pineapple` |
| Password | Mật khẩu Linux đã thiết lập |

3. Kết nối và kiểm tra host key khi được hỏi. Chỉ chấp nhận sau khi xác nhận đó là SSH Server của lab.
4. Nhập user và mật khẩu theo cơ chế xác thực của máy. Nếu sử dụng mật khẩu, chọn phương thức password khi Tera Term yêu cầu.

### Kiểm tra kết quả đăng nhập

Trong Tera Term (Ubuntu Bash):

```bash
whoami
hostname
pwd
echo "$SSH_CONNECTION"
```

Ví dụ `SSH_CONNECTION`:

```text
172.28.160.1 54321 172.28.160.45 22
```

| Thành phần | Ý nghĩa |
| --- | --- |
| 172.28.160.1 | Địa chỉ IP Client mà SSH Server nhìn thấy |
| 54321 | Cổng tạm của Client |
| 172.28.160.45 | Địa chỉ IP Server |
| 22 | Cổng SSH Server |

Địa chỉ IP và cổng client chỉ là **ví dụ**; chúng có thể thay đổi theo mạng WSL. Trong phiên SSH, biến này thường chứa bốn giá trị; trong terminal Ubuntu mở trực tiếp từ `wsl`, biến có thể rỗng.

### Khi không thể kết nối

Trong PowerShell:

```powershell
Test-NetConnection 127.0.0.1 -Port 22
wsl -d Ubuntu hostname -I
```

- Nếu `TcpTestSucceeded` là False, kiểm tra lại Ubuntu và dịch vụ SSH.
- Nếu localhost không truy cập được trong cấu hình WSL 2 hiện tại, thử IP Ubuntu phù hợp từ `hostname -I` và kiểm tra mạng/tường lửa. IP có thể thay đổi sau khi restart WSL.
- Nếu port 22 đã được dịch vụ khác trên Windows sử dụng, xác minh đang kết nối đúng máy chủ trước khi nhập mật khẩu. So sánh hostname/kết quả SSH; điều chỉnh port nếu cần.
- Nếu bị từ chối đăng nhập, kiểm tra đúng user, mật khẩu và cấu hình xác thực SSH. Không bật rộng quyền truy cập hoặc vô hiệu hóa tường lửa chỉ để vượt qua lỗi.

## 4. Ghi log trong Tera Term

1. Trong Tera Term, chọn **File → Log...**.
2. Chọn tên và nơi lưu trên Windows, ví dụ `practice.log`.
3. Bắt đầu ghi log trước khi chạy các lệnh cần làm evidence.
4. Khi hoàn thành, dừng/đóng phiên ghi log bằng chức năng log tương ứng với phiên bản Tera Term (ví dụ **Stop Logging** hoặc nút đóng log).
5. Mở file đã lưu bằng trình soạn thảo để kiểm tra evidence.

**Phân biệt hai loại log:**

| Loại log | Nơi lưu | Nội dung |
| --- | --- | --- |
| Tera Term log | Windows, tại đường dẫn đã chọn | Nội dung terminal nhận được trong lúc ghi log |
| Batch log | Ubuntu, thư mục `logs/` của dự án | Thông tin xử lý batch do script chủ động ghi |

Không đưa mật khẩu, token hoặc dữ liệu thật của khách hàng vào log. Nên kiểm tra, che nội dung nhạy cảm trước khi chia sẻ evidence.

## 5. Tạo dự án thực hành SonySonpo

Toàn bộ lệnh từ mục này chạy trong Ubuntu (Tera Term hoặc terminal WSL).

```bash
cd ~
mkdir -p sonysonpo-practice
cd sonysonpo-practice
mkdir -p input output logs shell backup
pwd
ls -l
```

Kết quả dự kiến:

```text
/home/pineapple/sonysonpo-practice
├── input/
├── output/
├── logs/
├── shell/
└── backup/
```

| Thư mục | Vai trò |
| --- | --- |
| `input/` | File đầu vào của batch |
| `output/` | Kết quả xử lý |
| `logs/` | Nhật ký chạy batch |
| `shell/` | Chứa Shell Script `.sh` |
| `backup/` | Bản sao file dữ liệu |

`mkdir -p` tạo thư mục cha khi cần và không báo lỗi chỉ vì thư mục đã tồn tại. Các file trong dự án là file Linux, có thể mở qua `explorer.exe .` hoặc `\\wsl.localhost\Ubuntu\home\pineapple\sonysonpo-practice` trên Windows.

## 6. Tạo và xử lý file CSV

### 6.1. Tạo dữ liệu mẫu

```bash
cd ~/sonysonpo-practice
printf 'id,name,status\nAR001,Tokyo Agency,ACTIVE\nAR002,Osaka Agency,ACTIVE\nAR003,Kyoto Agency,INACTIVE\n' > input/agency.csv
cat input/agency.csv
```

Kết quả:

```csv
id,name,status
AR001,Tokyo Agency,ACTIVE
AR002,Osaka Agency,ACTIVE
AR003,Kyoto Agency,INACTIVE
```

Đây là dữ liệu **giả lập**, không phải dữ liệu nghiệp vụ thật. `printf` tạo nội dung và `>` ghi ra file; nếu file đã tồn tại, nội dung cũ bị ghi đè. Kiểm tra hoặc sao lưu trước khi tạo lại dữ liệu đã sửa.

### 6.2. Các thao tác thường dùng

| Yêu cầu | Lệnh |
| --- | --- |
| Xem thư mục hiện tại | `pwd` |
| Liệt kê file | `ls -l` |
| Xem file, kể cả file ẩn | `ls -la` |
| Đọc CSV | `cat input/agency.csv` |
| Sao lưu CSV (hỏi trước khi ghi đè) | `cp -i input/agency.csv backup/` |
| Đếm số dòng | `wc -l input/agency.csv` |
| Lọc đại lý ACTIVE | `grep ',ACTIVE$' input/agency.csv` |
| Kiểm tra bản sao | `ls -l backup/` |
| So sánh file gốc và bản sao | `diff input/agency.csv backup/agency.csv` |
| Tạo file rỗng | `touch shell/write_test.txt` |

Kết quả `wc -l` với file mẫu là `4` dòng: 1 header và 3 dòng dữ liệu. `grep ',ACTIVE$'` lấy 2 dòng dữ liệu ACTIVE; dấu `$` trong biểu thức chính quy nghĩa là cuối dòng.

### 6.3. Lọc dữ liệu bằng AWK

```bash
awk -F, 'NR==1 || $3=="ACTIVE"' input/agency.csv
```

| Thành phần | Ý nghĩa |
| --- | --- |
| `-F,` | Dùng dấu phẩy để phân tách cột |
| `NR==1` | Giữ dòng đầu tiên (header) |
| `$3=="ACTIVE"` | Chọn dòng có cột thứ ba bằng ACTIVE |
| `\|\|` | Điều kiện OR |
| `input/agency.csv` | File đầu vào |

Kết quả:

```csv
id,name,status
AR001,Tokyo Agency,ACTIVE
AR002,Osaka Agency,ACTIVE
```

Cách xử lý `awk -F,` phù hợp cho CSV mẫu đơn giản này. CSV thực tế có dấu phẩy trong trường được quote, dữ liệu nhiều dòng hoặc encoding đặc biệt cần bộ đọc CSV chuyên dụng. Nếu file từ Windows có CRLF, ký tự `\r` ở cuối cột có thể làm điều kiện so sánh bị sai; nên kiểm tra và chuẩn hóa bản sao đầu vào trước khi xử lý.

## 7. Tạo Shell Script lọc đại lý ACTIVE

Shell Script là tập hợp lệnh được lưu trong file, thường có đuôi `.sh`, để tự động chạy một quy trình nhiều bước.

### Luồng batch

```text
input/agency.csv
       ↓
Kiểm tra file đầu vào
       ↓
Lọc dòng ACTIVE bằng awk
       ↓
output/active_agency.csv
       ↓
Ghi kết quả vào logs/filter_agency.log
```

### 7.1. Tạo file script bằng vi

```bash
cd ~/sonysonpo-practice
vi shell/filter_agency.sh
```

1. Nhấn `i` để vào chế độ nhập.
2. Dán toàn bộ code bên dưới.
3. Nhấn `Esc` để về chế độ lệnh.
4. Nhập `:wq`, sau đó Enter để lưu và thoát.

```bash
#!/usr/bin/env bash
set -euo pipefail

# Xác định thư mục dự án theo vị trí script.
PROJECT_DIR="$(cd -- "$(dirname -- "${BASH_SOURCE[0]}")/.." && pwd)"
INPUT_FILE="$PROJECT_DIR/input/agency.csv"
OUTPUT_FILE="$PROJECT_DIR/output/active_agency.csv"
LOG_FILE="$PROJECT_DIR/logs/filter_agency.log"

mkdir -p "$PROJECT_DIR/output" "$PROJECT_DIR/logs"

log() {
    printf '[%s] %s\n' "$(date '+%Y-%m-%d %H:%M:%S')" "$*" | tee -a "$LOG_FILE"
}

log 'START: Filter active agencies'

if [[ ! -r "$INPUT_FILE" || ! -s "$INPUT_FILE" ]]; then
    log "ERROR: Input file is missing, unreadable or empty: $INPUT_FILE"
    exit 1
fi

# Ghi vào file tạm để không làm mất output cũ nếu xử lý thất bại.
TEMP_FILE="$(mktemp "$PROJECT_DIR/output/.active_agency.XXXXXX")"
trap 'rm -f -- "$TEMP_FILE"' EXIT

if ! awk -F, 'NR==1 || $3=="ACTIVE"' "$INPUT_FILE" > "$TEMP_FILE"; then
    log 'ERROR: Cannot filter input file'
    exit 1
fi

mv -f -- "$TEMP_FILE" "$OUTPUT_FILE"
COUNT="$(awk 'END {print (NR > 0 ? NR-1 : 0)}' "$OUTPUT_FILE")"
log "SUCCESS: $COUNT active agencies"
log "END: Output = $OUTPUT_FILE"
```

| Thành phần | Tác dụng |
| --- | --- |
| `#!/usr/bin/env bash` | Chỉ định Bash là trình chạy script |
| `set -euo pipefail` | Giúp phát hiện lỗi lệnh, biến chưa khai báo và lỗi pipeline |
| `PROJECT_DIR` | Thư mục dự án; không phụ thuộc nơi đang đứng khi chạy script |
| `[[ ... ]]` | Kiểm tra điều kiện trong Bash |
| `-r`, `-s` | Kiểm tra file đọc được và không rỗng |
| `mktemp`, `trap` | Tạo và dọn file tạm khi kết thúc |
| `mv -f` | Thay output cũ bằng kết quả mới sau khi lọc thành công |
| `tee -a` | Hiển thị log ra terminal đồng thời ghi nối tiếp vào file log |
| `exit 1` | Thoát với mã lỗi khác 0 |

Đây là batch thực hành cho CSV mẫu, chưa phải script production: chưa kiểm tra toàn bộ schema, giá trị từng cột, CRLF hoặc các CSV có quote.

### 7.2. Kiểm tra cú pháp, cấp quyền và chạy

```bash
cd ~/sonysonpo-practice
nl -ba shell/filter_agency.sh
bash -n shell/filter_agency.sh
chmod +x shell/filter_agency.sh
./shell/filter_agency.sh
echo $?
```

| Lệnh | Tác dụng |
| --- | --- |
| `nl -ba` | Hiển thị nội dung và đánh số mọi dòng, kể cả dòng trống |
| `bash -n` | Kiểm tra cú pháp Bash mà chưa thực thi script |
| `chmod +x` | Cấp quyền thực thi |
| `./shell/filter_agency.sh` | Thực thi script từ thư mục dự án |
| `echo $?` | Xem exit code của lệnh vừa chạy; `0` thường là thành công |

Có thể dùng `bash shell/filter_agency.sh` mà không cần cấp quyền execute. Phải chạy `echo $?` ngay sau lệnh cần kiểm tra, trước khi chạy lệnh khác.

### 7.3. Kiểm tra kết quả và log

```bash
cat output/active_agency.csv
wc -l output/active_agency.csv
cat logs/filter_agency.log
```

Output phải có 3 dòng (header + 2 đại lý ACTIVE). Log dự kiến chứa `START`, `SUCCESS: 2 active agencies` và `END`. Thời gian và đường dẫn thực tế phụ thuộc môi trường.

### 7.4. Test case để lấy evidence

| ID | Điều kiện kiểm thử | Kết quả mong đợi |
| --- | --- | --- |
| TC01 | File mẫu có 2 ACTIVE và 1 INACTIVE | Output có header + 2 dòng ACTIVE; exit code 0 |
| TC02 | File đầu vào chỉ có header hoặc không có ACTIVE | Output chỉ có header; exit code 0 |
| TC03 | File đầu vào không tồn tại | Log ERROR; exit code 1; không ghi đè output cũ |
| TC04 | Chạy script ở thư mục khác | Vẫn tìm được đường dẫn input/output của dự án |

Khi kiểm thử các tình huống thay đổi/mất input, sao lưu file mẫu trước và phục hồi sau khi hoàn tất. Ví dụ test TC04:

```bash
cd ~
~/sonysonpo-practice/shell/filter_agency.sh
echo $?
```

## 8. Quyền file và thư mục Linux

```bash
ls -ld ~/sonysonpo-practice/shell
ls -l ~/sonysonpo-practice/shell/filter_agency.sh
```

Ví dụ một thư mục:

```text
drwxr-xr-x 2 pineapple pineapple 4096 Dec 31 22:00 shell
```

| Thành phần | Ý nghĩa |
| --- | --- |
| `d` | Đối tượng là thư mục (`-` thường là file thông thường) |
| `rwx` | Chủ sở hữu có quyền đọc, ghi và truy cập/thực thi |
| `r-x` | Nhóm có quyền đọc và truy cập/thực thi, không có quyền ghi |
| `r-x` | User khác có quyền đọc và truy cập/thực thi |
| `pineapple pineapple` | Chủ sở hữu và nhóm sở hữu |

Với thư mục, quyền `x` cho phép đi vào/truy cập mục bên trong; với file, `x` cho phép thực thi (không tự biến mọi file thành chương trình hợp lệ).

```bash
touch ~/sonysonpo-practice/shell/write_test.txt
ls -l ~/sonysonpo-practice/shell/write_test.txt
```

Nếu `touch` báo Permission denied, kiểm tra `whoami`, owner và quyền thư mục cha. Không dùng `chmod -R 777` hoặc `sudo` để sửa mọi lỗi một cách tùy tiện.

## 9. Lệnh thường dùng trong vi/Vim và Bash

| Môi trường | Lệnh/phím | Tác dụng |
| --- | --- | --- |
| Vim | `i` | Vào chế độ nhập |
| Vim | `Esc` | Trở về chế độ Normal |
| Vim | `:w` | Lưu file |
| Vim | `:wq` | Lưu và thoát |
| Vim | `:q` | Thoát nếu không có thay đổi chưa lưu |
| Vim | `:q!` | Thoát, bỏ thay đổi chưa lưu |
| Vim | `:saveas new_file.sh` | Lưu dưới tên/đường dẫn khác (trong Vim) |
| Bash/terminal | `Ctrl + C` | Gửi yêu cầu ngắt chương trình ở foreground |
| Bash/terminal | `Ctrl + Z` | Tạm dừng job hiện tại, không phải thoát chương trình |
| Bash | `jobs -l` | Xem các job của shell hiện tại và PID |
| Bash | `fg %1` | Đưa job số 1 trở lại foreground |

Nếu vô tình nhấn `Ctrl + Z` khi đang dùng Vim, chạy `jobs -l`, rồi `fg %1` (thay 1 bằng đúng số job) để trở lại Vim và dùng `:wq`.

## 10. Checklist hoàn thành phần 2

- [ ] Kết nối Tera Term vào Ubuntu bằng SSH và xác minh `SSH_CONNECTION`.
- [ ] Biết lưu log terminal thành evidence trên Windows.
- [ ] Tạo đúng cấu trúc thư mục `sonysonpo-practice`.
- [ ] Tạo file CSV mẫu và thao tác `cat`, `cp`, `wc`, `grep`, `awk`.
- [ ] Tạo, lưu, kiểm tra cú pháp và chạy được file `.sh`.
- [ ] Kiểm tra output, log và exit code.
- [ ] Hiểu quyền file, thư mục và cách trở lại Vim khi bị suspend.

## Tài liệu tham khảo

- [Ubuntu Server — OpenSSH Server](https://documentation.ubuntu.com/server/how-to/security/openssh-server/)
- [Tera Term — Manual của dự án](https://teratermproject.github.io/manual/5/en/)
- [GNU Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html)
- [GNU AWK User's Guide](https://www.gnu.org/software/gawk/manual/gawk.html)

Tiếp theo: [Phần 3 — Docker và Oracle Database](03_Docker_Oracle.md).
