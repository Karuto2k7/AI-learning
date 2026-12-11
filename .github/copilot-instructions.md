# Hướng dẫn định dạng & Bảng màu (Everforest Dark Palette)

Khi chỉnh sửa hoặc tạo mới các khung ghi chú (Callout / Alert), biểu đồ hoặc thành phần HTML/CSS trong Jupyter Notebook (`.ipynb`) và tài liệu trong workspace này, hãy sử dụng bảng màu **Everforest Dark** dưới đây.

## 1. Bảng màu Everforest Dark

### Màu nền (Backgrounds)
| Tên màu | Mã Hex | Mục đích sử dụng |
| :--- | :--- | :--- |
| `bg_dim` | `#1E2326` | Nền tối sâu |
| `bg0` | `#272E33` | Nền chính (Primary background) |
| `bg1` | `#2E383C` | Nền phụ cấp 1 |
| `bg2` | `#374145` | Nền phụ cấp 2 |
| `bg3` | `#414B50` | Nền phụ cấp 3 |
| `bg4` | `#495156` | Nền phụ cấp 4 |
| `bg5` | `#4F5B58` | Nền phụ cấp 5 |

### Màu nền nhấn (Accent Backgrounds - Dùng cho nền Callout)
| Tên màu | Mã Hex | Loại Callout tương ứng |
| :--- | :--- | :--- |
| `bg_blue` | `#384B55` | **Note / Info** |
| `bg_green` | `#3C4841` | **Tip / Hint / Success** |
| `bg_yellow` | `#45443C` | **Warning / Question** |
| `bg_red` | `#493B40` | **Caution / Danger / Error / Bug** |
| `bg_purple` | `#463F48` | **Important / Example** |
| `bg_visual` | `#4C3743` | **Quote / Cite / Highlight** |

### Màu chữ và màu nhấn (Foreground & Accents - Dùng cho viền và tiêu đề Callout)
| Tên màu | Mã Hex | Vai trò |
| :--- | :--- | :--- |
| `fg` | `#D3C6AA` | **Màu chữ chính (Text mặc định trong callout)** |
| `blue` | `#7FBBB3` | Viền & tiêu đề **Note / Info** |
| `green` | `#A7C080` | Viền & tiêu đề **Tip / Success** |
| `yellow` | `#DBBC7F` | Viền & tiêu đề **Warning** |
| `red` | `#E67E80` | Viền & tiêu đề **Caution / Danger** |
| `purple` | `#D699B6` | Viền & tiêu đề **Important / Example** |
| `aqua` | `#83C092` | Nhấn phụ (Summary / Abstract / Todo) |
| `orange` | `#E69875` | Nhấn phụ (Attention / Question) |

### Màu xám & Statusline
| Tên màu | Mã Hex |
| :--- | :--- |
| `grey0` | `#7A8478` |
| `grey1` | `#859289` |
| `grey2` | `#9DA9A0` |
| `statusline1` | `#A7C080` |
| `statusline2` | `#D3C6AA` |
| `statusline3` | `#E67E80` |

---

## 2. Mẫu Callout chuẩn cho Jupyter Notebook (`.ipynb`)

> **Lưu ý quan trọng khi viết HTML Callout trong Markdown của Jupyter Notebook:**
> 1. Phải luôn có **1 dòng trống** ngay sau thẻ mở `<div ...>` và ngay sau dòng tiêu đề `<b ...>...</b>` để Markdown bên trong (danh sách `-`, in đậm, công thức LaTeX `$...$`) được render chính xác.
> 2. Để xuống dòng cho dòng kết luận (ví dụ `$$\Rightarrow$$` hoặc `$\Rightarrow$`), cần thêm 2 dấu cách ở cuối dòng liền trước hoặc dùng thẻ `<br>`.

### 📝 Note / Info (`bg_blue` + `blue`)
```html
<div style="background-color: #384B55; border-left: 4px solid #7FBBB3; color: #D3C6AA; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

<b style="color: #7FBBB3;">📝 Note:</b>

- Nội dung ghi chú...

</div>
```

### 💡 Tip / Success (`bg_green` + `green`)
```html
<div style="background-color: #3C4841; border-left: 4px solid #A7C080; color: #D3C6AA; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

<b style="color: #A7C080;">💡 Tip:</b>

- Nội dung mẹo...

</div>
```

### ⚠️ Warning (`bg_yellow` + `yellow`)
```html
<div style="background-color: #45443C; border-left: 4px solid #DBBC7F; color: #D3C6AA; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

<b style="color: #DBBC7F;">⚠️ Warning:</b>

- Nội dung cảnh báo...

</div>
```

### 🚨 Caution / Danger (`bg_red` + `red`)
```html
<div style="background-color: #493B40; border-left: 4px solid #E67E80; color: #D3C6AA; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

<b style="color: #E67E80;">🚨 Caution:</b>

- Nội dung lưu ý quan trọng...

</div>
```

### 📌 Important / Example (`bg_purple` + `purple`)
```html
<div style="background-color: #463F48; border-left: 4px solid #D699B6; color: #D3C6AA; padding: 12px 16px; border-radius: 6px; margin: 12px 0;">

<b style="color: #D699B6;">📌 Important:</b>

- Nội dung ví dụ / quan trọng...

</div>
```
