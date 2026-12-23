# Dawn Bridge® NURA-FIX – Landing Page

Thư mục này chứa bản dựng landing page HTML/CSS/JS thuần (không cần build tool), thiết kế riêng theo nhận diện **Dawn Bridge® NURA-FIX** (tông vàng mật ong – cam hổ phách – nền kem sứ `#FFFBF4` – xanh slate khoa học `#1C2B45`), đồng bộ gia đình giao diện với [`10_Landing_Page_CareMIL`](../10_Landing_Page_CareMIL/).

## Cấu trúc tệp
- `index.html` – Giao diện đầy đủ các khu vực: Header (logo thật Dawn Bridge), Hero Carousel, Câu chuyện + 5 hướng hỗ trợ chính, 4 rối loạn đi kèm (tab tương tác có thước tỷ lệ & DOI), Mô phỏng khớp thần kinh Synapse tương tác (`Cân bằng ↔ Mất cân bằng`) + 5 kỹ năng vận động + 4 trụ cột phối hợp, Vòng tròn 8-Không / 4 thành phần, Khối chi tiết sản phẩm (ảnh hộp thật + 3-Tab `Thành phần | Bảng dinh dưỡng | Pháp lý & Hồ sơ`), Chuyển đổi chi tiết 4 thành phần (`Gạo mầm | L-Theanine | Vitamin D3 | Isomalt`), Đối tượng phù hợp, Hướng dẫn sử dụng (`Dùng trực tiếp | Pha cùng nước` + đối chiếu liều 3 nguồn), Bảng 16 chỉ tiêu kiểm nghiệm Việt Tín `02/05/2025` có bộ lọc, FAQ Accordion + Tài liệu tham khảo, Pre-footer gia đình, Footer thông tin pháp nhân & 2 Modal.
- `styles.css` – Hệ thống màu, typography (`Baloo 2` + `Nunito` hỗ trợ đầy đủ dấu tiếng Việt), hiệu ứng bong bóng hổ phách, animation synapse và responsive mobile/tablet/desktop.
- `app.js` – Toàn bộ dữ liệu đối chiếu nguồn và logic tương tác.
- `assets/img/` – Gồm 5 hình ảnh biên tập tạo riêng cho Nura-Fix + 5 tài nguyên trích xuất trực tiếp từ PDF gốc (`nura-fix-box-real.png`, `dawnbridge-logo-white.png`, `dawnbridge-logo-dark.png`, `cert-gmp.png`, `cert-mesti.png`, `cert-malaysia.png`).
- `Nura-Fix_Landing_Page_Standalone.html` – Phiên bản gộp một file duy nhất (HTML + CSS + JS + ảnh base64 nén) để gửi nhanh qua Zalo/Email/Drive mà không bị mất ảnh.

## Nguồn dữ liệu đối chiếu
1. `Nura-Fix - Gioi thieu san pham.pdf` (14 trang, tài liệu giới thiệu sản phẩm VN – lưu hành nội bộ).
2. `Nura-Fix - Brochure EN.pdf` (Brochure tiếng Anh: sơ đồ dẫn truyền thần kinh, 5 kỹ năng vận động, 8 nhóm đối tượng).
3. `Nura-Fix - Hop san pham (Viet Nam) 2025-04-29.pdf` (Nhãn hộp VN 2025: Nutrition Facts, 8-Không, mã vạch `9555730902229`, nhà sản xuất Omega Health Products Sdn Bhd).
4. `Ho so Tu cong bo 02/NPF/2023` (Mã hồ sơ `000.02.19.H26-240112-0002`, ngày 28/12/2023, Công ty TNHH Thực phẩm NP).
5. `Nura-Fix - Viet Tin 10376.2505 KQ thu nghiem 2025-05-02 (chung 3 SP).pdf` (16 chỉ tiêu, VILAS 1074) & COA lô `OMNF2306001` (17/07/2023).
6. `02_Ho_So_Khoa_Hoc_Thanh_Phan/03_Acid_Amin_Va_Choline/ING-008_L-theanine.md` (đảm bảo cân bằng khoa học, không phóng đại công dụng điều trị).

## Cách xem nhanh
Mở trực tiếp `index.html` hoặc `Nura-Fix_Landing_Page_Standalone.html` bằng trình duyệt bất kỳ. Hoặc chạy server cục bộ:
```powershell
python -m http.server 8080
```

## Checklist xác minh trước khi công bố thương mại
1. **Vitamin D3:** Brochure EN cũ in `100 IU`; Nhãn hộp VN 29/04/2025, TCB `02/NPF/2023` và Deck VN trang 10 đều ghi **`1.000 IU / gói 3 g`** (`33.333 IU / 100 g`). Cần cập nhật brochure EN và xác nhận hàm lượng thực tế theo lô.
2. **Lỗi đánh máy trong Deck VN trang 3:** Tiêu đề trang 3 ghi nhầm `NURA-ZEN CÔNG DỤNG` thay vì `NURA-FIX`, và cụm `vận động thôi` thay vì `vận động thô`. Landing page đã sửa thành **NURA-FIX** và **vận động thô**.
3. **Định lượng L-theanine & gạo mầm:** Nhãn hộp VN & TCB liệt kê `Gạo nảy mầm, Isomalt, L-theanine, Vitamin D3` nhưng không in riêng mg. Cần xác nhận specification/COA chính thức cho con số `500 mg` gạo lứt nảy mầm (lưu ý không đồng nhất 500 mg gạo mầm với 500 mg GABA tinh khiết) và `200 mg` L-theanine.
4. **Khác biệt nhà sản xuất & liều dùng:** TCB 2023 ghi Dawn Bridge Sdn Bhd, còn nhãn hộp 2025 ghi `Omega Health Products Sdn Bhd` sản xuất. Liều dùng cũng khác nhau giữa nhãn phụ VN (`1 gói/ngày`), Brochure EN (`1–3 gói/ngày`, `150 ml` nước) và HDSD VN (`trẻ >1 tuổi: 1–2 gói/ngày; người lớn: 2–3 gói/ngày`, `50 ml` nước ấm `50–60°C`).
5. **Tuân thủ pháp lý & DOI:** Deck VN gốc có nhãn *“TÀI LIỆU LƯU HÀNH NỘI BỘ”*. Ngôn từ trên landing page đã được điều chỉnh theo hướng thực phẩm bổ sung (hỗ trợ dinh dưỡng, kèm khuyến cáo *không phải là thuốc...*). Cần kiểm tra lại mã DOI SPARK trang 8 (`10.1177/1362361323119319` – nghi thiếu 1 chữ số cuối) và nối CRM/API thật cho form tư vấn khi go-live.
