# Design token & quy ước giao diện — HotelManagement (cho AI agents)

Angular 22 + ABP 10.7 + **LeptonX Lite 5.7** (trên Bootstrap 5.3). Giữ nguyên LeptonX: CẤM thêm UI kit khác (PrimeNG, Material...), CẤM dựng design system riêng.

**Thứ bậc:** [quy-uoc-chung.md](quy-uoc-chung.md) (QUC) quyết định chuỗi, nhãn, hành vi; file này quyết định màu, class, component.

## 1. Thứ tự chọn khi làm UI

1. Component ABP có sẵn (§5)
2. Class Bootstrap/LeptonX (`card`, `btn btn-primary`, `row g-3`)
3. SCSS riêng của component, dùng biến `--bs-*` / `--lpx-*`
4. `angular/src/styles.scss`: chỉ cho thứ dùng toàn app

CẤM hardcode mã màu, CẤM `::ng-deep`, CẤM sửa file trong `node_modules`.

## 2. Màu

| Ý nghĩa | Biến | Giá trị theme sáng |
|---|---|---|
| Chính (`--accent` trong QUC) | `--bs-primary` | `#355dff` |
| Phụ | `--bs-secondary` | `#6c5dd3` (**tím, không phải xám**) |
| Thành công | `--bs-success` | `#4fbf67` |
| Cảnh báo | `--bs-warning` | `#ff9f38` |
| Lỗi / xoá | `--bs-danger` | `#c00d49` |
| Thông tin | `--bs-info` | `#438aa7` |
| Xám | `--bs-light` | `#bbb` |
| Chữ | `--bs-body-color` | `#686b6e` |
| Viền | `--bs-border-color` | `#e7e9ec` |
| Nền thẻ | `--lpx-card-bg` | `#ffffff` |

- Cần độ trong suốt: `rgba(var(--bs-primary-rgb), .1)`.
- ⚠ Đổi `--bs-primary` hay `--lpx-primary` **không** đổi hết màu: nút và ô nhập có màu biên dịch cứng trong CSS của theme. Muốn đổi màu thương hiệu thì làm thành một việc riêng.

**Badge trạng thái (QUC §16)**

| Trạng thái | Class |
|---|---|
| Hoạt động | `badge bg-success soft` |
| Vô hiệu hoá / Bị khoá | `badge bg-light text-dark` |
| Lỗi / Thất bại | `badge bg-danger soft` |
| Đang xử lý / Chờ | `badge bg-warning soft` |

Badge luôn có chữ, không chỉ dựa vào màu. Trạng thái khách sạn (phòng trống, đang ở, đang dọn...) lấy màu theo spec; spec không nói → DỪNG, hỏi.

## 3. Chữ, khoảng cách, bo góc

- Font `Inter` do theme nạp; nội dung `0.875rem` (14px). CẤM nạp thêm font.
- Khoảng cách: class Bootstrap `m-*`, `p-*`, `g-*`, `gap-*` (0–5).
- Bo góc: `--bs-border-radius` 8px · `-sm` 7px · `-lg` 9px · `-pill`. Thẻ, nút, ô nhập đã có sẵn, không khai lại.
- Bóng: thẻ và dialog dùng bóng của theme, không thêm.
- Breakpoint: sm 576 · md 768 · lg 992 · xl 1200 · xxl 1400. Dùng lưới Bootstrap trước khi viết media query.

## 4. Icon

Font Awesome (`fas fa-*`) như `route.provider.ts` đang dùng. Bootstrap Icons cũng đã nạp nhưng không trộn hai bộ trong cùng màn. Nút chỉ có icon phải có `aria-label`.

## 5. Component

| Cần | Dùng | Import từ |
|---|---|---|
| Khung trang + tiêu đề | `<abp-page [title]>` | `@abp/ng.components/page` |
| Bảng | `<ngx-datatable default [list]>` + `ListService` | `@swimlane/ngx-datatable`, `@abp/ng.theme.shared`, `@abp/ng.core` |
| Dialog | `<abp-modal [(visible)] [busy]>` | `@abp/ng.theme.shared` |
| Nút có spinner | `<abp-button [loading]>` | `@abp/ng.theme.shared` |
| Xác nhận xoá | `ConfirmationService.warn()` | `@abp/ng.theme.shared` |
| Toast | `ToasterService` | `@abp/ng.theme.shared` |
| Ẩn theo quyền | `*abpPermission` | `@abp/ng.core` |
| Chặn route theo quyền | `permissionGuard` + `requiredPolicy` | `@abp/ng.core` |
| Chuỗi hiển thị | pipe `abpLocalization` | `@abp/ng.core` |
| Menu ⋮ | `ngbDropdown` | `@ng-bootstrap/ng-bootstrap` |

- `ListService` lo phân trang, sắp xếp, tìm kiếm (debounce 300ms mặc định); không viết lại.
- `ConfirmationService` và toast hiển thị bằng **innerHTML**. Tên bản ghi do người dùng nhập phải qua `escapeHtmlChars` (`@abp/ng.core`) trước khi ghép vào chuỗi.
- Nhãn mặc định của hộp xác nhận không đúng QUC §9.3 → truyền `yesText`, `cancelText`.
- `abp-modal` tự cảnh báo khi đóng form đang nhập dở; CẤM bật `suppressUnsavedChangesWarning` (QUC §8.7).

## 6. Bố cục màn danh sách

```html
<abp-page [title]="'::Rooms' | abpLocalization">
  <div class="card">
    <div class="card-body">
      <!-- toolbar: tìm kiếm, bộ lọc, Xóa bộ lọc ... Tạo mới (QUC §7.12) -->
      <!-- ngx-datatable -->
    </div>
  </div>
</abp-page>
```

- Nút chính `btn btn-primary`; Hủy `btn btn-outline-primary`; Xoá `btn btn-danger`; Xóa bộ lọc `btn btn-link`.
- Form: `form-label` + `form-control` / `form-select`, chia cột bằng `row g-3`.
- Loading bảng: class `placeholder` của Bootstrap.

## 7. Tổ chức component

- Standalone component, mỗi component 3 file `.ts` / `.html` / `.scss`, như `angular/src/app/home/`. Không tạo file `.scss` rỗng.
- Mỗi tính năng một thư mục `angular/src/app/{feature}/` có `{feature}.routes.ts`, nạp lazy trong `app.routes.ts`; menu khai trong `route.provider.ts`.
- Dùng `@if` / `@for`, `inject()`, signal cho state. CẤM thêm vào `SharedModule` khi chỉ một màn dùng.
- Class tự đặt: kebab-case, tiền tố tên tính năng (`booking-calendar-cell`).
