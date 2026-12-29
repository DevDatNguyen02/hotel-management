# Quy ước API — HotelManagement backend (cho AI agents)

ABP 10.7 / .NET 10 / PostgreSQL / OpenIddict / Mapperly. Đường dẫn `*.Tên` dưới đây = `aspnet-core/src/HotelManagement.Tên`.

**Thứ bậc:** spec của tính năng → [quy-uoc-chung.md](quy-uoc-chung.md) (QUC) → file này. Hai mâu thuẫn thì DỪNG, báo.
**Ngoại lệ QUC đã chốt (giữ chuẩn ABP):** §20.3 tham số phân trang → `SkipCount/MaxResultCount/Sorting/Filter`; §20.4 định dạng lỗi → `{ error: { code, message, details, data, validationErrors } }`.

> Dự án mới, chưa có entity nghiệp vụ. Ví dụ `Room` chỉ để minh hoạ, không phải code có sẵn.

## 1. Endpoint sinh từ AppService

- `ConfigureConventionalControllers()` trong [HotelManagementHttpApiHostModule.cs](../aspnet-core/src/HotelManagement.HttpApi.Host/HotelManagementHttpApiHostModule.cs) tự sinh controller. Thêm method public vào AppService là có endpoint; CẤM viết controller cho nghiệp vụ.
- Route `/api/app/{service}`: tên class bỏ `AppService`, kebab-case.

| Method | Route |
|---|---|
| `GetAsync(Guid id)` | `GET /api/app/room/{id}` |
| `GetListAsync(input)` | `GET /api/app/room` |
| `CreateAsync(input)` | `POST /api/app/room` |
| `UpdateAsync(Guid id, input)` | `PUT /api/app/room/{id}` |
| `DeleteAsync(Guid id)` | `DELETE /api/app/room/{id}` |
| `LockAsync(Guid id)` | `POST /api/app/room/{id}/lock` |

Không chắc route → xem Swagger, CẤM đoán.

## 2. Phân tầng

| Thứ | Nơi đặt |
|---|---|
| Entity, domain service | `*.Domain/{Slice}/` |
| Enum, hằng độ dài (`RoomConsts`) | `*.Domain.Shared/{Slice}/` |
| Mã lỗi | `*.Domain.Shared/HotelManagementDomainErrorCodes.cs` |
| Interface `I{Name}AppService`, DTO | `*.Application.Contracts/{Slice}/` |
| `{Name}AppService`, mapper | `*.Application/{Slice}/` |
| Quyền | `*.Application.Contracts/Permissions/` |
| `DbSet`, cấu hình bảng | `*.EntityFrameworkCore/EntityFrameworkCore/HotelManagementDbContext.cs` |

- `{Slice}` là danh từ số nhiều: `Rooms`, `Bookings`. Namespace `HotelManagement.{Slice}`.
- Bảng: `HotelManagementConsts.DbTablePrefix` (`App`) + tên số nhiều, luôn gọi `b.ConfigureByConvention()`.
- Tên entity/field/DTO: tiếng Anh PascalCase (`RoomNumber`, `CheckInDate`). Chuỗi hiển thị: tiếng Việt qua localization.
- Một khách sạn duy nhất: multi-tenancy đã **tắt** (`MultiTenancyConsts.IsEnabled = false`). CẤM dùng `IMultiTenant`, `TenantId` trong entity nghiệp vụ.

**Chọn kiểu AppService**

1. CRUD thuần → `CrudAppService`; đặt `LocalizationResource = typeof(HotelManagementResource)` trong constructor.
2. Có chuyển trạng thái, nhiều quy tắc → kế thừa [HotelManagementAppService](../aspnet-core/src/HotelManagement.Application/HotelManagementAppService.cs), viết method tường minh.

## 3. Method

- Hậu tố `Async`, `id` là `Guid`.
- Chuyển trạng thái = method động từ riêng (`CheckInAsync`, `CancelAsync`). Điều kiện nằm trong **entity** (`booking.Cancel()`); AppService chỉ điều phối. CẤM cho client gửi thẳng `Status`.
- Danh sách chính trả `PagedResultDto<T>`; chỉ lookup nhỏ mới trả `ListResultDto<T>`.
- `Get*` CẤM ghi DB (QUC §21.3).
- Kiểm tra trùng/chồng lịch chỉ ở code là chưa đủ khi gửi đồng thời: cần ràng buộc ở DB (unique index, exclusion constraint).

## 4. DTO

- **CẤM trả entity.** Tạo DTO từ những gì màn hình cần, không chép nguyên entity.
- DTO đọc: `{Name}Dto : EntityDto<Guid>`. Cần ngày tạo thì khai thẳng `CreationTime`; không kế thừa `FullAuditedEntityDto` cho tiện.
- Danh sách: `{Name}ListItemDto` chỉ gồm cột bảng + field mà nút trên dòng cần.
- Ghi: `CreateUpdate{Name}Dto`; tách `Create{Name}Dto`/`Update{Name}Dto` khi field khác nhau.
- Lọc: `Get{Name}ListInput : PagedAndSortedResultRequestDto` + `string? Filter`.
- DTO ghi CẤM chứa `Id`, `TenantId`, `Status`, tổng tiền hay field do server quyết định.
- Validate bằng DataAnnotations với hằng tập trung: `[Required]`, `[StringLength(RoomConsts.MaxNameLength)]`. Field bắt buộc kiểu giá trị → khai nullable + `[Required]` để bắt được thiếu dữ liệu (QUC §20.7).
- Tiền: `decimal`, CẤM `float`/`double`.

## 5. Phân quyền (bắt buộc)

- Hằng trong [HotelManagementPermissions.cs](../aspnet-core/src/HotelManagement.Application.Contracts/Permissions/HotelManagementPermissions.cs), đăng ký trong `HotelManagementPermissionDefinitionProvider`, tên hiển thị `Permission:...` trong localization.

```csharp
public static class Rooms
{
    public const string Default = GroupName + ".Rooms";   // xem
    public const string Create = Default + ".Create";
    public const string Edit = Default + ".Edit";
    public const string Delete = Default + ".Delete";
}
```

- AppService tường minh: `[Authorize(...)]` trên **từng method của class**, không đặt ở interface. Đọc → `Default`; ghi/chuyển trạng thái → quyền tương ứng.
- `CrudAppService`: gán `GetPolicyName`, `GetListPolicyName`, `CreatePolicyName`, `UpdatePolicyName`, `DeletePolicyName`. ⚠ Override method CRUD mà không gọi `base` thì phải tự gọi `Check{Get|GetList|Create|Update|Delete}PolicyAsync()`, nếu không sẽ **mất kiểm tra quyền**.
- Quyền chỉ cho biết được làm hành động gì; phạm vi dữ liệu (bản ghi của ai) phải kiểm riêng.

## 6. Phân trang

- Nhận `SkipCount`, `MaxResultCount`, `Sorting`. FE gửi `MaxResultCount=10` mặc định (QUC §7.1).
- Mặc định sắp `CreationTime` giảm dần (QUC §7.5). `Sorting` từ client chỉ nhận các cột cho phép.
- Đếm tổng **sau** khi lọc, **trước** khi phân trang.

## 7. Lỗi

- Vi phạm nghiệp vụ: `throw new BusinessException(HotelManagementDomainErrorCodes.X).WithData("name", value)`.
- Mã có dạng `HotelManagement:{Entity}:{Lỗi}`. Tiền tố `HotelManagement` đã được map tới `HotelManagementResource`, nên khoá localization = nguyên mã lỗi.
- 1 mã mới = khai hằng + thêm vào `vi.json` **và** `en.json` trong `*.Domain.Shared/Localization/HotelManagement/` + bảng map FE (QUC §20.5).
- HTTP mặc định của ABP: validation 400 · chưa đăng nhập 401 · thiếu quyền 403 · `BusinessException` 403 · không tìm thấy 404 · xung đột concurrency 409. FE phân biệt bằng `error.code`, không bằng status.
- CẤM tự chế định dạng lỗi, CẤM trả stack trace hay chi tiết hạ tầng.

## 8. Mapping

- Mapperly, CẤM thêm AutoMapper. Mỗi cặp map một class trong slice:

```csharp
[Mapper(RequiredMappingStrategy = RequiredMappingStrategy.Target)]
public partial class RoomToRoomDtoMapper : MapperBase<Room, RoomDto>
{
    public override partial RoomDto Map(Room source);
    public override partial void Map(Room source, RoomDto destination);
}
```

- Chỉ map Entity → DTO. Chiều ngược lại đi qua constructor/method của entity để giữ quy tắc nghiệp vụ.

## 9. Ngày giờ

- API trả UTC có `Z` (QUC §12.1); dùng `Clock.Now`, CẤM `DateTime.Now`.
- Ngày nhận/trả phòng không kèm giờ → `DateOnly`, không đổi múi giờ.
- Đã đặt `AbpClockOptions.Kind = Utc` trong `HotelManagementDomainModule`. Cột DB là `timestamp without time zone` chứa giờ UTC (`Npgsql.EnableLegacyTimestampBehavior` đang bật); CẤM đổi riêng lẻ một trong hai.

## 10. Audit và log

- ABP AuditLogging đã bật (`UseAuditing()`), tự ghi request; CẤM tạo bảng audit riêng khi spec không yêu cầu. ABP mặc định không ghi request GET.
- Cần lịch sử thay đổi từng field → `[Audited]` trên entity. Dữ liệu nhạy cảm → `[DisableAuditing]`.
- `Logger` có sẵn trong `ApplicationService`: dùng message template (`"Booking {BookingId} cancelled"`), CẤM nội suy chuỗi.
- CẤM log mật khẩu, token, số giấy tờ tuỳ thân, thông tin thẻ của khách.

## 11. Controller viết tay

Chỉ khi AppService không làm được: webhook, callback thanh toán, luồng không phải JSON. Đặt trong `*.HttpApi/Controllers`, kế thừa [HotelManagementController](../aspnet-core/src/HotelManagement.HttpApi/Controllers/HotelManagementController.cs), gọi xuống AppService. `[AllowAnonymous]` phải khai trên từng action, kèm rate limit và xác thực chữ ký nếu là webhook.

Đăng nhập, token, đổi mật khẩu do OpenIddict + ABP Account lo; CẤM tự viết endpoint đăng nhập.

## 12. Migration và proxy Angular

- Migration: `dotnet ef migrations add <Tên>` chạy trong `aspnet-core/src/HotelManagement.EntityFrameworkCore`; áp bằng `HotelManagement.DbMigrator`.
- Đổi DTO/AppService → chạy backend rồi `abp generate-proxy -t ng` trong `angular/`. CẤM sửa tay file trong `src/app/proxy`.

## 13. Test

Quy tắc nghiệp vụ → `aspnet-core/test/HotelManagement.Domain.Tests`; AppService → `HotelManagement.Application.Tests`. Tối thiểu: ca đúng, từng ca vi phạm, ca thiếu quyền.
