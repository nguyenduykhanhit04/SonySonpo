# 01 — WSL và Ubuntu

> Tài liệu thực hành SonySonpo | Phần 1/3: Thiết lập môi trường Linux trên Windows

## Mục tiêu

- Hiểu sự khác nhau giữa Windows, WSL và Ubuntu.
- Cài đặt, khởi động và kiểm tra môi trường Linux.
- Biết đang dùng terminal nào, user nào và dữ liệu được lưu ở đâu.
- Chuẩn bị cho phần SSH, Tera Term và Shell Script.

## 1. Tổng quan môi trường

| Thành phần | Vai trò |
| --- | --- |
| Windows | Hệ điều hành chính của máy tính |
| PowerShell | Công cụ dòng lệnh để thao tác với Windows và quản lý WSL |
| WSL (Windows Subsystem for Linux) | Môi trường cho phép chạy Linux trên Windows |
| Ubuntu | Bản phân phối Linux được sử dụng để thực hành |
| WSL 2 | Phiên bản WSL sử dụng nhân Linux trong máy ảo nhẹ |

```text
Windows
├── PowerShell       ← Quản lý WSL
└── WSL 2
    └── Ubuntu       ← Thực hành Linux, SSH, Shell Script
```

### Thông tin môi trường thực hành

| Thông tin | Giá trị |
| --- | --- |
| Distribution | Ubuntu |
| Linux user | pineapple |
| Hostname (theo kết quả đã thực hành) | Pineapple |
| Kiến trúc đã ghi nhận của Windows | X64 / AMD64 |
| Thư mục home Linux | `/home/pineapple` |
| Mật khẩu | Sử dụng mật khẩu đã thiết lập khi cài Ubuntu |

**Lưu ý bảo mật:** Không ghi mật khẩu thật vào tài liệu, log hoặc Git. Nếu mật khẩu lab đang trùng với tên user, nên đổi sang mật khẩu riêng bằng `passwd` trong Ubuntu. Không dùng mật khẩu của hệ thống công ty cho môi trường này.

## 2. Kiểm tra kiến trúc Windows

Kiến trúc giúp lựa chọn đúng bản cài đặt của phần mềm (ví dụ Docker Desktop hoặc Tera Term).

### Cách 1: Windows Settings

1. Nhấn `Windows + I`.
2. Chọn **System → About**.
3. Xem mục **System type**.

### Cách 2: PowerShell

```powershell
$env:PROCESSOR_ARCHITECTURE
```

Ví dụ kết quả:

```text
AMD64
```

Biến trên phản ánh kiến trúc tiến trình Windows đang chạy. Để kiểm tra trực tiếp kiến trúc hệ điều hành:

```powershell
[System.Runtime.InteropServices.RuntimeInformation]::OSArchitecture
```

Ví dụ kết quả:

```text
X64
```

| Giá trị | Ý nghĩa |
| --- | --- |
| AMD64 / X64 | Kiến trúc x86-64; có thể dùng CPU Intel hoặc AMD |
| ARM64 | Kiến trúc ARM 64-bit |
| X86 | Kiến trúc x86 32-bit |

`AMD64` không có nghĩa máy tính bắt buộc phải sử dụng CPU hãng AMD.

## 3. Cài đặt và kiểm tra WSL

**Môi trường chạy lệnh:** Windows PowerShell. Chỉ cần mở với quyền Administrator khi việc cài đặt/cập nhật yêu cầu quyền này.

### 3.1. Danh sách các bản Linux có thể cài đặt

```powershell
wsl --list --online
```

### 3.2. Cài Ubuntu (chỉ thực hiện nếu chưa cài)

```powershell
wsl --install -d Ubuntu
```

Nếu Windows yêu cầu khởi động lại, hãy thực hiện rồi mở Ubuntu lần đầu để tạo Linux username/password. Mật khẩu nhập trên terminal Linux thường không hiển thị ký tự — đây là hành vi bình thường.

### 3.3. Kiểm tra Ubuntu đã cài đặt

```powershell
wsl -l -v
```

Ví dụ:

```text
  NAME      STATE      VERSION
* Ubuntu    Running    2
```

| Cột | Ý nghĩa |
| --- | --- |
| NAME | Tên bản phân phối Linux |
| STATE | Trạng thái Running hoặc Stopped |
| VERSION | Phiên bản WSL 1 hoặc WSL 2, không phải phiên bản Ubuntu |
| `*` | Bản phân phối mặc định |

Nếu đã có Ubuntu và VERSION là 2, không cần cài đặt lại. Để biết phiên bản Ubuntu thật, vào Ubuntu và chạy `cat /etc/os-release`.

### 3.4. Bảng lệnh WSL thường dùng

| Lệnh (PowerShell) | Tác dụng |
| --- | --- |
| `wsl -l -v` | Liệt kê các bản Linux đã cài, trạng thái và phiên bản WSL |
| `wsl --status` | Xem cấu hình/trạng thái tổng quan WSL |
| `wsl --version` | Xem phiên bản cấu phần WSL (với WSL hỗ trợ lệnh này) |
| `wsl` | Mở bản Linux mặc định |
| `wsl -d Ubuntu` | Mở cụ thể Ubuntu |
| `wsl --terminate Ubuntu` | Dừng riêng bản phân phối Ubuntu |
| `wsl --shutdown` | Dừng tất cả bản phân phối đang chạy và VM WSL 2 |
| `wsl --update` | Cập nhật WSL |
| `wsl --list --online` | Xem bản phân phối có thể cài |
| `wsl --install -d Ubuntu` | Cài Ubuntu nếu chưa có |
| `wsl --help` | Xem trợ giúp đầy đủ |

**Chú ý:** `wsl --shutdown` có thể làm gián đoạn SSH, tác vụ đang chạy và Docker nếu Docker Desktop sử dụng WSL 2. Lưu công việc và dừng tác vụ an toàn trước khi chạy. Không dùng `wsl --unregister` để sửa lỗi thông thường vì lệnh này xóa bản phân phối cùng dữ liệu Linux của nó.

## 4. Khởi động Ubuntu và kiểm tra thông tin

Trong PowerShell:

```powershell
wsl -d Ubuntu
```

Sau khi chuyển sang Ubuntu, prompt có thể trông như sau:

```text
PS C:\Users\ADMIN> wsl -d Ubuntu
pineapple@Pineapple:/mnt/c/Users/ADMIN$
```

`PS ...>` và `pineapple@Pineapple:...$` là dấu nhắc của terminal, **không phải phần cần sao chép vào lệnh**.

### Các lệnh chạy trong Ubuntu

```bash
whoami
hostname
pwd
cat /etc/os-release
uname -m
```

| Lệnh | Tác dụng | Ví dụ kết quả |
| --- | --- | --- |
| `whoami` | Xem user Linux hiện tại | `pineapple` |
| `hostname` | Xem tên máy chủ | `Pineapple` |
| `pwd` | Xem thư mục hiện tại | `/mnt/c/Users/ADMIN` |
| `cat /etc/os-release` | Xem tên và phiên bản bản phân phối | Ubuntu và VERSION_ID |
| `uname -m` | Xem kiến trúc Linux | `x86_64` |
| `id` | Xem UID, GID và nhóm của user | Phụ thuộc máy |
| `exit` | Thoát phiên Ubuntu về PowerShell | Prompt quay về `PS ...>` |

Ví dụ:

```text
pineapple@Pineapple:/mnt/c/Users/ADMIN$ whoami
pineapple
pineapple@Pineapple:/mnt/c/Users/ADMIN$ hostname
Pineapple
pineapple@Pineapple:/mnt/c/Users/ADMIN$ pwd
/mnt/c/Users/ADMIN
```

## 5. Hiểu cấu trúc thư mục và nơi lưu dữ liệu

WSL cho phép truy cập cả hệ thống file Linux và ổ đĩa Windows:

| Đường dẫn | Giải thích |
| --- | --- |
| `/` | Thư mục gốc Linux |
| `~` hoặc `/home/pineapple` | Thư mục cá nhân của user pineapple |
| `/mnt/c` | Ổ C: của Windows được mount vào Linux |
| `/mnt/c/Users/ADMIN` | Tương ứng `C:\Users\ADMIN` trên Windows |
| `/etc` | File cấu hình hệ thống Linux |
| `/var/log` | Một số log của hệ thống/dịch vụ |

Chuyển về thư mục home trước khi bắt đầu thực hành:

```bash
cd ~
pwd
ls -la
```

Kết quả `pwd` dự kiến là `/home/pineapple`. Dự án thực hành ở phần tiếp theo sẽ lưu ở `/home/pineapple/sonysonpo-practice`, không tự động xuất hiện dưới `C:\Users\ADMIN`.

### Mở thư mục Linux bằng Windows Explorer

Trong Ubuntu, chạy:

```bash
explorer.exe .
```

Lệnh mở thư mục Linux hiện tại bằng File Explorer. Cũng có thể truy cập qua đường dẫn `\\wsl.localhost\Ubuntu\home\pineapple` nếu tên distribution đúng là Ubuntu.

**Khuyến nghị:** Làm việc với file Shell Script trong home Linux để giữ quyền file và hiệu năng phù hợp. Không chỉnh trực tiếp các file hệ thống WSL nằm trong thư mục dữ liệu nội bộ của ứng dụng Windows.

## 6. Xử lý lỗi thường gặp

| Hiện tượng | Cách kiểm tra/xử lý |
| --- | --- |
| `wsl` không được nhận diện | Kiểm tra WSL đã được cài và phiên bản Windows hỗ trợ |
| Không tìm thấy distribution Ubuntu | Chạy `wsl -l -v` để lấy đúng tên distribution |
| `command not found` khi chạy lệnh Windows trong Ubuntu | Thoát bằng `exit` rồi chạy lệnh trong PowerShell |
| Mật khẩu Linux không hiện khi nhập | Tiếp tục nhập và Enter; terminal thường ẩn ký tự |
| Không đúng thư mục thực hành | Chạy `pwd`, sau đó `cd ~` |
| SSH không còn chạy sau khi dừng WSL | Khởi động Ubuntu rồi kiểm tra dịch vụ SSH theo phần 2 |

## 7. Checklist hoàn thành phần 1

- [ ] Biết kiến trúc Windows là X64/AMD64 hay ARM64.
- [ ] Kiểm tra được Ubuntu bằng `wsl -l -v`.
- [ ] Mở được Ubuntu bằng `wsl -d Ubuntu`.
- [ ] Thực hiện được `whoami`, `hostname`, `pwd`.
- [ ] Phân biệt được thư mục Linux và ổ đĩa Windows.
- [ ] Biết khi nào dùng `exit`, `wsl --terminate` hoặc `wsl --shutdown`.

## Tài liệu tham khảo

- [Microsoft Learn — Basic commands for WSL](https://learn.microsoft.com/en-us/windows/wsl/basic-commands)
- [Microsoft Learn — Install WSL](https://learn.microsoft.com/en-us/windows/wsl/install)
- [Microsoft Learn — Accessing network applications with WSL](https://learn.microsoft.com/en-us/windows/wsl/networking)

Tiếp theo: [Phần 2 — Tera Term, SSH và Linux Shell](02_TeraTerm_Linux_Shell.md).
