# Drunken Goddess Reflux — Việt hóa

Bản patch tiếng Việt cho **Drunken Goddess Reflux** 


---

## Yêu cầu

- **Drunken Goddess Reflux** bản Windows, **cùng build UE 5.8.4** 
- Khác phiên bản game có thể gây crash khi mở game — hãy xem mục [Khôi phục](#khôi-phục).

## Cài đặt

1. Tải cả **3 file** trong repo (hoặc mục **Releases**):
   ```
   zzz_DrunkenGoddess_VI_P.pak
   zzz_DrunkenGoddess_VI_P.utoc
   zzz_DrunkenGoddess_VI_P.ucas
   ```
2. Chép cả 3 vào thư mục:
   ```
   ...\Drunken Goddess Reflux\PUKEY_GODDESS_SHOT_TRICK\Content\Paks\
   ```
3. Nếu máy đã có bản Việt hóa cũ, xóa/ghi đè trước — không để 2 bản cùng lúc.
4. Vào game → **Settings → Language → English**.
   (Patch chèn tiếng Việt vào slot "en" — để ngôn ngữ khác sẽ không thấy tiếng Việt.)

## Gỡ cài đặt / Khôi phục

- Gỡ: xóa 3 file trên khỏi thư mục `Paks`, game trở về tiếng Anh gốc.
- Nếu lỡ đè file của mod khác: tải lại game hoặc khôi phục từ backup `Paks` bạn đã lưu trước khi cài.
- Trước khi cài, nên backup nguyên thư mục `Paks` (chỉ vài trăm MB) để hoàn tác nhanh.

## FAQ

| Triệu chứng | Nguyên nhân / cách xử lý |
|---|---|
| Mở game màn hình đen rồi tự tắt | Sai phiên bản game so với build patch hỗ trợ → xóa 3 file mod, khôi phục bản gốc; chỉ dùng patch trên đúng build UE 5.8.4 |
| Vào game vẫn thấy tiếng Anh | ① Ngôn ngữ game chưa đặt **English**; ② tên file thiếu `zzz_`/`_P`; ③ còn sót bản Việt hóa cũ |
| Text hiện ô vuông/dấu lỗi | Font game thiếu glyph — báo lại kèm ảnh chụp màn hình |
| Có tiếng Việt nhưng một số chỗ vẫn tiếng Anh | Một số text nằm ngoài 17 bảng được patch (ví dụ text vẽ trong texture) — báo lại để xem xử lý được không |

## Nội dung patch

- 17 bảng `DA_LocalizeTextData_*` (hội thoại theo phase, sự kiện, battle, UI, item, thành tích, hệ thống…) + `DT_StaffRoll` (credit).
- Giữ nguyên tên riêng: Femme Soule, Pandemonium, các loại rượu (Hellmouth, Lucifabsinthe…), thuật ngữ game (Mánh say, Độ say, Xu…).
- Bản đọc tham khảo toàn bộ lời thoại: [`docs/ban-dich-day-du.txt`](docs/ban-dich-day-du.txt) *(spoiler toàn bộ nội dung game)*.

## Checksum (SHA-256)

```
75e7144577253917f6da7312ef5e585b12fb728226a22b0938323751a6b555cd  zzz_DrunkenGoddess_VI_P.pak
abe181efd9d9cf8ce294b0b67ce038639c6b5ce45c9ea1243e52b15b8ea45389  zzz_DrunkenGoddess_VI_P.ucas
26ecba5d5ba6c02378de93fdc4d040b1eb01844006a10eae498ac442c376650d  zzz_DrunkenGoddess_VI_P.utoc
```

## Ghi công & miễn trừ

- Game và toàn bộ nội dung gốc: © Alliance Arts Inc.
- Công cụ đóng gói: [retoc](https://github.com/trumank/retoc) + [repak](https://github.com/trumank/repak).
- Đây là patch fan-made, **miễn phí**, không liên kết với nhà phát triển. Vui lòng sở hữu bản game hợp lệ trước khi dùng. Không bán lại patch.

## Changelog

- **v1.0** — Bản Việt hóa hoàn chỉnh:
  - Chuẩn hóa toàn bộ 
  - Thống nhất thuật ngữ UI/gameplay 

---

### English quick install

Copy the 3 files to `...\PUKEY_GODDESS_SHOT_TRICK\Content\Paks\`, set the in-game language to **English**. Requires the same game build (UE 5.8.4). Fan translation patch only (text); all rights to the original game belong to Alliance Arts Inc.
