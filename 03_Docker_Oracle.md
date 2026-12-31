# 03 — Docker và Oracle Database

> Tài liệu thực hành SonySonpo | Phần 3/3: Database, SQL*Plus và Transaction

## Mục tiêu

- Hiểu Docker Image, Container và Volume trong môi trường Oracle lab.
- Khởi động Oracle Database Free và kết nối bằng SQL*Plus.
- Hiểu CDB, PDB, Tablespace, Datafile, Schema và Table.
- Tạo user nghiệp vụ, tạo bảng AGENCY và thực hành CRUD, COMMIT, ROLLBACK.
- Biết dữ liệu Oracle thực sự được lưu ở đâu và xử lý lỗi SQL*Plus thường gặp.

Các lệnh dưới đây dành cho môi trường **lab local** sử dụng dữ liệu giả lập. Không thực thi các lệnh tạo/cập nhật dữ liệu trên môi trường công ty nếu không có quyền và hướng dẫn riêng.

## 1. Tổng quan kiến trúc

```text
Windows / Docker Desktop
├── Oracle Image: container-registry.oracle.com/database/free:latest-lite
├── Container: oracle-practice
│   └── Oracle Database (FREE)
│       └── PDB: FREEPDB1
│           └── Schema: SONYSONPO_LAB
│               └── Table: AGENCY
└── Docker Volume: sonysonpo-oracle-data
    └── /opt/oracle/oradata (được mount vào Container)
```

| Thành phần | Ý nghĩa |
| --- | --- |
| Docker Image | Bản đóng gói phần mềm dùng để tạo Container |
| Docker Container | Môi trường đang chạy Oracle Database |
| Docker Volume | Nơi lưu trữ dữ liệu được Docker quản lý, độc lập với filesystem ghi tạm của Container |
| Oracle Database Free | Hệ quản trị cơ sở dữ liệu Oracle dùng cho thực hành |
| Listener | Thành phần nhận yêu cầu kết nối Oracle, thường dùng TCP port 1521 |
| SQL*Plus | Công cụ dòng lệnh để kết nối Oracle và thực thi SQL |

### Thông tin lab đã sử dụng

| Thông tin | Giá trị |
| --- | --- |
| Container | `oracle-practice` |
| Image | `container-registry.oracle.com/database/free:latest-lite` |
| Volume | `sonysonpo-oracle-data` |
| Host / port (Windows) | `127.0.0.1:1521` |
| CDB (thường dùng) | `FREE` |
| PDB / service | `FREEPDB1` |
| User quản trị | `SYSTEM` hoặc `SYS` với quyền SYSDBA |
| Tablespace nghiệp vụ | `SONYSONPO_DATA` |
| User/Schema nghiệp vụ | `SONYSONPO_LAB` |
| Bảng dữ liệu | `AGENCY` |

Mật khẩu không lưu trong tài liệu. Dùng mật khẩu riêng đã thiết lập khi khởi tạo database hoặc tạo user lab.

## 2. Phân biệt môi trường nhập lệnh

| Prompt hoặc công cụ | Nhập loại lệnh |
| --- | --- |
| `PS C:\Users\ADMIN>` (Windows PowerShell) | `docker ps`, `docker exec`, `docker logs` |
| `SQL>` (SQL*Plus) | `SHOW USER`, `SELECT`, `CREATE TABLE`, `COMMIT` |
| `pineapple@Pineapple:...$` (Ubuntu) | `cd`, `ls`, `awk`, Shell Script |

Không sao chép các dấu nhắc `PS ...>`, `SQL>` hoặc số dòng của SQL*Plus vào câu lệnh.

## 3. Chuẩn bị môi trường Docker

Các lệnh trong mục 3 và 4 chạy từ **Windows PowerShell**. Mở Docker Desktop và chờ Docker Engine sẵn sàng, sử dụng Linux containers.

```powershell
docker version
docker ps
docker ps -a
```

| Lệnh | Tác dụng |
| --- | --- |
| `docker version` | Kiểm tra thông tin Docker Client và Server |
| `docker ps` | Xem Container đang hoạt động |
| `docker ps -a` | Xem cả Container đã dừng |
| `docker images` | Xem image đã tải |
| `docker volume ls` | Xem danh sách volume |

Nếu `oracle-practice` đã tồn tại thì **không tạo lại Container**. Nếu nó đã dừng, chạy `docker start oracle-practice`, sau đó xem log theo mục 4. Nếu đang chạy, tiến thẳng đến mục 5.

### 3.1. Tải image (khi chưa có)

```powershell
docker pull container-registry.oracle.com/database/free:latest-lite
```

`latest-lite` là tag có thể thay đổi theo thời gian. Với môi trường cần tái lập chính xác, nên ghi lại tag phiên bản hoặc digest của image thực tế. Nếu registry yêu cầu đăng nhập/chấp nhận điều khoản, làm theo hướng dẫn chính thức của Oracle Container Registry.

### 3.2. Tạo volume lưu dữ liệu

```powershell
docker volume create sonysonpo-oracle-data
docker volume inspect sonysonpo-oracle-data
```

Volume cho phép Oracle giữ dữ liệu qua các lần stop/start Container và có thể gắn lại khi tạo Container phù hợp. Không xóa volume nếu muốn giữ database.

### 3.3. Tạo Container mới (chỉ khi chưa tồn tại)

Nhập một mật khẩu mạnh cho môi trường lab bằng PowerShell. Đây là mật khẩu khởi tạo theo cơ chế của Oracle image, không phải mật khẩu Ubuntu:

```powershell
$securePassword = Read-Host 'Nhap mat khau khoi tao Oracle lab' -AsSecureString
$env:ORACLE_PWD = [System.Net.NetworkCredential]::new('', $securePassword).Password
```

Sau đó chạy (mỗi dấu backtick ở cuối dòng dùng để nối dòng trong PowerShell):

```powershell
docker run -d `
  --name oracle-practice `
  -p 127.0.0.1:1521:1521 `
  -e ORACLE_PWD `
  -v sonysonpo-oracle-data:/opt/oracle/oradata `
  container-registry.oracle.com/database/free:latest-lite
```

Sau khi gửi lệnh tạo Container, xóa biến mật khẩu khỏi phiên PowerShell hiện tại:

```powershell
Remove-Item Env:ORACLE_PWD -ErrorAction SilentlyContinue
Remove-Variable securePassword -ErrorAction SilentlyContinue
```

| Tham số | Giải thích |
| --- | --- |
| `docker run` | Tạo và khởi động Container mới |
| `-d` | Chạy ở chế độ nền |
| `--name oracle-practice` | Đặt tên Container để quản lý dễ dàng |
| `-p 127.0.0.1:1521:1521` | Ánh xạ port 1521 trên localhost Windows vào port 1521 của Container; không publish rộng ra mạng |
| `-e ORACLE_PWD` | Truyền biến môi trường đã đặt cho quá trình khởi tạo |
| `-v sonysonpo-oracle-data:/opt/oracle/oradata` | Mount volume vào nơi Oracle lưu dữ liệu trong Container |

**Lưu ý bảo mật:** Dù đã xóa biến PowerShell, người có quyền quản lý Docker vẫn có thể xem biến môi trường được truyền cho Container. Cách này chỉ dùng cho lab local; môi trường thật cần cơ chế quản lý secret phù hợp. Biến khởi tạo không phải là cách đổi mật khẩu của database đã tồn tại trong volume.

## 4. Kiểm tra trạng thái Oracle

```powershell
docker ps --filter "name=oracle-practice"
docker logs -f oracle-practice
```

Cần chờ Oracle khởi tạo xong. Log có thể xuất hiện thông báo database sẵn sàng (nội dung cụ thể phụ thuộc phiên bản image). Sau khi xem đủ, nhấn `Ctrl + C` để thoát theo dõi log; lệnh này không dừng Container đang chạy ở chế độ nền.

### Lệnh quản lý Container

| Lệnh | Tác dụng |
| --- | --- |
| `docker logs --tail 100 oracle-practice` | Xem 100 dòng log gần nhất |
| `docker logs -f oracle-practice` | Theo dõi log liên tục |
| `docker start oracle-practice` | Khởi động Container đã tồn tại |
| `docker stop oracle-practice` | Yêu cầu dừng Container; ngắt các kết nối đang dùng |
| `docker restart oracle-practice` | Khởi động lại Container |
| `docker inspect oracle-practice` | Xem thông tin cấu hình; chú ý có thể chứa thông tin nhạy cảm |
| `docker exec -it ...` | Chạy một lệnh tương tác bên trong Container |

Trước khi dừng/restart, kết thúc các giao dịch và thoát SQL*Plus đúng cách. Không dùng `docker volume rm` hoặc các lệnh dọn volume nếu cần giữ dữ liệu.

## 5. Kết nối Oracle bằng SQL*Plus

### 5.1. Kết nối quyền quản trị qua OS authentication

Trong PowerShell:

```powershell
docker exec -it --user oracle oracle-practice sqlplus / as sysdba
```

Lệnh chạy SQL*Plus trong Container với user hệ điều hành `oracle`. Nếu cấu hình OS authentication như image lab đã dùng, kết nối với quyền SYSDBA không cần nhập mật khẩu. Dùng quyền cao này để quản trị, **không dùng để thao tác bảng nghiệp vụ thông thường**.

Trong SQL*Plus:

```sql
SHOW USER
SHOW CON_NAME
SHOW PDBS
```

Ví dụ user `SYS` và container ban đầu `CDB$ROOT`. Nếu đang ở CDB root, chuyển sang PDB nghiệp vụ:

```sql
ALTER SESSION SET CONTAINER = FREEPDB1;
SHOW CON_NAME
```

Kết quả dự kiến: `FREEPDB1`.

### 5.2. Kết nối bằng SYSTEM

Nếu đã thoát SQL*Plus (chạy `EXIT ROLLBACK` trước khi thoát nếu có thay đổi chưa xác nhận), từ PowerShell có thể kết nối vào service PDB bằng SYSTEM:

```powershell
docker exec -it oracle-practice sqlplus system@//localhost:1521/FREEPDB1
```

SQL*Plus sẽ hỏi mật khẩu. Nếu alias `FREEPDB1` đã được cấu hình, cách nhập ngắn bạn đã dùng cũng hợp lệ:

```powershell
docker exec -it oracle-practice sqlplus system@FREEPDB1
```

Nếu alias gây lỗi `ORA-12154`, dùng cú pháp Easy Connect `//localhost:1521/FREEPDB1` như trên. `localhost` ở đây là bên trong Container vì SQL*Plus chạy qua `docker exec`.

### 5.3. Kiểm tra kết nối và định dạng kết quả

Các lệnh sau chạy tại prompt `SQL>`:

```sql
SHOW USER
SHOW CON_NAME
SELECT 1 FROM DUAL;
SET LINESIZE 200
COLUMN FILE_NAME FORMAT A150
```

| Lệnh | Tác dụng |
| --- | --- |
| `SHOW USER` | Xem user hiện tại |
| `SHOW CON_NAME` | Xem database container hiện tại |
| `SELECT 1 FROM DUAL;` | Chạy truy vấn thử nghiệm; `DUAL` là bảng đặc biệt do Oracle cung cấp |
| `SET LINESIZE 200` | Thiết lập độ rộng hiển thị trong SQL*Plus |
| `COLUMN FILE_NAME FORMAT A150` | Hiển thị cột tên file với chiều rộng 150 ký tự |

`SET` và `COLUMN` chỉ ảnh hưởng cách SQL*Plus hiển thị kết quả, không thay đổi dữ liệu trong bảng.

## 6. CDB, PDB, Schema, Tablespace và Datafile

| Khái niệm | Giải thích |
| --- | --- |
| CDB (Container Database) | Database hỗ trợ kiến trúc nhiều container, chứa root và các PDB |
| PDB (Pluggable Database) | Database logic để ứng dụng kết nối và sử dụng; lab dùng FREEPDB1 |
| User | Tài khoản đăng nhập Oracle |
| Schema | Tập hợp các đối tượng database thuộc user, ví dụ table/index |
| Tablespace | Không gian lưu trữ logic cho các đối tượng database |
| Datafile | File vật lý Oracle dùng để lưu dữ liệu của tablespace |
| Table | Đối tượng logic chứa dữ liệu dạng dòng và cột |

```text
PDB: FREEPDB1
├── User/Schema: SONYSONPO_LAB
│   └── Table: AGENCY
│        └── Dữ liệu được cấp phát trong SONYSONPO_DATA
└── Tablespace: SONYSONPO_DATA
     └── Datafile: sonysonpo_data01.dbf
          └── Nằm trên volume Docker tại /opt/oracle/oradata/...
```

Một schema có thể sở hữu nhiều bảng, và nhiều schema có thể sử dụng cùng tablespace khi được cấp quota. Table không nhất thiết tương ứng với một file riêng trên hệ điều hành.

## 7. Kiểm tra và tạo Tablespace nghiệp vụ (một lần)

**Quyền cần thiết:** Quản trị SYSDBA hoặc SYSTEM có quyền phù hợp, đang ở PDB `FREEPDB1`. Nếu bạn đã tạo tablespace trong buổi thực hành trước, chỉ kiểm tra và bỏ qua lệnh tạo.

### 7.1. Kiểm tra trạng thái hiện tại

```sql
SHOW USER
SHOW CON_NAME
SELECT TABLESPACE_NAME FROM DBA_TABLESPACES ORDER BY TABLESPACE_NAME;
SHOW PARAMETER DB_CREATE_FILE_DEST
SET LINESIZE 200
COLUMN FILE_NAME FORMAT A150
SELECT TABLESPACE_NAME, FILE_NAME FROM DBA_DATA_FILES;
```

`DBA_TABLESPACES` và `DBA_DATA_FILES` là các view quản trị database. User nghiệp vụ thông thường có thể không được phép truy vấn chúng. `DB_CREATE_FILE_DEST` cho biết vị trí mặc định Oracle Managed Files (OMF), có thể trống nếu chưa cấu hình.

### 7.2. Tạo Tablespace

Đây là lệnh **đã sử dụng theo cấu trúc đường dẫn dự kiến của lab**. Chỉ chạy nếu `SONYSONPO_DATA` chưa tồn tại và thư mục cha đúng là vị trí đã xác minh qua `DBA_DATA_FILES`.

```sql
CREATE TABLESPACE SONYSONPO_DATA
DATAFILE '/opt/oracle/oradata/FREE/FREEPDB1/sonysonpo_data01.dbf'
SIZE 50M
AUTOEXTEND ON NEXT 10M
MAXSIZE 200M;
```

| Thành phần | Ý nghĩa |
| --- | --- |
| `CREATE TABLESPACE` | Tạo không gian lưu trữ logic |
| `DATAFILE '...'` | Chỉ định file vật lý, đường dẫn **bên trong Container** |
| `SIZE 50M` | Kích thước ban đầu 50 MB |
| `AUTOEXTEND ON NEXT 10M` | Tự mở rộng mỗi bước 10 MB khi cần |
| `MAXSIZE 200M` | Giới hạn kích thước file tối đa 200 MB |

Nếu `DB_CREATE_FILE_DEST` đã được cấu hình trỏ vào nơi lưu dữ liệu phù hợp, có thể chọn **cách thay thế** dùng Oracle Managed Files:

```sql
CREATE TABLESPACE SONYSONPO_DATA
DATAFILE SIZE 50M
AUTOEXTEND ON NEXT 10M
MAXSIZE 200M;
```

Chỉ chọn một trong hai cách; không chạy cả hai lệnh.

Kiểm tra:

```sql
SELECT TABLESPACE_NAME, STATUS
FROM DBA_TABLESPACES
WHERE TABLESPACE_NAME = 'SONYSONPO_DATA';

SELECT FILE_NAME, BYTES / 1024 / 1024 AS SIZE_MB, AUTOEXTENSIBLE,
       MAXBYTES / 1024 / 1024 AS MAX_MB
FROM DBA_DATA_FILES
WHERE TABLESPACE_NAME = 'SONYSONPO_DATA';
```

## 8. Tạo User nghiệp vụ và cấp quyền (một lần)

Trước khi tạo, kiểm tra user có sẵn hay chưa trong đúng PDB:

```sql
SELECT USERNAME, ACCOUNT_STATUS, DEFAULT_TABLESPACE
FROM DBA_USERS
WHERE USERNAME = 'SONYSONPO_LAB';
```

Nếu user đã tồn tại thì không cần tạo lại. Nếu chưa có, thực hiện dưới quyền quản trị:

```sql
CREATE USER SONYSONPO_LAB IDENTIFIED BY "<MAT_KHAU_LAB_RIENG>"
DEFAULT TABLESPACE SONYSONPO_DATA
TEMPORARY TABLESPACE TEMP
QUOTA 100M ON SONYSONPO_DATA;

GRANT CREATE SESSION, CREATE TABLE TO SONYSONPO_LAB;
```

**Thay toàn bộ `<MAT_KHAU_LAB_RIENG>` bằng mật khẩu mạnh do bạn chọn trước khi chạy; không dùng nguyên placeholder.** Kiểm tra TEMP là temporary tablespace phù hợp của PDB. Tránh ghi lệnh tạo user chứa mật khẩu vào evidence.

| Thành phần | Giải thích |
| --- | --- |
| `DEFAULT TABLESPACE` | Tablespace mặc định cho đối tượng mới của user |
| `TEMPORARY TABLESPACE` | Không gian tạm dùng cho một số thao tác SQL |
| `QUOTA 100M` | Cho phép user sử dụng tối đa 100 MB trên tablespace được chỉ định |
| `CREATE SESSION` | Cho phép đăng nhập |
| `CREATE TABLE` | Cho phép tạo bảng trong schema của mình |

Chỉ cấp quyền cần thiết, không cấp DBA cho user nghiệp vụ.

### Đăng nhập user nghiệp vụ

Trong SQL*Plus, hoàn tất transaction hiện tại trước khi đổi kết nối:

```sql
CONNECT SONYSONPO_LAB@//localhost:1521/FREEPDB1
SHOW USER
SHOW CON_NAME
SELECT 1 FROM DUAL;
```

Hoặc dùng alias đã cấu hình trong lab:

```sql
CONNECT SONYSONPO_LAB@FREEPDB1
```

Chỉ dùng một cách kết nối. SQL*Plus yêu cầu nhập password; kỳ vọng `SHOW USER` trả về `SONYSONPO_LAB`, `SHOW CON_NAME` trả về `FREEPDB1`.

## 9. Tạo bảng AGENCY và dữ liệu mẫu (một lần)

**Môi trường:** SQL*Plus, kết nối bằng `SONYSONPO_LAB`.

Kiểm tra bảng đã có:

```sql
SELECT TABLE_NAME FROM USER_TABLES WHERE TABLE_NAME = 'AGENCY';
```

Nếu đã có, chạy `DESC AGENCY` và `SELECT * FROM AGENCY;` thay vì tạo lại. Cấu trúc dưới đây là ví dụ đề xuất cho bài tập; bảng đã tạo trước đó có thể có kiểu dữ liệu/ràng buộc khác.

```sql
CREATE TABLE AGENCY (
    AGENCY_ID   VARCHAR2(10)  PRIMARY KEY,
    AGENCY_NAME VARCHAR2(100) NOT NULL,
    STATUS      VARCHAR2(10)  NOT NULL,
    CONSTRAINT CK_AGENCY_STATUS CHECK (STATUS IN ('ACTIVE', 'INACTIVE'))
) TABLESPACE SONYSONPO_DATA;

DESC AGENCY
```

| Cột | Ý nghĩa |
| --- | --- |
| `AGENCY_ID` | Mã đại lý, khóa chính, duy nhất |
| `AGENCY_NAME` | Tên đại lý, không được NULL |
| `STATUS` | Trạng thái ACTIVE/INACTIVE |

Chỉ thêm dữ liệu mẫu khi các mã tương ứng chưa có:

```sql
INSERT INTO AGENCY (AGENCY_ID, AGENCY_NAME, STATUS)
VALUES ('AR001', 'Tokyo Agency', 'ACTIVE');

INSERT INTO AGENCY (AGENCY_ID, AGENCY_NAME, STATUS)
VALUES ('AR002', 'Osaka Agency', 'ACTIVE');

INSERT INTO AGENCY (AGENCY_ID, AGENCY_NAME, STATUS)
VALUES ('AR003', 'Kyoto Agency', 'INACTIVE');

COMMIT;
```

Kiểm tra:

```sql
SET LINESIZE 160
COLUMN AGENCY_NAME FORMAT A30
COLUMN STATUS FORMAT A10
SELECT AGENCY_ID, AGENCY_NAME, STATUS FROM AGENCY ORDER BY AGENCY_ID;
```

Kết quả dự kiến (trạng thái ban đầu):

```text
AGENCY_ID  AGENCY_NAME                    STATUS
---------- ------------------------------ ----------
AR001      Tokyo Agency                   ACTIVE
AR002      Osaka Agency                   ACTIVE
AR003      Kyoto Agency                   INACTIVE
```

## 10. Các nhóm lệnh SQL cơ bản

| Nhóm | Lệnh | Tác dụng |
| --- | --- | --- |
| DDL | `CREATE TABLE`, `ALTER TABLE` | Định nghĩa/thay đổi cấu trúc database |
| DML | `INSERT`, `UPDATE`, `DELETE` | Thay đổi dữ liệu |
| Truy vấn | `SELECT` | Đọc dữ liệu |
| TCL | `COMMIT`, `ROLLBACK`, `SAVEPOINT` | Quản lý transaction |
| DCL | `GRANT`, `REVOKE` | Quản lý quyền |
| SQL*Plus | `DESC`, `SHOW`, `SET`, `COLUMN` | Hỗ trợ thao tác trong client SQL*Plus |

### Đọc và lọc dữ liệu

```sql
SELECT * FROM AGENCY;

SELECT AGENCY_ID, AGENCY_NAME
FROM AGENCY
WHERE STATUS = 'ACTIVE'
ORDER BY AGENCY_ID;

SELECT STATUS, COUNT(*) AS TOTAL
FROM AGENCY
GROUP BY STATUS
ORDER BY STATUS;
```

Từ trạng thái ban đầu, có 2 đại lý ACTIVE và 1 đại lý INACTIVE — tương ứng với kết quả lọc file CSV ở [Phần 2](02_TeraTerm_Linux_Shell.md). CSV và bảng Oracle là hai nguồn dữ liệu riêng, chưa có batch tự động import CSV vào Oracle.

## 11. Thực hành Transaction: COMMIT và ROLLBACK

Transaction là nhóm thao tác được xác nhận hoặc hủy như một đơn vị công việc. Oracle không yêu cầu lệnh `BEGIN TRANSACTION` giống một số hệ quản trị khác; DML bắt đầu transaction khi cần.

| Lệnh | Ý nghĩa |
| --- | --- |
| `SET AUTOCOMMIT OFF` | Tắt cơ chế tự động commit của SQL*Plus |
| `SHOW AUTOCOMMIT` | Kiểm tra trạng thái autocommit |
| `COMMIT;` | Xác nhận các thay đổi chưa commit trong transaction hiện tại |
| `ROLLBACK;` | Hủy các thay đổi chưa commit trong transaction hiện tại |
| `SAVEPOINT ten_diem;` | Tạo mốc trong transaction |
| `ROLLBACK TO ten_diem;` | Quay về mốc mà không nhất thiết hủy toàn bộ transaction |

### Bài 1: UPDATE rồi ROLLBACK

Điều kiện: AR001 tồn tại và đang ACTIVE. Nếu bạn đã commit trạng thái INACTIVE trong buổi học trước, hãy chọn dữ liệu lab phù hợp hoặc chủ động thiết lập lại trạng thái mẫu và commit trước khi bắt đầu test.

```sql
SET AUTOCOMMIT OFF
SHOW AUTOCOMMIT

SELECT AGENCY_ID, STATUS FROM AGENCY WHERE AGENCY_ID = 'AR001';

UPDATE AGENCY
SET STATUS = 'INACTIVE'
WHERE AGENCY_ID = 'AR001';

SELECT AGENCY_ID, STATUS FROM AGENCY WHERE AGENCY_ID = 'AR001';

ROLLBACK;

SELECT AGENCY_ID, STATUS FROM AGENCY WHERE AGENCY_ID = 'AR001';
```

| Thời điểm kiểm tra | Trạng thái AR001 trong phiên hiện tại |
| --- | --- |
| Trước UPDATE | ACTIVE |
| Sau UPDATE, chưa COMMIT | INACTIVE |
| Sau ROLLBACK | ACTIVE |

Nếu UPDATE thành công, SQL*Plus thường báo `1 row updated.`. Khi AUTOCOMMIT OFF, phiên hiện tại vẫn nhìn thấy thay đổi của chính nó trước khi commit; một phiên khác thông thường chưa thấy dữ liệu mới đã thay đổi và chưa commit.

### Bài 2: UPDATE rồi COMMIT

```sql
UPDATE AGENCY
SET STATUS = 'INACTIVE'
WHERE AGENCY_ID = 'AR001';

COMMIT;

SELECT AGENCY_ID, STATUS FROM AGENCY WHERE AGENCY_ID = 'AR001';
```

AR001 sẽ có trạng thái INACTIVE đã được xác nhận. `ROLLBACK` tiếp theo không hoàn tác được giao dịch vừa commit. Muốn thiết lập lại dữ liệu mẫu, cần một thao tác UPDATE mới và COMMIT:

```sql
UPDATE AGENCY SET STATUS = 'ACTIVE' WHERE AGENCY_ID = 'AR001';
COMMIT;
```

### Bài 3: Kiểm chứng bằng hai phiên SQL*Plus (tùy chọn)

Mở thêm một PowerShell, khởi chạy SQL*Plus kết nối user lab:

```powershell
docker exec -it oracle-practice sqlplus SONYSONPO_LAB@//localhost:1521/FREEPDB1
```

1. Ở phiên A, tắt AUTOCOMMIT rồi UPDATE AR001 thành INACTIVE; chưa commit.
2. Phiên A chạy SELECT thấy INACTIVE.
3. Phiên B chạy SELECT mới thấy giá trị đã commit trước đó (ACTIVE, nếu bắt đầu đúng trạng thái mẫu).
4. Phiên A chạy COMMIT.
5. Phiên B chạy lại SELECT; với isolation mặc định, thấy INACTIVE.
6. Phục hồi trạng thái mẫu nếu cần.

> Oracle DDL (ví dụ CREATE/ALTER/DROP/TRUNCATE) có thể gây implicit COMMIT trước khi thực thi và commit sau khi thành công. Không xen lẫn DDL vào bài test ROLLBACK DML. SQL*Plus `CONNECT` và `EXIT` thông thường cũng có thể commit; dùng `COMMIT` hoặc `ROLLBACK` một cách chủ động và `EXIT ROLLBACK` nếu muốn hủy thay đổi chưa xác nhận khi thoát.

## 12. SQL*Plus: Vì sao nó cứ hiện số 2, 3, 4?

SQL*Plus cho phép nhập câu SQL trên nhiều dòng. Số ở đầu dòng là **số dòng trong bộ đệm SQL**, không phải số lỗi, không phải kết quả UPDATE.

Ví dụ đang nhập câu SQL:

```text
SQL> UPDATE AGENCY
  2  SET STATUS = 'INACTIVE'
  3  WHERE AGENCY_ID = 'AR001';

1 row updated.

SQL>
```

Khi thấy prompt `2`, `3`, hãy nhập phần tiếp theo của câu SQL. Với `SQLTERMINATOR` mặc định, dấu `;` kết thúc và thực thi câu lệnh SQL.

### Nếu câu SQL chưa chạy

Khi đã trở lại `SQL>`:

```sql
SHOW SQLTERMINATOR
SET SQLTERMINATOR ON
SHOW SQLTERMINATOR
```

Nếu vẫn đang ở prompt số dòng và cần hủy câu đang nhập, trong phiên tương tác thường có thể nhấn `Ctrl + C` để quay về prompt `SQL>` (tránh nhấn khi một tác vụ cần giữ đang chạy), rồi kiểm tra lại SQLTERMINATOR. Nhập lại câu lệnh ở dạng đơn dòng để dễ kiểm tra:

```sql
UPDATE AGENCY SET STATUS = 'INACTIVE' WHERE AGENCY_ID = 'AR001';
```

**Lưu ý:** `AR001` là chuỗi, phải đặt trong dấu nháy đơn `'AR001'`. Thiếu nháy đơn có thể khiến Oracle hiểu đó là một tên cột/identifier. Nếu UPDATE bị lỗi hoặc chưa thực thi, không kết luận dữ liệu đã thay đổi chỉ từ câu lệnh đã gõ.

### Các lệnh điều khiển SQL*Plus

| Lệnh/ký tự | Tác dụng |
| --- | --- |
| `;` | Kết thúc và thực thi SQL khi SQLTERMINATOR là mặc định |
| `/` (trên dòng riêng) | Thực thi lại nội dung SQL hoặc PL/SQL trong bộ đệm |
| `LIST` | Xem câu SQL hiện có trong bộ đệm |
| `CLEAR BUFFER` | Xóa nội dung bộ đệm SQL (không hủy transaction) |
| `SHOW SQLTERMINATOR` | Xem ký tự kết thúc SQL |
| `SET SQLTERMINATOR ON` | Đặt về dấu kết thúc mặc định `;` |
| `SET AUTOCOMMIT OFF` | Tắt tự động commit |
| `EXIT ROLLBACK` | Thoát và rollback thay đổi chưa commit |
| `EXIT COMMIT` | Thoát và xác nhận thay đổi chưa commit |

Lệnh riêng của SQL*Plus như `SHOW USER`, `SET LINESIZE 200`, `DESC AGENCY` thường không cần dấu `;`. Trong khối PL/SQL, dấu `;` kết thúc từng câu lệnh bên trong, còn `/` trên dòng riêng dùng để gửi khối đi thực thi.

**Cẩn thận:** Không gõ `/` sau một `INSERT` hoặc `UPDATE` SQL đã chạy bằng `;` chỉ để kết thúc; `/` có thể chạy lại DML trong bộ đệm ngoài ý muốn.

## 13. Dữ liệu Oracle lưu ở đâu?

Khi thực hiện CREATE TABLE, Oracle tạo metadata và cấp phát vùng lưu trữ cho table trong database (có thể cấp phát segment muộn). Khi INSERT/UPDATE và COMMIT, dữ liệu được quản lý trong các cấu trúc và file của Oracle. Oracle không tự tạo cho mỗi bảng một thư mục hoặc file CSV trên Windows.

### 13.1. Kiểm tra table thuộc tablespace nào (user nghiệp vụ)

```sql
SELECT TABLE_NAME, TABLESPACE_NAME
FROM USER_TABLES
WHERE TABLE_NAME = 'AGENCY';
```

### 13.2. Kiểm tra file vật lý (quản trị tại FREEPDB1)

```sql
SELECT TABLESPACE_NAME, FILE_NAME
FROM DBA_DATA_FILES
WHERE TABLESPACE_NAME = 'SONYSONPO_DATA';
```

Nếu đã tạo bằng đường dẫn mục 7, datafile có thể là:

```text
/opt/oracle/oradata/FREE/FREEPDB1/sonysonpo_data01.dbf
```

### 13.3. Kiểm tra Docker volume (PowerShell)

```powershell
docker volume inspect sonysonpo-oracle-data
docker inspect --format '{{json .Mounts}}' oracle-practice
```

Bạn sẽ thấy volume được gắn vào `/opt/oracle/oradata` bên trong Container. Mountpoint do Docker báo cáo thường thuộc môi trường Linux/VM của Docker Desktop; không nhất thiết là một thư mục Windows có thể mở trực tiếp từ File Explorer.

```text
INSERT / UPDATE / COMMIT
        ↓
Oracle Database (AGENCY thuộc schema SONYSONPO_LAB)
        ↓
Tablespace / Datafile + redo và các file database liên quan
        ↓
Docker volume: sonysonpo-oracle-data
```

| Thao tác | Ảnh hưởng tới dữ liệu |
| --- | --- |
| Thoát SQL*Plus | Không xóa database; thay đổi chưa commit phụ thuộc cách thoát |
| Stop/start Container | Dữ liệu đã commit vẫn được giữ trên volume |
| Xóa Container nhưng giữ volume | Volume có thể vẫn giữ dữ liệu, cần tạo lại đúng cấu hình/image tương thích và mount đúng volume |
| Xóa volume | Có nguy cơ mất database lưu trong volume |
| Xuất file CSV | Phải thực hiện riêng; Oracle không tự xuất CSV khi INSERT |

Không sửa tay `.dbf` hoặc sao chép file khi database đang chạy để giả lập sao lưu. Dùng cơ chế export/backup Oracle phù hợp và kiểm tra khả năng phục hồi.

## 14. Evidence SQL*Plus (tùy chọn)

Trong SQL*Plus bên trong Container, dùng `SPOOL` để ghi kết quả truy vấn vào file:

```sql
SPOOL /tmp/agency_evidence.log
SHOW USER
SHOW CON_NAME
SELECT * FROM AGENCY ORDER BY AGENCY_ID;
SPOOL OFF
```

File nằm trong Container. Từ PowerShell, sao chép về thư mục Windows đang đứng:

```powershell
docker cp oracle-practice:/tmp/agency_evidence.log ./agency_evidence.log
```

Không bật spool trong lúc gõ mật khẩu hay lưu dữ liệu khách hàng thật. So sánh evidence thực tế với kết quả mong đợi, không dùng dữ liệu ví dụ để giả lập kết quả kiểm thử đã chạy.

## 15. Các lỗi thường gặp

| Hiện tượng | Nguyên nhân thường gặp và cách kiểm tra |
| --- | --- |
| Docker không kết nối được daemon | Mở Docker Desktop, chờ engine sẵn sàng, kiểm tra `docker version` |
| Container name already in use | `docker ps -a`; dùng Container có sẵn thay vì `docker run` lặp |
| `ORA-01017` | Sai thông tin xác thực hoặc kết nối nhầm PDB; kiểm tra user, password và service |
| `ORA-12154` | Không phân giải được connect identifier; kiểm tra alias hoặc dùng Easy Connect |
| `ORA-12514` | Listener chưa biết service; đợi database sẵn sàng, kiểm tra service và PDB |
| `ORA-65096` | Có thể đang tạo local user ở CDB root; chuyển đúng sang FREEPDB1 |
| `ORA-01031` | Thiếu quyền; kiểm tra user và quyền cần thiết, không cấp quyền DBA tùy tiện |
| `ORA-00942` | Table/view không tồn tại hoặc user không được cấp quyền; kiểm tra schema và tên table |
| `ORA-00904` | Identifier không hợp lệ; kiểm tra tên cột và dấu nháy đơn quanh chuỗi |
| `ORA-00001` | Trùng khóa unique/primary key; kiểm tra dữ liệu trước khi INSERT |
| `ORA-01950` | Thiếu quota trên tablespace; nhờ user quản trị kiểm tra quota |
| `ORA-01543` | Tablespace đã tồn tại; kiểm tra thay vì tạo lại |
| SQL*Plus hiện số dòng `2`, `3` | Câu SQL chưa kết thúc; kiểm tra dấu `;` và SQLTERMINATOR |
| UPDATE xong phiên khác chưa thấy | Kiểm tra transaction chưa COMMIT và cả hai phiên có vào đúng PDB/schema không |

## 16. Checklist hoàn thành phần 3

- [ ] Kiểm tra được Docker Image, Container và Volume.
- [ ] Kết nối SQL*Plus với SYSTEM/SYSDBA và chuyển đúng FREEPDB1.
- [ ] Hiểu Tablespace, Datafile, Schema và phân biệt với thư mục/file Linux.
- [ ] Kiểm tra hoặc tạo được `SONYSONPO_DATA` và `SONYSONPO_LAB`.
- [ ] Đăng nhập user nghiệp vụ, kiểm tra cấu trúc và dữ liệu bảng `AGENCY`.
- [ ] Biết dùng SELECT, WHERE, INSERT, UPDATE.
- [ ] Thực hành được AUTOCOMMIT OFF, COMMIT và ROLLBACK.
- [ ] Hiểu dấu `;`, `/` và cách nhập SQL nhiều dòng.
- [ ] Xác minh vị trí Oracle lưu dữ liệu trong Docker Volume và biết lấy evidence.

## 17. Bước học tiếp theo đề xuất

1. Ràng buộc dữ liệu: PRIMARY KEY, FOREIGN KEY, UNIQUE, CHECK, NOT NULL.
2. Truy vấn nhiều bảng với JOIN và GROUP BY.
3. Tạo SQL script `.sql` và chạy lặp qua SQL*Plus bằng `@`.
4. Kết hợp Shell Script và SQL*Plus: đọc dữ liệu từ input, kiểm tra, cập nhật Oracle, xuất log và exit code.
5. Kiểm thử batch trên dữ liệu giả lập: normal case, abnormal case và rollback khi xảy ra lỗi.

## Tài liệu tham khảo

- [Oracle Container Registry](https://container-registry.oracle.com/) — thông tin image Database Free.
- [Oracle — Run Oracle AI Database Locally](https://docs.oracle.com/en/database/oracle/agent-memory/26.4/guide/run-locally.html)
- [Oracle — SQL*Plus User's Guide and Reference](https://docs.oracle.com/en/database/oracle/oracle-database/23/sqpug/)
- [Docker Docs — Volumes](https://docs.docker.com/engine/storage/volumes/)
- [Docker Docs — docker container run](https://docs.docker.com/reference/cli/docker/container/run/)
