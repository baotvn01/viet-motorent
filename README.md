# Việt Motorent — Hệ thống quản lý cho thuê xe máy

BTL Nhóm 9 — Học phần Nhập môn Công nghệ Phần mềm (IT40)

Đề tài: *Phát triển phần mềm quản lý cho thuê xe máy Việt Motorent*

## Thành viên

- Trà Hữu Minh
- Nguyễn Ngọc
- Nguyễn Phi Sơn
- Trần Việt Thanh

## Kiến trúc & công nghệ

- **Nền tảng**: ASP.NET Core MVC (.NET 10), Razor Views — 1 project duy nhất (không tách frontend riêng)
- **Giao diện**: AdminLTE 3 (Bootstrap 4) + Font Awesome 6 — đã tải sẵn vào `wwwroot/lib/`, chạy offline hoàn toàn, không cần Internet
- **Cơ sở dữ liệu**: SQL Server (dùng LocalDB có sẵn khi cài Visual Studio, không cần cài SQL Server riêng)
- **ORM**: Entity Framework Core 9 (Code First + Migrations)
- **Xác thực**: ASP.NET Core Cookie Authentication (đăng nhập session, không dùng JWT vì không có API tách rời)
- **Mật khẩu**: BCrypt.Net-Next (hash + verify)
- **Kiến trúc**: Phân lớp (Controller → Service → DbContext/EF Core) — xem chi tiết Chương 4 của báo cáo

## Phạm vi đã xây dựng (theo Chương 5 của báo cáo)

4/12 chức năng (chiếm hơn 33% tổng số yêu cầu):

| Module | Use case | Người phụ trách |
|---|---|---|
| MODULE-00 | UC-01 Đăng nhập hệ thống | Chưa xác nhận |
| MODULE-01 | UC-02 Tìm xe, UC-03 Đặt thuê xe | Chưa xác nhận |
| MODULE-02 | UC-04 Lập hợp đồng & thanh toán cọc | Chưa xác nhận |
| MODULE-03 | UC-05 Trả xe & tính phí phát sinh | Chưa xác nhận |

## Cấu trúc thư mục

```
CodeNhom9/
└── RentalMoto/ (tên thư mục kỹ thuật của project)
    ├── Controllers/    # AccountController, VehiclesController, RentalRequestsController, ContractsController
    ├── Models/         # 7 entity EF Core (User, Vehicle, Customer, RentalRequest, RentalContract, Payment, Feedback) + Enums
    ├── ViewModels/      # Model cho từng Razor View (Login, đặt thuê, lập hợp đồng, trả xe)
    ├── Services/         # Logic nghiệp vụ: AuthService, VehicleService, RentalRequestService, RentalContractService
    ├── Data/             # ApplicationDbContext, DbInitializer (seed dữ liệu mẫu)
    ├── Migrations/       # EF Core Migrations (tự sinh schema CSDL)
    ├── Views/            # Razor views tương ứng từng Controller
    ├── wwwroot/          # CSS/JS tĩnh (Bootstrap, jQuery có sẵn từ template)
    └── Program.cs        # Cấu hình DI, Authentication, Migrate + Seed khi khởi động
```

## Hướng dẫn chạy dự án

### Cách 1 — Visual Studio (khuyến nghị, không cần cài thêm gì)

1. Cài **Visual Studio 2022** (bản Community miễn phí) với workload **ASP.NET and web development** — đã bao gồm sẵn .NET SDK và **SQL Server Express LocalDB**.
2. Mở project `RentalMoto/RentalMoto.csproj` hoặc thư mục `RentalMoto/`.
3. Nhấn **F5** (hoặc Ctrl+F5) để build và chạy.
4. Lần chạy đầu tiên, ứng dụng tự động:
   - Tạo database `RentalMotoDb` trên `(localdb)\mssqllocaldb`
   - Áp dụng Migrations để tạo bảng
   - Sinh dữ liệu mẫu (5 tài khoản, 15 xe, 8 khách hàng)
5. Trình duyệt tự mở tại `https://localhost:xxxx` (hoặc `http://localhost:5120`).

Không cần cài Node.js, npm, MySQL hay bất kỳ công cụ nào khác.

### Cách 2 — dòng lệnh (nếu không dùng Visual Studio)

Yêu cầu: [.NET SDK 10](https://dotnet.microsoft.com/download) đã cài, và SQL Server LocalDB (đi kèm Visual Studio hoặc cài riêng qua SQL Server Express).

```bash
cd RentalMoto
dotnet restore
dotnet run
```

### Tài khoản demo

Các tài khoản nhân viên demo được gắn với danh sách thành viên. Số điện thoại để trống; email dùng miền dành riêng cho ví dụ (`.example`).

| Username | Tên hiển thị | Vai trò |
|---|---|---|
| `admin` | Nguyễn Phi Sơn | MANAGER |
| `nhanvien1` | Trà Hữu Minh | STAFF |
| `nhanvien2` | Nguyễn Ngọc | STAFF |
| `nhanvien3` | Trần Việt Thanh | STAFF |
| `khachhang1` | Nguyễn Văn A (khách demo) | CUSTOMER |

Mật khẩu demo ban đầu dùng chung là `123456`; chỉ áp dụng cho dữ liệu mẫu được seed ở môi trường demo.
Số điện thoại của khách hàng demo dùng giá trị giữ chỗ `0000000000`, không phải số liên hệ thật.
Khi chạy ở môi trường Development, các tài khoản seed cũ được nhận diện theo username và tên cũ sẽ được cập nhật tên/email demo mới. Hãy đăng xuất rồi đăng nhập lại để cookie hiển thị tên mới.

### Luồng demo đề xuất

1. Đăng nhập bằng `nhanvien1` / `123456`
2. Vào **Tìm xe** → chọn 1 xe đang "AVAILABLE" → **Đặt thuê** (nhập mã khách hàng `1`, `2` hoặc `3`)
3. Vào **Yêu cầu đặt thuê** → **Lập hợp đồng** cho yêu cầu vừa tạo (nhập tiền cọc)
4. Vào **Hợp đồng thuê** → **Ghi nhận trả xe** → xem hệ thống tự tính tiền thuê thực tế, phí trễ hạn (nếu trả sau giờ hẹn) và số tiền hoàn cọc

### Tạo lại Migration (nếu chỉnh sửa Models)

```bash
dotnet tool install --global dotnet-ef   # chỉ cần 1 lần
dotnet ef migrations add <TenMigrationMoi>
dotnet ef database update
```

## Quản lý mã nguồn bằng Git

Dự án sử dụng Git để quản lý phiên bản, quy tắc nhánh và commit message tuân theo Bảng 2.4 (Quy tắc đặt tên) trong báo cáo:
- Nhánh: `feature/rental-contract`, `fix/vehicle-status-bug`
- Commit: `feat: add rental contract creation API`, `fix: correct late fee calculation`

Chưa có URL repository Git nào được cung cấp trong thư mục dự án.

## Đã kiểm thử thực tế

Toàn bộ 4 module đã được build và chạy thử trực tiếp với SQL Server LocalDB (không chỉ đọc code):
- Build: `dotnet build` — 0 lỗi, 0 cảnh báo
- Migration: tạo và áp dụng thành công 7 bảng đúng theo ERD (Chương 4 báo cáo)
- Luồng nghiệp vụ đầy đủ: Đăng nhập → Đặt thuê xe → Lập hợp đồng → Trả xe (kiểm thử cả trường hợp trả trễ hạn) — kết quả tính phí khớp chính xác với Bảng 5.1/5.2 (Kế hoạch & Kết quả kiểm thử) trong báo cáo.
