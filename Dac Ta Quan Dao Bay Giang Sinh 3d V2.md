# 🎄 HỒ SƠ ĐẶC TẢ TOÀN DIỆN v2.0: QUẦN ĐẢO BAY GIÁNG SINH 3D
**(CHRISTMAS FLOATING SKY ARCHIPELAGO — COMPLETE UNABRIDGED SPECIFICATION)**

> *Tài liệu này hợp nhất đầy đủ 100% nội dung từ bản đặc tả gốc `Dac_Ta_Quan_Dao_Bay_Giang_Sinh_3D.md` cùng toàn bộ các nâng cấp về kiến trúc 1 Khung HTML + Đa Module, lối chơi tự do không bảng điều khiển, phản chiếu toàn cảnh 3 mức giữ đẹp, vật lý thật vs. phi vật lý Giáng sinh, phim hoạt hình 3D không lời mở/kết, tạo hình nhân vật chuẩn giải phẫu, 2 giọng mô phỏng Sally/Linus, khu vực ẩn, NPC ẩn và chốt chặn chống nhàm chán.*

---

## I. NỀN TẢNG KỸ THUẬT, KIẾN TRÚC 1 KHUNG HTML + ĐA MODULE & HIỆU NĂNG

### 1. Công Nghệ, Kiến Trúc App Shell & Hệ Thống Đa Module ES
* **Mô hình 1 Khung `index.html` + Nhiều Module ES (`type="module"`):**
  * Chạy trực tiếp trên trình duyệt web thông qua **1 file khung `index.html` duy nhất** (chứa thẻ `<canvas>`, lớp phủ nhắc xoay ngang 16:9, thanh nhập tin nhắn/trò chuyện tự ẩn nút ở góc dưới cùng, bảng cài đặt `Esc` tối giản, `<script type="importmap">` nạp Three.js và bộ khởi chạy chính).
  * Toàn bộ đồ họa 3D (địa hình, công trình, nội thất, nhân vật, hiệu ứng hạt) được dựng bằng **hình học thủ tục (Procedural Geometry)** và vật liệu PBR/Emissive; toàn bộ âm thanh được tổng hợp trực tiếp bằng **Web Audio API** (không dùng file ảnh, model 3D hay `.mp3` bên ngoài).
* **Phân tầng thư mục Module (Nạp tĩnh cho lõi & Nạp động `import()` theo khoảng cách):**
  * `modules/core/`:
    * `engine.js`: `WebGLRenderer`, `Scene`, 3 góc nhìn Camera, Frustum Culling & bán kính rõ nét 70 đơn vị.
    * `event-bus.js`: Cơ chế truyền tin nhắn sự kiện Pub/Sub (`bus.emit` / `bus.on`) giúp gần 30 module giao tiếp không bị phụ thuộc vòng.
    * `game-state.js`: Nguồn trạng thái duy nhất (vị trí người chơi, Kẹo Gậy, Sao Vàng, giờ trong ngày, thời tiết, danh sách đảo đã mở, thú cưng đang chọn).
    * `collision.js`: **Spatial Hash Grid 3D** chia không gian quanh 70 đơn vị thành các ô `6×6×6` để kiểm tra va chạm siêu nhẹ, kết hợp **Ramp Proxy** (mặt phẳng nghiêng vô hình đặt dưới các bậc cầu thang hiển thị 3D để leo mượt không bị vấp bậc).
    * `input.js`: Điều khiển PC & Mobile đa điểm tách `touch.identifier`.
    * `audio.js`: Bộ tổng hợp Web Audio API, Voice Pool (giới hạn 16–24 nguồn âm đồng thời), Đồng hồ nhịp nhạc chung, Formant Vocal Synthesis & Web Speech API.
    * `graphics-config.js`: 3 mức hiệu năng giữ đẹp, Dynamic `pixelRatio` Scaler, nút Thoát Kẹt (Unstuck).
    * `save-system.js`: Lưu trữ bằng **`IndexedDB`** (chứa thoải mái ảnh chụp chế độ `C`, bố cục nội thất Nhà Sô Cô La & Nhà Gỗ Cá Nhân, tem sưu tầm, cá bảo tàng, trạng thái 16 đảo) với Auto-save thầm lặng mỗi 30 giây + nút Xuất/Nhập file `.json` trong menu `Esc`.
    * `locale.js`: Từ điển song ngữ Việt/Anh tối giản cho các nhãn ngắn, tên đảo, tên cá/cổ vật và menu `Esc`.
    * `debug-hud.js`: Bật/tắt bằng phím `F3` hoặc chạm giữ 3 ngón trên mobile để xem FPS, Draw Calls, Triangles, Geometry trong RAM và trạng thái `Detail / Silhouette / Dormant` của từng đảo.
  * `modules/world/`:
    * `hub-island.js` (Đảo Chính), `sky-network.js` (cầu thang, Ley Lines, khinh khí cầu, cáp treo, mây cứu hộ), `snow-weather.js` (tuyết lún Heightmap `WebGLRenderTarget 512×512`, cực quang, bão tuyết).
    * `islands-manifest.js`: Cấu hình siêu nhẹ chỉ chứa tọa độ, tầng độ cao, màu ánh sáng đặc trưng và khối bóng mờ (LOD Silhouette) của 15 đảo vệ tinh để dựng từ xa mà không cần nạp sớm file đảo.
    * `island-loader.js`: Nạp động `await import()` khi người chơi tiến vào phạm vi `90` đơn vị (trước ngưỡng rõ nét 70 đơn vị), chuyển về bóng mờ ở `70–130` đơn vị và ngủ đông/giải phóng bộ nhớ ngoài `130` đơn vị.
    * `palette-atlas.js`: Dùng HTML5 `<canvas>` ẩn `256×256` vẽ sẵn bảng màu Giáng sinh (tuyết, gỗ, bánh gừng, kẹo, pha lê, vàng, lá thông) làm `CanvasTexture`, giúp toàn bộ 16 đảo dùng chung 2–3 Material duy nhất để loại bỏ hiện tượng đứng hình biên dịch shader và giảm 80–90% Draw Calls.
  * `modules/entities/`: `character-rig.js`, `character-anim.js`, `reindeer-cart.js`, `pets.js`, `npc-ecosystem.js`.
  * `modules/islands/`: `shared-props.js` (`InstancedMesh` cho cây thông, đá, kẹo, đèn lồng, tuyết bám mái) và `island-01.js` đến `island-16-secret.js`.
  * `modules/features/`: `cutscenes.js`, `fishing.js`, `cooking.js`, `replay-15s.js`, `director-mode.js`.
* **Lưu ý vận hành:** Mở khung `index.html` qua local HTTP server hoặc static hosting để trình duyệt hỗ trợ nạp ES Modules (`import()`), không mở trực tiếp qua `file:///`.

### 2. Chống Đứng Máy Lúc Mở Game & Bảo Vệ Vòng Lặp Trình Duyệt
* **Cold-Start & Shader Pre-warming:** Khởi tạo hình học thủ tục theo từng mảnh nhỏ qua các khung hình (*Time-sliced Initialization*) ngay lúc màn hình 3D mở đầu đang quay chậm; chạy trước `renderer.compile` cho vật liệu dùng chung và mặt phản chiếu trước khi người chơi bấm *Bắt đầu*.
* **Bảo vệ thời gian, âm thanh & GPU:**
  * Kích hoạt `AudioContext.resume()` đúng khoảnh khắc người chơi chạm nút *Bắt đầu*.
  * Kẹp giới hạn `dt = Math.min(rawDt, 0.05)` và lắng nghe `visibilitychange` để đóng băng vật lý, tạm dịu âm thanh khi chuyển tab hoặc có cuộc gọi đến (tránh rơi xuyên đảo khi quay lại).
  * Lắng nghe `webglcontextlost` / `webglcontextrestored` để tự khôi phục RenderTarget phản chiếu, bảng màu và cảnh 3D nếu GPU bị thu hồi trên mobile.

### 3. Chuẩn Hóa Khung Hình Ngang 16:9 & Điều Khiển Đa Thiết Bị
* **PC:** `WASD` di chuyển, `Space` nhảy / nâng độ cao bay (tích hợp *Coyote Time `0.1s`* và *Jump Buffering `0.1s`* tránh hụt mép cầu thang), `Ctrl` hạ độ cao, `Shift` chạy nhanh / tăng tốc xe, chuột xoay góc nhìn, cuộn chuột / phím `1–8` chọn vật phẩm trên Ba-lô vật lý, `F` tương tác, `E` lên/xuống xe, `V` chuyển 3 góc nhìn, `M` góc nhìn Sa bàn, `C` chế độ chụp ảnh, `Enter` mở thanh trò chuyện, `Esc` mở cài đặt nhỏ.
* **Mobile (Xoay ngang 16:9):**
  * Nếu ở màn hình dọc thì hiện lớp phủ nhắc xoay ngang; chạm *Bắt đầu* tự động kích hoạt **Fullscreen API** và `screen.orientation.lock('landscape')`, kèm nút dự phòng *"Chơi ngay (Xoay giao diện)"* xoay container bằng CSS `90deg` cho iOS Safari.
  * **Tách `touch.identifier` đa điểm độc lập:** Vùng trái khóa cho Joystick ảo (kéo trong 60% đi bộ, kéo sát viền chạy nhanh kèm rung haptic nhẹ), vùng phải xoay camera (có thanh trượt chỉnh độ nhạy) + nút ngữ cảnh thông minh tự đổi biểu tượng theo hành động (Nhảy, Tương tác, Câu cá, Ném cầu tuyết, Lái xe); cảm biến nghiêng (Gyroscope) hỗ trợ lái xe bay có vùng trễ (Deadzone) ở giữa.
* **Hỗ trợ tương tác & An toàn địa hình:**
  * **Magnetic Interaction Cone:** Vùng bắt điểm hình nón phía trước nhân vật trong tầm `2.5` đơn vị làm sáng viền ấm nhẹ vật thể nhỏ đang hướng tới để bấm trúng không cần hồng tâm to giữa màn hình.
  * **Camera Spring-Arm Raycast:** Thu ngắn khoảng cách camera mượt mà khi đứng sát tường Nhà Sô Cô La hoặc vách Hang Nấm (Đảo 10) để không xuyên tường.
  * **Gờ tuyết hãm mép vực:** Rìa đảo không có lan can đặt dải tuyết ma sát cao rộng `0.5` đơn vị tự động hãm tốc độ trượt chân (vẫn nhảy qua được nếu chủ động bấm nhảy).

### 4. Cơ Chế Tối Ưu Tầm Nhìn FOV, Bán Kính 70 Đơn Vị & 3 Góc Nhìn
* **Vùng Rõ Nét (0–70 đơn vị) & Frustum Culling:** Chỉ kích hoạt đồ họa cao cấp, đổ bóng, chuyển động AI của NPC, hạt tuyết và cá bơi cho đối tượng trong góc nhìn FOV và bán kính `70` đơn vị (giữ thêm vùng đệm ánh sáng `+15°` quanh mép FOV để ánh sáng hắt không chớp tắt).
* **Vùng Mờ Nghệ Thuật (> 70 đơn vị):** Từ `60–75` đơn vị áp dụng sương mù chuyển tiếp mềm (Radial Depth Fog & Soft Dissolve). Các đảo ngoài 70 đơn vị chỉ hiển thị bóng mờ nghệ thuật (Low-poly Silhouette) và các **Cột Mốc Ánh Sáng Xuyên Sương** (chùm sáng Hải Đăng Đảo 9, cột Cực Quang Đảo 3, vòng đu quay sáng đèn Đảo 5) làm la bàn tự nhiên trên bầu trời.
* **Hệ Thống 3 Góc Nhìn Camera:**
  1. *Góc nhìn Thứ 3:* Bám sau lưng nhân vật.
  2. *Góc nhìn Thứ 1:* Nhập vai trực tiếp, thấy rõ đôi tay đeo găng len cầm cần câu uốn cong, gậy phép, bánh quy, tách cacao bốc khói hoặc dây cương xe tuần lộc.
  3. *Góc nhìn Bao Quát Sa Bàn 70 Đơn Vị:* Camera lùi xa lên cao nghiêng 45° quan sát toàn cảnh khu vực như sa bàn thu nhỏ (tích hợp *Dithered X-Ray Fade* làm mờ các đảo tầng trên che khuất nhân vật); cho phép chạm/click trực tiếp lên mặt đảo để tạo đường dẫn bụi sao vàng, xem luồng cá dưới băng hoặc ra lệnh cho thú cưng.

### 5. Hệ Thống Phản Chiếu Toàn Cảnh & Bộ Tinh Chỉnh 3 Mức Hiệu Năng (Giữ Đẹp Ở Mọi Mức)
* **Phản chiếu bắt buộc ở CẢ 3 MỨC HIỆU NĂNG:** Mọi mặt sông, hồ băng, dòng sông Sô Cô La (Đảo 1), suối nước nóng (Đảo 3), suối đèn lồng (Đảo 12), vịnh băng (Đảo 9) và mặt gương (Đảo 4, Đảo 15) đều dùng **Planar Reflection** phản chiếu đầy đủ khung cảnh, bầu trời cực quang, pháo hoa và **chính Nhân vật chính, thú cưng, NPC**.
* **Quy tắc "1 Gương Chính Mỗi Frame":** Chỉ chạy camera phản chiếu thực thời cho bề mặt lớn/gần nhất trong FOV để giữ 60 FPS trên Mobile.
* **Đặc thù phản chiếu theo từng chất liệu thật:** Hồ băng áp dụng Fresnel (nhìn thẳng thấy đáy cá, nhìn xiên phản chiếu rực rỡ); Sông Sô Cô La phản chiếu tông nâu sánh uốn lượn chậm theo độ nhớt; Suối ấm gợn sóng lăn tăn; Mê cung gương & Vương quốc Gương phản chiếu `100%` sắc nét.
* **5 Kỹ thuật giữ mức Nhẹ & Trung Bình vẫn đẹp lung linh (chỉ giảm độ bóng, độ nét bóng đổ & hạt):**
  1. *Vertex Color Ambient Occlusion:* Tô sẫm nhẹ khe góc khuất ngay trong hình khối (tốn 0% GPU).
  2. *Blob Shadow mềm:* Bóng tròn mờ dưới chân nhân vật, thú cưng, NPC và xe khi tắt Shadow Map ở mức Low.
  3. *Additive Halo:* Quầng sáng gradient mềm quanh đèn LED, cửa sổ ấm, đèn lồng và mũi tuần lộc thay cho Bloom nặng ở mức Low/Med.
  4. *Chống vỡ hạt phản chiếu:* Bật `LinearFilter` + gợn sóng mờ tự nhiên cho RenderTarget `0.25x`/`0.5x` để mặt băng/nước trông mịn như băng mờ chứ không lộ răng cưa.
  5. *Shader Tuyết Lấp Lánh + ACES Filmic:* Giữ vùng tối tuyết luôn ánh sắc xanh tím dịu (không xám bùn), ưu tiên độ nét cho vùng `0–25` đơn vị và giảm nhẹ `pixelRatio` trước khi cắt hiệu ứng.

| Thành phần | Mức Nhẹ (Low) | Mức Trung Bình (Medium) | Mức Nặng (High) |
| :--- | :--- | :--- | :--- |
| **Phản chiếu sông / gương** | **Có đầy đủ** cảnh + nhân vật; `0.25x`, phẳng mượt dịu, `LinearFilter` | **Có đầy đủ** cảnh + nhân vật; `0.5x`, gợn sóng nhẹ, độ bóng vừa | **Có đầy đủ** cảnh + nhân vật; `1.0x` sắc nét, Fresnel thật, Bloom phản chiếu |
| **Đổ bóng (Shadows)** | Vertex AO + Blob Shadow mềm dưới chân | Đổ bóng cơ bản cho nhân vật & công trình chính | `PCFSoftShadowMap` độ phân giải cao theo góc mặt trời |
| **Ánh sáng & Độ bóng** | Additive Halo cho đèn, vật liệu lì nhẹ | Ánh sáng ấm cửa sổ, Cực Quang, độ bóng vừa | Bloom chọn lọc (đèn, lửa, pha lê), `clearcoat` băng tuyết, viền băng 4 góc màn hình |
| **Hạt tuyết & Khí quyển** | 300 hạt (hạt gần to dịu), giữ hơi thở & khói nhẹ | 1.000 hạt, đủ khói ống khói & bụi sao | 3.000+ hạt, tia bụi sáng trong luồng đèn & sương mù thể tích |

* **Tùy chỉnh nâng cao & An toàn:** Thanh gạt bật/tắt lẻ từng hiệu ứng, *Dynamic FPS Scaler*, lựa chọn chế độ **Hành Trình Mở Dần** vs. **Dạo Chơi Tự Do**, tùy chọn chống say 3D (tắt rung đầu góc nhìn 1, khóa tâm ngắm), và nút **Thoát Kẹt / Về Đảo Chính (Unstuck)** đưa Nhân vật + Thú cưng + Xe 7 tuần lộc về trước cửa Nhà Sô Cô La ngay lập tức.

---

## II. LỐI CHƠI TỰ DO KHÔNG BẢNG ĐIỀU KHIỂN (ZERO-HUD) & THANH TRÒ CHUYỆN

### 1. Màn Hình Sạch Thuần Khiết & Vật Chất Hóa Tương Tác
* **Zero-HUD:** Loại bỏ hoàn toàn bảng điều khiển, bảng nhiệm vụ, thanh máu, thanh nhiệt độ hay menu chữ dài dòng.
  * *Độ lạnh:* Thể hiện qua hơi thở trắng dày, nhân vật xoa hai tay/thổi hơi ấm, và tinh thể băng mờ dần ở 4 góc viền màn hình.
  * *Thể lực đàn tuần lộc:* Thể hiện qua nhịp thở khói dày, tốc độ bay chậm dần và tiếng chuông thưa.
  * *Kẹo Gậy & Sao Vàng:* Túi quà bên hông rung nhẹ và chỉ hiện con số thoáng 2 giây khi nhặt hoặc đặt lên đĩa cân trao đổi ở sạp hàng.
* **Thay mọi bảng điều khiển bằng đồ vật thật trong thế giới 3D:**
  * *Ba-lô Vật Lý:* Cần câu thu gọn, cuốc băng, gậy phép băng giá, gậy ruy băng ánh sáng, máy dò từ tính, búa chạm khắc băng, ván trượt tên lửa kẹo gậy và pháo hoa cầm tay gắn trực tiếp trên ba-lô sau lưng nhân vật.
  * *Bảng Tin Gỗ & Cây Thông:* Xem trực tiếp các tấm bưu thiếp gỗ dán trên bảng để biết đơn hàng; nhìn tầng đèn sáng trên Cây Thông để biết tiến độ 15 đảo.
  * *Giá Mồi & Bếp Nướng:* Chạm trực tiếp vào 3 hũ mồi ven hồ; tự nhào bột, đổ sô cô la, đặt khay 6–12 bánh vào lò nướng thật và nhìn qua cửa kính để lấy bánh khi vàng giòn (để lâu cháy khét).
  * *Xưởng May, Nội Thất & Thời Tiết:* Chạm vào ma-nơ-canh, cuộn len, lọ nhuộm để thử đồ; bế món nội thất đặt khít lên mặt bàn/tường/sàn thật; xoay **Đồng Hồ Cơ Khí** / lắc **Quả Cầu Tuyết Thời Tiết** trên gác mái hoặc Đỉnh Thiên Văn để tua giờ/gọi bão tuyết hoặc Cực Quang.

### 2. Thanh Tin Nhắn & Trò Chuyện Tự Ẩn Nút (Góc Dưới Cùng Màn Hình)
* **Khi đang tự do khám phá:** Màn hình sạch sẽ, chỉ hiện một biểu tượng/thanh tin nhắn nhỏ gọn, nền kính mờ tối dịu (`backdrop-filter: blur`) giữ độ tương phản rõ trên cả tuyết trắng ban ngày lẫn đêm tối.
* **Khi mở trò chuyện:** Toàn bộ Joystick ảo, nút nhảy và các nút ngữ cảnh **tự động mờ dần và ẩn hết**; tạm khóa di chuyển `WASD/Space` trên PC để gõ chữ không bị chạy nhảy; camera hơi zoom nhẹ hướng về phía NPC hoặc thú cưng; trên Mobile tự bám mép trên bàn phím ảo (`visualViewport`).
* **Khi trò chuyện xong (`Esc`, nút đóng, hoặc chạm ra ngoài):** Phần khung trò chuyện **biến mất hoàn toàn** và **toàn bộ nút điều khiển tự động hiện trở lại** mượt mà.
* **Trò chuyện mọi lúc:** Dùng thanh chat để trò chuyện với NPC hoặc nhắn trực tiếp cho Thú cưng đang đi cùng khi đi một mình.

---

## III. QUY CHUẨN VẬT LÝ THẬT vs. PHI VẬT LÝ GIÁNG SINH (VI MÔ ĐẾN VĨ MÔ)

### 1. Vật Lý Thật Ngoài Đời (Từ Hạt Tuyết Đến Toàn Quần Đảo)
* **Tuyết 3 trạng thái & Biến đổi theo nhiệt:**
  * *Tuyết tơi:* Lún sâu, tiếng xốp, tung bụi sau gót. *Tuyết nén:* Cứng hơn, in rãnh xe 7 tuần lộc. *Tuyết ẩm:* Quanh suối nóng/lò sưởi, xẹp, tối màu, phản sáng.
  * Tuyết rơi bám dần lên mũ, vai áo nhân vật, lưng thú cưng và mui xe; khi bước vào Nhà Sô Cô La hoặc đứng gần lửa trại, tuyết tan mỏng thành độ ẩm nhẹ rồi biến mất sau 3–5 giây. Tuyết mới rơi lấp dần dấu chân cũ (nhanh hơn trong bão). Tuyết nặng trên cành thông trượt rơi xuống khi bị va chạm hay rung chấn.
* **Băng & Thủy động lực học:** Băng đóng dày ban đêm/tan bớt ban ngày, ma sát cực thấp, nứt hình mạng nhện tính từ đúng điểm gõ cuốc. Câu cá theo lực đẩy Ác-si-mét và sức kéo từng loài cá; Tàu Ngầm Pha Lê chịu lực cản nước; chèo thuyền gỗ/bánh quy tạo mô-men xoắn thật.
* **Quang học & Khí quyển:** Tương phản nhiệt độ màu (ngoài trời lạnh `5500K–8000K` vs. cửa sổ/lò sưởi/đèn lồng ấm `2200K–3000K`); Hào quang băng `22°` (Ice Halo / Sun Dog) quanh Mặt Trời/Mặt Trăng lúc rét sâu; Biển mây rẽ xoáy trắng khi bay sà sát; gió mạnh dần theo tầng độ cao làm nghiêng ngọn thông, khói ống khói và đẩy lệch cầu tuyết/đường bay; thác nước từ hồ Đảo Chính đổ xuống tan thành bụi sương.
* **Âm học 3D đa tầng (Web Audio API):** Tuyết hút âm (Reverb ngắn), Nhà Sô Cô La vang gỗ ấm (bị lọc trầm Low-pass khi đứng ngoài cửa và mở dải cao trong trẻo khi bước vào), Hang Nấm vang dài, hiệu ứng Doppler khi tàu/xe lướt ngang, độ trễ âm thanh tiếng nổ pháo hoa ở xa. Tách 3 thanh âm lượng riêng (Nhạc nền / Môi trường / Giọng nói) + Đài phát thanh 4 kênh + Đồng hồ nhịp chung chuyển tầng nhạc cụ mượt mà qua 16 đảo.
* **Chế tạo & Bưu thiếp thực tế:** Bàn tự xếp tầng màu pháo hoa Đêm Giao Thừa; Xưởng rèn pha lê gõ đúng nhịp điểm sáng trên đe; gửi và tải **Bưu Thiếp ảnh chụp chế độ `C`** kèm tem đảo về máy.

### 2. Phi Vật Lý Giáng Sinh (Có Chọn Lọc)
* 16 đảo bay lơ lửng nhờ pha lê lõi và Mạch Dẫn Pha Lê (Ley Lines); xe 7 tuần lộc cất cánh bằng bụi sao; Ống Khói & Ống Khí Nén dịch chuyển (camera lướt xuyên không gian 1.5s không cắt cảnh đen); Đám Mây Cứu Hộ; Gậy Phép Băng Giá & Gậy Ruy Băng Ánh Sáng; 10 Quả Cầu Tuyết thu nhỏ người bước vào trong; Trọng lực cục bộ (1/6 ở Mặt Trăng Đảo 7; xoay 180° mượt bằng `Quaternion.slerp` ở Đảo 15).

---

## IV. CỐT TRUYỆN & PHIM HOẠT HÌNH 3D KHÔNG LỜI (0% VĂN BẢN)

### 1. Phim Hoạt Hình Mở Đầu (~40 Giây — In-Engine Real-Time Cinematic)
1. **Màn hình Mở đầu Sống:** Camera bay chậm quanh **Cây Thông Khổng Lồ tắt đèn** và **Tháp Đồng Hồ Cơ Khí đóng băng**.
2. **Biến cố:** Khi bấm *Bắt đầu*, cơn gió bão cổ xưa quét qua đỉnh Cây Thông làm Ngôi Sao Pha Lê vỡ thành **15 đốm sáng** bay lạc ra 15 hướng chân trời.
3. **Điểm sáng ấm áp:** Camera lướt xuyên qua ô kính vàng ấm vào **Nhà Sô Cô La** — **Bà Già Noel** đặt tách cacao nóng bốc khói lên bàn; ngoài sân, **Ông Già Noel** quàng khăn cho chú tuần lộc mũi đỏ sáng rực rồi quay lại mỉm cười chỉ ra chiếc xe gỗ trống.
4. **Bàn giao quyền điều khiển:** Một tia bụi sao vàng bay qua vai bạn hướng ra **Cầu Thang Cầu Vồng**, viền điện ảnh mở rộng ra 16:9 và camera lướt mượt xuống sau lưng nhân vật.

### 2. Phim Hoạt Hình Kết Truyện (~60 Giây — Interactive Ending & Chơi Tiếp Vô Tận)
1. **Hội tụ Ánh sáng:** Khi đủ 15 Mạch Pha Lê kết nối, 15 dải sáng đa sắc phóng lên trời thắp bừng **Ngôi Sao Đỉnh**, xua tan sương mù toàn quần đảo. Tháp Đồng Hồ tan băng ngân 12 hồi chuông; cư dân 15 đảo cùng Yeti hội tụ về Quảng trường hát đồng ca.
2. **Chuyến bay Đêm Giao Thừa:** Bạn cùng Ông Già Noel cầm dây cương **Xe 7 Tuần Lộc** bay một vòng tự do giữa bầu trời **Cực Quang 7 màu và Pháo Hoa** rợp trời (phản chiếu rực rỡ xuống mặt hồ băng và Vương Quốc Gương bên dưới).
3. **Hậu kết vô tận:** Hạ cánh trước Nhà Sô Cô La, Bà Già Noel choàng lên cổ bạn **Khăn Choàng Ánh Sáng Mùa Đông** (giữ ấm vĩnh viễn), trả lại thế giới tự do để chơi tiếp vô tận.

---

## V. NHÂN VẬT CHÍNH, GIỌNG MÔ PHỎNG, THÚ CƯNG & ĐÀN 7 TUẦN LỘC

### 1. Tạo Hình Giải Phẫu Như Người Thật & Khung Xương 20+ Khớp
* **Giải phẫu chi tiết (`character-rig.js`):** Tuyệt đối không ghép khối hộp thô. Khuôn mặt có gò má, sống mũi, hốc mắt lõm nhẹ, tròng mắt có điểm sáng `catchlight`, mí mắt chớp thật, lông mày tách rời biểu cảm, miệng mở đóng theo nhịp nói, tóc tạo từng lọn cong ôm đầu. Tay có đầy đủ khớp đến bàn tay (ngón cái tách riêng + cụm ngón gập mở); chân có đầu gối và ủng da có đế, cổ lông. Trang phục nhiều lớp (ve áo, cúc nổi, khóa kim loại, khăn choàng, quai ba-lô) với vật liệu da/len/da thuộc tách biệt.
* **Khung xương 20+ khớp & IK (`character-anim.js`):** Hỗ trợ **Foot IK** (bàn chân đặt khớp lên 2 bậc thang khác độ cao), **Hand IK** (tay vươn chuẩn tới vật thể), pha trộn Animation mượt, **tách lớp thân trên & thân dưới** (vừa đi/trượt băng vừa vẫy tay hoặc uống cacao), và các động tác *Idle* sống động (thở, dồn trọng tâm, xoa tay khi lạnh, phủi tuyết). Tối ưu chi tiết mịn trong `0–25` đơn vị, giản lược chi tiết siêu nhỏ ở `25–70` đơn vị.
* **3 Dạng Biến Hình qua Gương Phép Thuật:** *Người Tuyết Lăn Tròn* (lăn dốc to dần), *Yêu Tinh Tí Hon* (nhẹ, ít lún tuyết, chui khe hẹp), *Chim Cánh Cụt* (trượt bụng tốc độ cao trên băng) + hành động nằm xuống tạo **Thiên Thần Tuyết (Snow Angel)**.

### 2. Hai Giọng Mô Phỏng Cho Nhân Vật Chính & Giọng NPC (0% Robot)
* **Chọn trước Gương Lớn Nhà Sô Cô La:**
  * **Giọng Nữ (Phong cách Sally Brown):** Lanh lợi, hồn nhiên, biểu cảm giàu kịch tính.
  * **Giọng Nam (Phong cách Linus Van Pelt):** Điềm đạm, ấm áp, khoan thai, sâu sắc.
* **Công nghệ Giọng Nói:**
  * **Giọng Thanh Quản Người (Formant Vocal Synthesis — Web Audio API):** Mô phỏng dây thanh quản + 3 bộ lọc cộng hưởng khoang miệng F1/F2/F3 theo các nguyên âm (*a, e, i, o, u*) kèm hơi thở và ngữ điệu theo câu nhập từ thanh chat.
  * **Web Speech API (Tùy chọn song song):** Đọc thành câu tiếng Việt/Anh qua giọng hệ thống tinh chỉnh pitch/rate.
  * **Ngoại lệ duy nhất:** Chỉ **Người Máy Tuyết (Đảo 2)** dùng âm sắc cơ khí cót két đúng bản chất đồ chơi.

### 3. 4 Thú Cưng Đồng Hành & Xe Chở Hàng 7 Tuần Lộc
* **4 Thú cưng (đổi bằng cách vuốt ve tại Nhà Sô Cô La):** Tuần lộc mũi đỏ mini (rọi sáng & sưởi ấm trong bão/hang tối), Chó Husky (đánh hơi sủa & cào tuyết chỉ cổ vật), Cáo tuyết (nhảy ngồi vai giữ ấm khi lái xe), Người Bánh Gừng mini (vỗ tay trong bếp, tránh lửa). Tự nhảy lên thùng xe khi bạn lái.
* **Xe 7 Tuần Lộc (Spline Kinematics):** Xe và chú đầu đàn mũi đỏ điều khiển chính; 6 chú sau bám theo đường cong mượt, dây cương võng parabol mềm. Có giảm xóc, trọng tâm nghiêng nếu xếp quà lệch bên, phanh trượt dài trên băng, cá tính & thanh thể lực riêng cho từng chú (cần hạ cánh uống nước, ăn cà rốt/bánh quy hồi sức sau bão). Có chế độ **Autopilot** hoặc tháo dây cương dắt dạo.

---

## VI. THẾ GIỚI LIỀN MẠCH: ĐẢO CHÍNH, 16 ĐẢO BAY, KHU VỰC ẨN & NPC

### 1. Đảo Bay Trung Tâm & Giao Thông Liên Đảo
* **Đảo Chính:** Quảng trường tuyết lún, Cây Thông Khổng Lồ & Mạch Ley Lines, Tháp Đồng Hồ & **Lịch Mùa Đông 24 Ngày (Advent Calendar)** chia 4 tuần biến đổi cảnh quan thật, Đàn Chuông lát nền (thang âm hài hòa), Dàn Hợp Xướng Người Tuyết 4 bè, Bảo Tàng Bắc Cực (bể cá kính + cổ vật + ảnh chụp), Chợ Đêm Bắc Cực (mở đèn khi tối), Bảng Tin Gỗ, Nhà Sô Cô La liền mạch & Xưởng May, Hồ Câu Cá Băng Đa Tầng (18–20 loài cá theo tầng sâu & giờ, Tàu Ngầm Pha Lê) & Thác Bạc đổ xuống biển mây.
* **Giao thông Liên đảo:** Cầu thang gỗ tuyết/pha lê/xoắn/phép thuật (sửa bằng 1 bó gỗ/Lõi Pha Lê đại diện), Ống Khói dịch chuyển, Luồng gió nâng, Ice Zipline (bụi băng dưới gót, võng dây, quán tính văng), Cáp Treo (cabin đung đưa theo gió), Xe Buýt Khinh Khí Cầu, và Đám Mây Cứu Hộ.

### 2. Danh Sách 15 Đảo Vệ Tinh + Đảo Thứ 16 Bí Mật
1. **Đảo Bánh Kẹo (Candy Land):** Cầu Thang Cầu Vồng, Lâu Đài Bánh Gừng, dòng sông sô cô la đặc chảy chậm phản chiếu ấm, thuyền bánh quy chèo mái thật, rừng kẹo mút phát sáng, đệm nhảy Marshmallow đàn hồi, Người Bánh Gừng & Thỏ Kem Bông.
2. **Đảo Đồ Chơi & Cơ Khí Hơi Nước (Clockwork Toyland):** Cầu Thang Bánh Răng, Đại Xưởng Đồ Chơi với băng chuyền sơn quà, bánh răng ăn khớp đúng tỷ số, Tháp Hộp Âm Nhạc gạt chốt soạn giai điệu, đoàn tàu *Polar Express* nhả khói nghiêng cua, Chú Lính Chì & Người Máy Tuyết.
3. **Đảo Rừng Pha Lê & Suối Nước Nóng (Aurora Crystal Wilds):** Cực quang 7 màu, rừng thạch anh phát nốt theo độ dài tinh thể, suối nước nóng bốc hơi hồi độ ấm & phản chiếu cực quang, lều bói bài Bà Tiên Tuyết (dự báo bão/cá hiếm), Cột Đá Cổ Ngữ & Hươu Pha Lê.
4. **Đảo Lâu Đài Băng & Mê Cung Gương (Frostbite Glacier):** Lâu Đài Băng Vô Cực, mê cung tường gương phản chiếu, giải đố dẫn tia cực quang, sân trượt băng tạo vệt xước quán tính, rượt đuổi Yeti trộm quà.
5. **Đảo Công Viên Giải Trí Mùa Đông (Winter Carnival Isle):** Vòng Quay Ngựa Gỗ, Đu Quay Mặt Trời ngắm 16 đảo, Half-Pipe (đáp đúng góc dốc), đường trượt Bobsled (lực ly tâm bám thành máng), Khúc côn cầu (puck nảy phản xạ), kéo co Người Tuyết & pháo đài đắp lũy tuyết vỡ dần.
6. **Quần Đảo Mây Trắng & Bến Cảng Tàu Bay (Celestial Cloud Isles):** Bến tàu bay hơi nước, vườn thả đèn trời bay theo khí nóng, cầu vồng băng giá & Đôi Cánh Thiên Thần Băng lượn khí động học.
7. **Đỉnh Núi Thiên Văn & Trạm Mặt Trăng Bạc (Lunar Observatory):** Kính viễn vọng soi thật xuống các đảo dưới, Cầu Ánh Trăng, Mặt Trăng trọng lực 1/6, Tiểu Hành Tinh Kẹo Ngọt đi bộ 360°.
8. **Đảo Rừng Anh Đào Tuyết & Nhà Gỗ Cá Nhân (Sakura Snow & Personal Isle):** Rạp Chiếu Phim Ngoài Trời, Nhà Kính Thực Vật, Trạm Cứu Hộ Động Vật Lạc, **10 Quả Cầu Tuyết thu nhỏ** bước vào trong, **bánh lái di chuyển cả hòn đảo** neo đậu cạnh đảo khác và thả cầu dây đèn lồng.
9. **Đảo Vịnh Biển Băng & Hải Tặc Tuyết (Frosty Fjord):** Tàu phá băng rẽ đẩy băng trôi thật, tàu Hải Tặc Tuyết & Ngọn Hải Đăng Bắc Cực xua sương mù.
10. **Đảo Hang Động Nấm Phát Sáng Ngầm (Glow-Shroom Cavern):** Đường trượt ống băng tốc độ cao, rừng nấm phát quang nhịp thở, xe goòng mỏ & xưởng rèn pha lê gõ đúng nhịp sáng trên đe.
11. **Đảo Thung Lũng Cổ Tích Sách Mở (Enchanted Fable Valley):** Kiến trúc cắt giấy Pop-up, Thư Viện Cổ Tích với trang sách rung cong theo gió bước xuyên sang Khu Vườn Kính Vạn Hoa 6 chiều.
12. **Đảo Thung Lũng Đèn Lồng & Chợ Nổi (Lantern Old Town):** Phố cổ tuyết, hàng ngàn đèn lồng đung đưa làm tan tuyết mái ngói, chèo thuyền gỗ thả hoa đăng trên suối ấm & đội múa lân tuyết.
13. **Đảo Rừng Thông Đom Đóm Băng (Bioluminescent Pine Hollow):** Rừng đêm cần nguồn sáng di động, đom đóm tránh khi chạy nhanh, Cây Cổ Thụ Mẹ dịch chuyển & Sói Tuyết Bạc.
14. **Đảo Xưởng Bưu Điện Ống Khí Nén (Grand North Pole Post Office):** Ống thủy tinh bắn thư và bắn người chơi lướt qua biển mây tới mọi đảo, trạm Cú Tuyết & xuất **Bưu Thiếp ảnh chụp về máy**.
15. **Đảo Vương Quốc Gương Soi & Đảo Lộn Ngược (Mirror & Upside-Down Realm):** Mặt đất gương phản chiếu 100% bầu trời + nhân vật, cổng gương cổ chuyển trọng lực 180° mượt để đi bộ dưới đáy đảo.
16. **Đảo Mây Trôi Vô Danh (Đảo Thứ 16 Bí Mật):** Lơ lửng rất cao ở rìa mây, chỉ lộ diện khi có Cực Quang hoặc đi theo mũi đỏ tuần lộc mini lúc bão tan; có Cối Xay Gió Pha Lê & Đài Phun Nước Kẹo.

### 3. 6 Khu Vực Ẩn, 5 NPC Ẩn & 4 Nhiệm Vụ Ẩn Tự Khám Phá (Zero-UI)
* **6 Khu vực ẩn:** Hang Pha Lê Sau Thác Bạc (Đảo Chính); Hầm Máy Dưới Chân Tháp Đồng Hồ (00:00); Lối Vào Trong Hình Phản Chiếu (chỉ thấy cửa trong bóng hồ băng/gương Đảo 4 & 15); Mạng Lưới Rễ Cây & Hang Dơi Dưới Gầm Đảo; Đảo Thứ 16 Bí Mật; Quả Cầu Tuyết rạn / Trang Sách gấp mép.
* **5 NPC Ẩn:** (1) *Ông Thợ Đồng Hồ Câm Lặng* (Hầm Tháp Đồng Hồ 00:00 — tìm 3 bánh răng lấy Đồng Hồ Bỏ Túi); (2) *Chú Người Tuyết Lạc Đường* (gầm Đảo 1); (3) *Người Song Trùng Trong Gương* (Đảo 4/15); (4) *Thuyền Trưởng Hải Tặc Về Hưu* (xác tàu Đảo 9); (5) *Cô Bé Bán Diêm Ánh Sao* (Đêm Cực Quang Đảo 12/13).
* **4 Nhiệm vụ ẩn tiêu biểu:** *Tách Cacao Còn Nóng* (giữ khói ấm giao cho Cô Bé Ánh Sao trước khi gió lạnh làm nguội); *Khúc Nhạc Cộng Hưởng 4 Tầng Đảo*; *Chuyến Giao Hàng Tĩnh Lặng Sau 00:00* (bay êm tránh chuông reo đánh thức dân làng); *Giải Mã Bóng Đổ Cây Thông Dưới Đáy Hồ*.
* **Hành vi xã hội NPC:** Lịch sinh hoạt 24h, tự giao tiếp bong bóng biểu tượng, **nhường đường trên cầu thang hẹp**, né cầu tuyết lăn, chạy vào Nhà Sô Cô La hát đồng ca trú bão; tặng đúng quà mở khóa phụ kiện và **lập nhóm 1–2 NPC cùng ngồi xe tuần lộc**.

---

## VII. CHỐNG NHÀM CHÁN, SÁNG TẠO & LỘ TRÌNH 4 GIAI ĐOẠN

* **Quy tắc "30 Giây Đầu":** Mở game thấy ngay Ông Già Noel bên xe quà, đàn cá dưới băng và Cầu Thang Cầu Vồng nối Đảo 1 trong tầm 40 đơn vị; các đảo xa có Cột Mốc Ánh Sáng xuyên sương.
* **Tinh gọn thao tác lặp & Tạo kịch tính:** Nướng mẻ 6–12 bánh (có Bà Già Noel phụ khi quen), bốc chồng quà; tăng thử thách thực tế qua **bão tuyết thổi lệch hướng & đóng băng dây cương, đơn hàng Kem Tuyết/Đèn Lồng nhạy nhiệt độ, và màn rượt đuổi Yeti/Hải Tặc trộm quà**.
* **Công năng thật cho phần thưởng:** Áo len dày giữ ấm lâu gấp đôi, ủng đinh chống trượt băng, đèn pha lê soi chữ khắc ẩn trong hang tối.
* **Công cụ sáng tạo:** **Instant Replay 15 giây** (State Ring Buffer 20Hz cho phép xoay camera tự do & slow-motion 0.5x), **Chế độ Chụp Ảnh (`C`)** (đóng băng tuyết rơi, chỉnh DOF) và **Chế độ Đạo Diễn Sandbox** (chỉnh thời tiết/giờ/vật thể).
* **Lộ trình 4 Giai đoạn:** (1) Lõi 1 HTML + Đa Module, 70 đơn vị, Phản chiếu 3 mức, Nhân vật chuẩn giải phẫu, Đảo Chính + Đảo 1 -> (2) Vòng lặp Kinh tế, Thú cưng, Thanh Chat tự ẩn -> (3) Gom 14 đảo còn lại theo 4 cụm cơ chế dùng chung -> (4) Phim Mở/Kết 3D, Advent Calendar 24 ngày, Đêm Giao Thừa, Replay 15s & Đạo Diễn Sandbox.
