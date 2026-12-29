# CẨM NANG ĐỊNH HƯỚNG AI DỊCH THUẬT VĂN CHƯƠNG: DISCO ELYSIUM – THE FINAL CUT (v2.0)

> **Kiến trúc chuẩn hóa:** `viethoa-core-standards` Layer 1 (Chống dịch máy, dễ đọc tuổi 20, 6-field schema) + Layer 2 **`modern_noir_realist`** (`0` `vị/viên/ngài + chức danh`, `0` Hán-Việt cổ, thế giới thế tục phi Ki-tô giáo) + Kiến trúc thực thi **O(1) 3-Lane** (`1 Micro-Batch = 1 Fresh Ephemeral Session`, worker khóa cứng **`gemini-4-neon-xhigh`**).  
> **Phạm vi dữ liệu khóa cứng:** Đúng **`79.559`** khóa `i2_key` không rỗng từ `dialogue_graph.sqlite` (`0` dòng `en`-only fallback thừa, `0` nhánh giới tính PC vì Harry Du Bois là nam cố định -> xuất thuần 2 trường `{"v100", "v50"}`).  
> **Tài liệu khóa đồng bộ:** `_memory\Thu_vien_thuat_ngu_v2.json` (`645` mục chuẩn 6 trường), `_memory\pronoun_ledger.json`, `_memory\core_rules_compact.md`.

---

## 1. TUYÊN NGÔN VĂN CHƯƠNG & HAI LỚP TIÊU CHUẨN (`Layer 1` + `Layer 2`)

*Disco Elysium* là sự giao thoa giữa **tiểu thuyết hiện đại chủ nghĩa hậu cách mạng**, **trinh thám đen bụi đời (hardboiled gritty noir)**, **bi hài kịch hiện sinh của cơn nghiện** và **kịch tâm lý đa thanh (psychomachia)** với 27 giọng nói nội tâm liên tục tranh giành tay lái trong hộp sọ vỡ nát của một thám tử mất trí nhớ. Mục tiêu của v2.0 là đạt **95%+ ý đồ biên kịch ZA/UM** với văn phong tiếng Việt sống động, sắc lạnh, đọc hiểu ngay trong tích tắc đối với độc giả bản ngữ 20 tuổi.

### 1.1. Layer 1 — Lõi Kỹ Thuật & Chống Dịch Máy Phổ Quát
1. **Nhịp văn nói tự nhiên (`~1,08–1,13×` độ dài ký tự tiếng Anh):** Cắt sạch cấu trúc rườm rà dịch máy:
   - ❌ *"một cách [tính từ]"* -> ✅ động từ/trạng ngữ trực tiếp (*"lườm đầy giận dữ"*, *"hỏi gọn lỏn"*).
   - ❌ *"Thế còn việc... thì sao?"* -> ✅ *"Chúng ta... được không?"* / *"Hay là..."*.
   - ❌ *"Không thể... sao?"* -> ✅ *"Sao bà không... đi."*
   - ❌ *"một trăm phần trăm là..."* -> ✅ *"chắc chắn tuyệt đối là..."* / *"chắc như đinh đóng cột là..."*.
   - ❌ *"không thể không..."* -> ✅ *"buộc phải..."* / *"không kìm được mà..."*.
   - ❌ *"Nó là một..."* -> ✅ *"Đây là..."* / *"Đó là..."*.
   - ❌ Lặp thừa *"của bạn / của anh"* khi chủ thể đã rõ ràng; đảo trật tự khuôn mẫu UI `"{0} Noun"` sang tiếng Việt tự nhiên (*"Lượt thứ {0}"*, *"Tỷ lệ {0}"*) sau khi xác minh đúng giá trị biến.
2. **Tiếng Việt hiện đại làm gốc — `0` Hán-Việt cổ / kiếm hiệp / cung đình:** Cấm tuyệt đối *tại hạ, các hạ, đa tạ, bằng hữu, tỷ muội, đồng môn, tiền bối, thiên hạ, nhân thế, trần thế, trần gian (trừ "địa ngục trần gian"), dương thế, vạn vật, chư thần, trẫm, hoàng thượng, thánh chỉ, bẩm báo, lĩnh mệnh, phu quân, quả phụ (bảo toàn "hệ quả phụ"), tiểu thư, cô nương, lão gia (bảo toàn "lão gia nhập"), đại nhân (bảo toàn "triều đại nhân loại"), tỳ nữ, thang thuốc, linh dược, dược dịch, tu luyện, kết giới, bảo trọng, cáo từ (bảo toàn "báo cáo từ"), yết kiến, diện kiến, đắc tội, thất lễ, tửu quán, lộ phí, khả dĩ, thiết nghĩ, vô phương, vãng lai, đại tang, phàm nhân, thống khổ, đại họa, Đệ Nhất..Thập, Đệ [La Mã]*, đại từ ngôi 3 cổ *y*. (Ngoại lệ duy nhất: câu nhại giọng cổ có chủ đích của `Drama` khi EN dùng *thou/thee/sire/isth/knave*).
3. **Cấm cứng 2 khẩu ngữ dịch máy & Cấm gạch nối từ vay mượn kiểu cũ:**
   - **CẤM TUYỆT ĐỐI (`0` hit):** `chết tiệt`, `quái gì` / `cái quái` / `quái nào`.
   - **CẤM TUYỆT ĐỐI gạch nối từ vay mượn Anh/Pháp:** Viết hiện đại không gạch nối cho `logic, cocain, radio, axit, heroin, amphetamin, barbiturat, morphin, nicotin, magie, hormone, neuron, dopamine, serotonin, endorphin, adrenaline, oxytocin, pheromone, căng tin, container, cabin, cassette, socola, kilômét, centimét, milimét, kilôgam, sofa, guitar, cocktail, cà vạt, ghi lê, vali, bê tông, mô típ, xi lanh, khăn mùi xoa, pê đê, vô lăng, tua vít, com lê, kêpi, nilon, áp phích, xà lim, pít tông, rotor, boongke`. (Chỉ giữ gạch nối cho `xi-rô`, `rơ-le`, `mô-men`, nói lắp `Nh-nhưng`, tượng thanh `tách-tách`, và danh từ ghép biểu tượng của ZA/UM như `thứ-gì-đó-cũ`, `yêu-thương-cũ`, `dịu-dàng-cũ`, `cái-thứ-cũ`, `đéo-ai-thèm-quan-tâm`).
4. **Chuẩn Chính tả, Dấu câu & Kỹ thuật Unity TMP SDF:**
   - **100% UTF-8 NFC**, `0` dấu tổ hợp rời NFD, `0` NBSP (`\xa0`).
   - **Bỏ dấu thanh kiểu mới:** `hóa, thủy, tòa, khóa, khỏe, lòe, tụy, hủy` (cấm `hoá, thuỷ, toà, khoá, loè`).
   - **Dấu ngoặc & Dấu câu logic:** Luôn dùng ngoặc kép chuẩn `"..."` (cấm `« »`); đặt dấu chấm/phẩy **ngoài** dấu nháy đơn đóng (`'.` / `',`, trừ viết tắt `'C.S.'` hay niên đại `'51`). Không bê gạch nối lặp thán từ tiếng Anh (`Không-không`, `Ừ-ừ` -> tách bằng dấu phẩy `Không, không`, `Ừ, ừ`).
   - **Cấm kéo dài nguyên âm chồng dấu trên TMP SDF:** Tuyệt đối cấm `Dừừừừng`, `KHÔÔÔNG`, `thếếếế`. Kéo dài bằng phụ âm cuối (`KHÔNGGG`, `LÀMMM`, `Éccc`), nguyên âm gốc không dấu sau chữ cái có dấu (`Àaaa`, `Ồooo`, `ÁAAAA`), hoặc tách nhịp gạch nối (`đâu-u-u...`).
   - **Bảo toàn 100% mã kỹ thuật:** Giữ nguyên mọi thẻ `<b>`, `<i>`, `<color=...>`, `<align=...>`, biến `{0}`..`{3}`, `%s`, cặp dấu in nghiêng `*...*`, cấu trúc xuống dòng `\n`, và **bảo toàn từng chữ số nguyên văn** mọi chuỗi `\d{20,}` (đặc biệt khóa `Dialogue Text/0x010000700000380D` chứa dãy `2.696` chữ số!).
5. **Tách rạch ròi Xưng hô Hệ thống (`bạn`) vs Nhập vai Noir (`anh`):**
   - Giao diện thuần hệ thống (`MainMenu`, `Settings`, `HUD_Tooltips_Messages`, `Buttons`, `Inventory`, `CharacterSheet`, `ThoughtCabinetUI`, `Skills`, `Abilities`, `Difficulties`, `Misc_UI`, `Tips_Loading`, mô tả 4 Thuộc tính & 24 Kỹ năng trong `Actors/*`, `Tutorial Agent`): gọi người chơi là **`bạn`**.
   - Toàn bộ hội thoại nhập vai, dẫn chuyện ngôi 2, Nhiệm vụ Nhật ký (`Conversation/*`), mô tả Vật phẩm (`Items/*`) và Tủ Tư Tưởng (`Thoughts/*`): gọi Harry là **`anh`** (hoặc đại từ khóa riêng của từng Kỹ năng / NPC).

### 1.2. Layer 2 — Hồ Sơ Vũ Trụ `modern_noir_realist` & Không Tự Kiểm Duyệt
1. **Cấm cứng tiền tố `vị / viên / ngài` trước cấp bậc & chức danh (`0` hit):** Cấm `vị trung úy, viên cảnh sát, viên sĩ quan, vị đại úy, vị thám tử, ngài cảnh sát, ngài hiến binh, vị giáo sư, vị bác sĩ, vị cố vấn, vị quan chức, vị thủ tướng`. Dùng thẳng `Trung úy, cảnh sát, sĩ quan, đại úy, thám tử, anh hiến binh, giáo sư, bác sĩ, cố vấn, quan chức, thủ tướng`. (Ngoại lệ duy nhất: `Drama` gọi Harry là `thưa ngài` / `chúa công`, và câu trêu chọc có chữ `sir` trong EN của Klaasje -> `thưa ngài`).
2. **Thế giới thế tục phi Ki-tô giáo:** Cấm `Thiên Chúa, Chúa Giê-su, thánh giá, phúc âm` -> dùng `Trời, Lạy Trời, Đấng Chủ Tể, Đấng Vô Nhiễm, dấu chữ thập, giáo lý`.
3. **Zero Self-Censorship — Tinh thần Bụi Đời Đen Tối (Gritty Street-Noir):** Không bao giờ làm mềm, tự kiểm duyệt hay che dấu sao trên chửi thề, từ miệt thị đường phố, ma túy, tự sát, phát xít, bạo lực tình dục hay mô tả khám nghiệm tử thi. Đồng thời cấm tiệt meme Gen-Z Facebook (*xịn sò, vãi chưởng, ổn áp, đỉnh của chóp, trầm cảm ngang, suy*).

---

## 2. SÁU QUYẾT ĐỊNH ĐÃ KHÓA CỨNG (`/grill-me` v2.0 — BẤT KHẢ XÂM PHẠM)

### Quyết định 1: 4 Thuộc Tính, 24 Kỹ Năng & 4 Tiểu Kỹ Năng `Giác Quan`

| Nhóm Thuộc Tính (`v100` / `v50`) | Kỹ Năng (`v100` / `v50`) | Xưng Hô Với Harry | Giọng Văn Cốt Lõi |
| :--- | :--- | :--- | :--- |
| **Trí Tuệ** / `Intellect` | **Logic** / `Logic` | `anh` | Lạnh lùng, sắc bén như mệnh đề toán học. |
| | **Bách Khoa** / `Encyclopedia` | `anh` | Từ điển sống ám ảnh chi tiết lịch sử-địa lý. |
| | **Hùng Biện** / `Rhetoric` | `anh` / `đồng chí` | Hiếu chiến chính trị, bóc tách ý thức hệ. |
| | **Kịch Nghệ** / `Drama` | `thưa ngài` / `chúa công` (tự xưng `bề tôi`) | Kép hát sân khấu điêu ngoa, máy phát hiện nói dối. |
| | **Khái Niệm Hóa** / `Conceptualization` | `cậu` | Nhà phê bình nghệ thuật hậu hiện đại kiêu kỳ. |
| | **Giải Tích Thị Giác** / `Visual Calculus` | `anh` | Dựng hình pháp y hình học, quỹ đạo đạn, vết giày. |
| **Tâm Lý** / `Psyche` | **Ý Chí** / `Volition` | `anh` | Người bạn tỉnh táo, điềm đạm duy nhất; quản lý Tinh Thần. |
| | **Đế Chế Nội Tâm** / `Inland Empire` | `cậu` | Tiên tri mộng mị, siêu thực, thổi hồn đồ vật. |
| | **Thấu Cảm** / `Empathy` | `anh` | Dịu dàng, đọc thấu vết thương lòng của người khác. |
| | **Uy Quyền** / `Authority` | `anh` (cao trào: `Ta — ngươi`) | Độc đoán, nghiện tôn kính, gầm gừ về LUẬT PHÁP. |
| | **Tinh Thần Đồng Đội** / `Esprit de Corps` | `anh` | Thần giao cách cảm RCM, cảnh cắt điện ảnh noir Đồn 41. |
| | **Ám Thị** / `Suggestion` | `anh` | Mềm mỏng, rót mật vào tai, mớm lời thao túng. |
| **Thể Chất** / `Physique` | **Sức Bền** / `Endurance` | `anh` / `anh bạn` | Trầm đục, lì đòn, bảo thủ cổ hủ; quản lý Sinh Lực. |
| | **Ngưỡng Đau** / `Pain Threshold` | `mày` | Khắc kỷ khổ dâm, sắc lẻm như mảnh kính vỡ. |
| | **Công Cụ Thể Xác** / `Physical Instrument` | `cậu` / `đồ yếu nhớt` | Huấn luyện viên thể hình gân guốc, ngắn mạnh như cú đấm. |
| | **Điện Hóa Học** / `Electrochemistry` | `cậu` / `tay chơi` / `chiến hữu` | Con quỷ khoái lạc thèm cồn, thuốc lá, ma túy Speed, dục vọng. |
| | **Rùng Mình** / `Shivers` | `anh` (`NGƯƠI` khi Nàng Revachol cất tiếng) | Đỉnh cao thi ca, linh hồn thành phố nhập vào da thịt. |
| | **Ánh Chạng Vạng** / `Half Light` | `mày` (tự xưng `tao`/ẩn) | Bản năng thú hoang chiến-hay-chạy, hoang tưởng bạo lực. |
| **Vận Động** / `Motorics` | **Phối Hợp Tay Mắt** / `Hand/Eye Coordination` | `anh` | Xạ thủ chuẩn xác đến từng phần mười giây. |
| | **Giác Quan** / `Perception` *(id=420)* | `anh` | Ống kính phóng đại mọi tiểu tiết vật chất qua ngũ quan. |
| | **Tốc Độ Phản Xạ** / `Reaction Speed` | `anh` | Tia chớp bắt bài câu chữ và chuyển động. |
| | **Điệu Nghệ** / `Savoir Faire` | `cậu` / `tay chơi` | Siêu đạo chích bóng bẩy đậm chất funk/disco. |
| | **Giao Tiếp Cơ Giới** / `Interfacing` | `anh` | Bàn tay thợ máy đồng cảm bánh răng, ổ khóa, mạch điện. |
| | **Điềm Tĩnh** / `Composure` | `anh` | Gương mặt Poker không vết gợn, đọc ngôn ngữ cơ thể. |

**4 Tiểu Kỹ Năng `Giác Quan` (đã đối chiếu trực tiếp SQLite `actors`):**
- `id=421` (`0x0100000800000BAC`): `Perception (Smell)` -> **`Giác Quan (Khứu Giác)`** / `Perception (Smell)`
- `id=422` (`0x0100000800000BB0`): `Perception (Hearing)` -> **`Giác Quan (Thính Giác)`** / `Perception (Hearing)`
- `id=423` (`0x0100000800000BB8`): `Perception (Taste)` -> **`Giác Quan (Vị Giác)`** / `Perception (Taste)`
- `id=424` (`0x0100000800000BBC`): `Perception (Sight)` -> **`Giác Quan (Thị Giác)`** / `Perception (Sight)`

*(Lưu ý kỹ thuật cho khâu đóng gói v2.0: vì `Perception` đã đổi từ tên cũ sang `Giác Quan`, khi biên dịch bản phát hành cần đồng bộ nhãn `GIÁC QUAN` trong `SkillPortraitCardPatches.Vi100CardSpecs` của C# plugin!)*

### Quyết định 2: Trụ Cột Thế Giới Quan & Hiệu Đính Học Thuật Bắt Buộc
- **Trụ cột biểu tượng (`v100` / `v50`):** `The Pale` = **`Cõi Bạc Màu`** / `The Pale`; `Innocence` = **`Đấng Vô Nhiễm`** / `Innocence`; `Moralintern` = **`Quốc Tế Đạo Lý`** / `Moralintern`; `Whirling-in-Rags` = **`Quán Giẻ Rách Quay Cuồng`** / `Whirling-in-Rags`; `Wild Pines Group` = **`Tập Đoàn Thông Hoang`** / `Wild Pines Group`; `Dolorian Church of Humanity` = **`Nhà Thờ Nhân Loại Dolores`** / `Dolorian Church of Humanity`.
- **Hiệu đính học thuật đã khóa cứng (`v100`):**
  - `The Bow Collector` = **`Cung Tiếp Điện`** (cần tiếp điện hình cung xe điện, tuyệt đối cấm dịch sai thành "điện hoa").
  - `Ace's High` / `Ace's Low` = **`Cú Đập Tay Át Cao`** / **`Cú Đập Tay Át Thấp`** (cử chỉ phi công Át không quân).
  - `Indotribe` / `The Fifteenth Indotribe` = **`Thương Tộc`** / **`Thương Tộc Thứ Mười Lăm`** (14 tập đoàn độc quyền thương mại hoàng gia).
  - `Entroponetics` = **`Suy Tán Học`** (đồng bộ với `Entropolism` = **`Chủ Nghĩa Suy Tán`**).
  - `White Mourning` = **`Tang Trắng`** (sắc lạnh hiện đại, cấm "Đại Tang").
  - `Satellite-Officer` = **`Sĩ Quan Vệ Tinh`**.
  - `The Litany of Contact Mike` = **`Bài Tụng Contact Mike`**.
  - `The Jamrock Shuffle` = **`Điệu Lục Soát Jamrock`**.
  - `Apricot Chewing Gum Scented One` = **`Người Vương Hương Kẹo Cao Su Mơ`**.
  - `Volumetric Shit Compressor` = **`Máy Nén Cứt Thể Tích`**.
  - `Regular Law Official` = **`Sĩ Quan Chấp Pháp Chuẩn Mực`**.

### Quyết định 3: Quân Hàm RCM & Tâm Thần Học
- `Lieutenant Double-Yefreitor` = **`Trung úy Yefreitor Kép`** (`v50`: `Lieutenant Double-Yefreitor`).
- `Lieutenant-Yefreitor` = **`Trung úy Yefreitor`** (`v50`: `Lieutenant-Yefreitor`).
- `Jamais Vu (Derealization)` = **`Jamais Vu (Tri Giác Sai Thực Tại)`** (`v50`: `Jamais Vu (Derealization)` — chuẩn MSD Manuals VI & ICD-10 F48.1).

### Quyết định 4: Tiếng Chửi & Từ Miệt Thị Đường Phố Trần Trụi (`T1_STREET_RAW` — `0` Dấu Sao Trong Tiếng Việt)
- `f****t` -> **`pê đê`** ở **CẢ HAI BẢN** `v100` và `v50` trong khẩu ngữ thoại (`0` dấu sao!).
- `Pissf****t` -> **`Pê Đê Nước Đái`** (`v100`) / **`Pissf****t`** (`v50`).
- `Leather Jacket "Pissf****t"` -> **`Áo Khoác Da "Pê Đê Nước Đái"`** (`v100`) / **`Leather Jacket "Pissf****t"`** (`v50`).
- `cock carousel` -> **`vòng đu quay cặc`** (cả hai bản).
- `Volumetric Shit Compressor` -> **`Máy Nén Cứt Thể Tích`** (`v100`) / `Volumetric Shit Compressor` (`v50`).

### Quyết định 5: Ma Túy & Tiếng Lóng
- `Speed` -> **`Ma Túy Speed`** (`v50`: `Speed` — tuyệt đối bỏ chữ "đá" vì đây là bột amphetamin hít ống hút!).
- `Speed Bottle` -> **`Lọ Ma Túy Speed`** (`v50`: `Speed Bottle`).
- `Speed "Saint-Batiste 'PREPTIDE!'"` -> **`Thuốc Kích Thích "Saint-Batiste 'PREPTIDE!'"`** (`v50`: `Speed "Saint-Batiste 'PREPTIDE!'"`).
- `Speedfreak` -> **`dân nghiện Speed`** / **`kẻ cuồng Speed`** (`v50`: `speedfreak`); `Speedfreaks FM` -> **`Cuồng Tốc Độ FM`** (`v50`: `Speedfreaks FM`).
- `Coppo` -> **`Coppo`** (giữ nguyên ở **CẢ HAI BẢN**).
- `Shitkid` -> **`thằng ranh cứt`** (giữ nguyên độ thô cay đắng của Jean ở cả hai bản).

### Quyết định 6: Credits, `Ex-Something` & Phạm Vi `79.559` Khóa
- Dịch toàn bộ **`240`** tiêu đề chức danh `Credits` sang tiếng Việt tự nhiên.
- `Ex-Something` -> **`thứ-gì-đó-cũ`** (`v100`) / **`ex-something`** (`v50`), nối liền mạch với `Yêu-thương-cũ, dịu-dàng-cũ` và `*cái-thứ-cũ*`.
- Tệp master JSONL v2.0 chỉ xuất đúng **`79.559`** khóa có `i2_key` (`0` dòng `en`-only fallback).

---

## 3. MA TRẬN 4 TẦNG GIỌNG NHÂN VẬT (`T1`–`T4`)

| Tầng | Mã | Đại diện tiêu biểu | Nhịp văn & Sắc thái | Ranh giới khóa cứng |
| :-: | :--- | :--- | :--- | :--- |
| **T1** | `T1_STREET_RAW` | Cuno, Cunoesse, Titus & Hardie Boys, Horrific Necktie, Idiot Doom Spiral, The Deserter, Measurehead (chửi), Kortenaer, De Paule, Racist lorry driver, Scab Leader, Pissf****t, Fuck the World, Cindy, Half Light, Pain Threshold, Electrochemistry, Physical Instrument | Sắc, thô, bụi đời, ngắn gọn nện thẳng: *"đéo/đếch/cứt/lồn"*, *"trông thảm vãi"*, *"làm gỏi bọn chúng"*, *"thế á?!"*. | `0` tự kiểm duyệt, `0` `chết tiệt`/`quái gì`, `0` meme Gen-Z. Cuno tự xưng ngôi 3 `Cuno`; Necktie gọi `bratan`/`anh bạn`/`mày` (`0` `bạn`); De Paule là **NỮ** (`cô ta/ả`). |
| **T2** | `T2_SPOKEN_EVERYDAY` | Garte, Klaasje, Evrart Claire, Jean Vicquemare, Mañana, Frittte clerk, Tommy, Annette, Plaisance, Lilienne, Gary, Siileng, Roy, Easy Leo, Washerwoman, Harry đối đáp đời thường | Khẩu ngữ tự nhiên `~1,08–1,12×` EN, động từ giàu sức gợi hình (*"thở hắt ra rõ to"*, *"cạo phần còn lại dính trên vỉa hè"*). | Klaasje gọi Harry `anh`/`cán bộ` (`0` `ngài` trừ khi EN có `sir`, `0` `cô`); Frittte clerk tỉnh bơ `tôi/ông` (`0` `cháu/chú/ạ`); `0` `vị/viên` + chức danh. |
| **T3** | `T3_LITERARY_MEASURED` | Kim Kitsuragi, Joyce Messier, Lena, Morell, René, Gaston, Soona, Steban, Ulixes (`Echo Maker`), Sunday Friend, Trant, Alice, Judit, Archer, Logic, Encyclopedia, Rhetoric, Drama, Volition, Visual Calculus, Empathy, Esprit de Corps, Composure, Giác Quan | Điềm tĩnh, học thuật chuẩn xác, trôi chảy tự nhiên (gỡ bỏ câu hỏi rập khuôn tiếng Anh nhưng KHÔNG đường phố hóa). | Dẫn chuyện chỉ Kim luôn dùng `Trung úy`/`Kim` (`0` `anh ta`/`anh ấy`, `0` `vị/viên trung úy`); giữ độ chuẩn y khoa-pháp y-triết học. |
| **T4** | `T4_COSMIC_POETIC` | Ancient Reptilian Brain, Limbic System, Spinal Cord, Inland Empire, Shivers, Dolores Dei, Insulindian Phasmid, Stained Glass Window | Giàu nhạc tính, u sầu, siêu thực, giữ trọn trọng lượng triết học và ẩn dụ vật lý. | ARB/Limbic dùng `ta — ngươi`; Shivers dùng `anh` (`NGƯƠI` khi Nàng Revachol cất tiếng); giữ vũ trụ quan phi Ki-tô giáo. |

---

## 4. QUY CHUẨN SONG BẢN (`v100` vs `v50`) — CHỐNG LẶP SONG NGỮ

1. **`Bản 100` (`v100`):** Toàn Việt hóa văn chương. **TUYỆT ĐỐI `0` chú thích tiếng Anh trong ngoặc đơn** (cấm `Cõi Bạc Màu (The Pale)`, `Hiến Binh Hoàng Gia (Gendarmerie)` — chỉ cho phép ngoặc đơn thuộc chính tựa đề tiếng Việt chuẩn như `Jamais Vu (Tri Giác Sai Thực Tại)`, `Giác Quan (Thị Giác)`, `Súng Ngón Tay (9mm)`, hoặc từ viết tắt gốc `RCM`/`FALN`).
2. **`Bản 50` (`v50`):** Giữ nguyên tiếng Anh cho tên **4 Thuộc tính, 24 Kỹ năng, 3 Giọng nguyên thủy, 53 Tư tưởng, Vật phẩm/Trang phục/Thuốc/Vũ khí, Địa danh, Tổ chức/Phe phái, Khái niệm Thế giới quan** (`The Pale`, `Innocence`, `Isola`, `Tare`, `Precinct 41`, `RCM`, `Moralintern`, `Wild Pines`, `Débardeurs' Union`, `Hardie Boys`, `Whirling-in-Rags`, `Speed`, `Horrific Necktie`...).
   - **Dịch tự nhiên sang tiếng Việt** mọi danh từ/động từ/tính từ thường viết thường trong lời thoại (`scholar`, `champion`, `prestige`, `dexterity`, `f****t` -> `pê đê`, `cock carousel` -> `vòng đu quay cặc`, `shitkid` -> `thằng ranh cứt`).
   - **Cấm tuyệt đối lặp song ngữ (Bilingual Tautology) ở `v50`:** Cấm `đồn Precinct 41`, `công đoàn Débardeurs' Union`, `liên minh Coalition`, `vương quyền Suzerainty`, `nhóm Hardie Boys`, `bệnh xá lazareth`, `súp củ dền borscht`, `tay chân peone`, `khu Doomed Commercial Area`, `chung cư Capeside Apartments`, `phố Boogie Street`, `máy bắn bi pinball`, `tủ Thought Cabinet`, `đạo luật Wayfarer Act`, `thư viện Jamrock Public Library`. Dùng từ đệm ngắn không trùng nghĩa (`ở Precinct 41`, `tại Whirling-in-Rags`, `chiếc Horrific Necktie`, `vùng Pale`, `lọ Speed`, `hiện tượng Pale`).
   - **Cấm tạo `v50` từ `v100` bằng regex cơ học** — luôn biên tập cả hai câu đồng thời để trật tự cú pháp và từ đệm tự nhiên như tiếng Việt gốc.

---

## 5. MƯỜI NGUỒN HỌC THUẬT, PHÁP Y, TÂM THẦN HỌC & BẪY NGỮ NGHĨA

### 5.1. 10 Nguồn Tham Chiếu Học Thuật & Từ Điển Lóng Được Phê Duyệt
1. **Lore & Thế giới quan:** `discoelysium.wiki.gg`, `discoelysium.fandom.com`
2. **Y khoa, Dược lý & Tâm thần học:** `msdmanuals.com/vi`, `icd.who.int`, `dictionary.apa.org`
3. **Pháp y & Đạn đạo học:** `forensicsciencesimplified.org`, `nij.ojp.gov`
4. **Từ nguyên & Tiếng lóng:** `etymonline.com`, `greensdictofslang.com`, `urbandictionary.com`

### 5.2. Phân Tầng Song Giọng Y Khoa — Pháp Y — Tâm Thần Học
- `Rigor mortis`: Kim/khám nghiệm = **`co cứng tử thi`** <-> banter = **`cứng đờ như xác chết`**.
- `Lividity / Hypostasis`: **`vết tụ máu tử thi`**; `Ligature mark`: **`rãnh hằn dây treo`**; `Treatment` (pháp y): **`dàn dựng hiện trường giả`**; `Field autopsy`: **`khám nghiệm tử thi tại hiện trường`**; `Purge fluid`: **`dịch phân hủy tử thi`**; `Marbling`: **`vân mạch cẩm thạch`**; `Soft palate`: **`vòm miệng mềm`**; `Abrasion collar`: **`vòng sây sát`**; `Entry/Exit wound`: **`lỗ đạn vào / lỗ đạn ra`**; `Jacketed ammunition`: **`đạn bọc vỏ kim loại`**; `Rifling / Striations`: **`rãnh khương tuyến / vết xước khương tuyến`**; `Breech-loading / Muzzleloader`: **`súng nạp đạn hậu / súng nạp đạn đầu nòng`**.
- `Contusion`: biên bản = **`vết đụng giập`** <-> giải thích cho Cuno (`A contusion is a bruise`) = **`vết đụng giập là vết bầm tím`**.
- `Delirium tremens`: **`sảng rượu`**; `Fugue state`: **`trạng thái bỏ trốn phân ly`** (đời thường: `cơn mất trí bỏ đi vô thức`); `Retrograde amnesia`: **`chứng quên ngược chiều`**; `Psychotraumatic amnesia`: **`mất trí nhớ do sang chấn tâm lý`**; `Acute encephalopathy`: **`bệnh não cấp tính`**; `Catatonic / Stupor`: **`căng trương lực / đờ đẫn bất động`**.

### 5.3. Mười Cạm Bẫy Ngữ Nghĩa & Đồng Âm Bắt Buộc Ghi Nhớ
1. **`I doubt [X]` (Đảo cực 180°):** Luôn là **`Tôi không tin / Tôi e là không`** — CẤM dịch *"Tôi ngờ rằng..."*!
2. **`Betray` (Nghĩa ẩn dụ):** Khi chủ ngữ là cơ thể, giọng nói, sự im lặng -> **`tố cáo / để lộ / phơi bày`**, CẤM dịch *"phản bội"*.
3. **`To be down with [X]` vs `Down with [X]!`:** Sau *to be* = **`nhập cuộc / tán thành / chơi luôn`**; chỉ khẩu hiệu đứng đầu câu mới là **`Đả đảo!`**.
4. **`Yes / No` sau câu hỏi phủ định & `Yes? / And?`:** Bắt buộc kiểm tra `LOOKBACK_TAIL` / nút cha để xác nhận cực tính; `"Yes?"` giữa mạch kể = **`"Thế rồi sao?"`**.
5. **Bẫy đồng âm chết người:**
   - `fag / fags` (3 hit ở The Deserter) = **`điếu thuốc lá`** (KHÔNG nhầm với `f****t`!).
   - `bender` (11/12 hit là `circuit-bender` = **`dân chế mạch`**; chỉ 1 hit `three-day bender` = **`trận say bí tỉ ba ngày liền`**).
   - `copper` = **`cớm`** (khi chỉ cảnh sát) vs **`đồng xu lẻ`** (`coppers` ở quầy Garte) / **`dây đồng`** (`copper wire`).
   - `fuzz` (12/12 hit trong DE) = **`nhiễu sóng radio` / `lông tơ`**, KHÔNG phải lóng cảnh sát!
   - `manna` = **`manna`** (lộc trời), cấm *"mana"* phép thuật; `rarefied light` = **`ánh sáng thanh khiết`**, cấm *"ánh sáng loãng"*.
   - `heavy fuel oil` (`dầu nhiên liệu nặng`) tách biệt hoàn toàn với 5 dòng gốc viết **`mazut`** (`dầu mazut`).
6. **`Bartender` vs `Cafeteria Manager` (Garte):** Luôn giữ đối lập **`nhân viên pha chế`** <-> **`quản lý căng tin`** để bảo toàn trò đùa lặp lại.
7. **`Compromised` Cross-Talk (Klaasje & súng):** Khi Kỹ năng cãi trực tiếp với Kỹ năng khác, gọi nhau là **`cậu / các cậu`** (tách biệt với **`anh`** của Harry); `*compromised*` = **`*bị thao túng*`**.
8. **Chống tiết lộ sớm tên nhân vật (`No Premature Name Spoilers`):** Nếu dòng EN chỉ viết `He / She / The man / The shopkeep` mà không ghi tên riêng, CẤM nhìn cột `speaker` rồi tự điền tên (`Mañana, Tommy, Roy, Billie, Leo...`) trước mốc nhân vật xưng tên (ngoại trừ Kim sau `cid=12` và Cuno tự xưng).
9. **Nhiễu sóng ngoại ngữ cố ý:** Giữ nguyên tiếng Đức Gottvald trên ăng ten Archer, câu Pháp gốc (*"Un jour je serai de retour près de toi"*, *"Après le gris..."*), tiếng chửi Phần Lan/Suru của Cunoesse (*mulkku, runkkari, näkki, vittupää*), và danh pháp Latinh.
10. **Lỗi homograph UI v1.2.8 cần sửa trong Wave 1:** `SETTINGS_SHADER_QUALITY_MODEST` (`"Modest"` -> **`"Vừa phải"`**, không dùng *"Khiêm tốn"*), `SETTINGS_CONTROLS_CONTEXT` (`"Context sensitive"` -> **`"Nút tùy ngữ cảnh"`**), `SETTINGS_VSYNC` (`v100` = **`"Đồng bộ dọc"`**, bỏ ngoặc `(VSync)`; `v50` = `"VSync"`), `Collage/FILTER/BREEZE` (`"Off Breeze"` — cân nhắc sắc thái lâm chung/nguy kịch khớp JP `危篤` / ZH `悄然离去`).

---

## 6. KIẾN TRÚC THỰC THI `O(1)` 3-LANE & GIAO THỨC KIỂM TOÁN HẬU DỊCH `STEP 4B`

### 6.1. Nguyên Tắc `1 Micro-Batch = 1 Fresh Ephemeral Session` (`gemini-4-neon-xhigh`)
Tuyệt đối **không** dùng phiên worker kéo dài qua nhiều lô (loại bỏ hoàn toàn cửa sổ trượt tích lũy cũ `20/10 -> 10/5 -> 5/2`). Mọi micro-batch chạy trên 1 phiên mới 0 lịch sử, chỉ nạp: `_memory\core_rules_compact.md` (`<= 1.800` token), `matched_glossary_terms` (`<= 45` thuật ngữ), và (riêng Wave 3) lát cắt `LOCKED_PRONOUN_LEDGER` + `LOOKBACK_TAIL` (`6–8` dòng đã dịch) + `LOOKAHEAD_HEAD` (`3–5` dòng EN chỉ đọc `READ_ONLY_DO_NOT_TRANSLATE`).

| Sóng / Lane | Khóa | Gói (`packets`) | Giới hạn cứng (`khóa / ký tự EN`) | Chế độ ngữ cảnh |
| :--- | ---: | ---: | :---: | :--- |
| **Wave 0 (Passthrough)** | `115` | `0` LLM (`1` tệp) | Python thuần (`0` LLM) | 7 khối 4.053 chữ số Pale, 106 dòng số/dấu câu, 1 câu Hy Lạp Heraclitus, `LANGUAGE_NAME` |
| **Wave 1 — Lane A1 (Core UI Short)** | `1.213` | `17` | `<= 90` / `<= 2.500` | **100% Stateless** (`bạn` trong System UI; dịch đủ 240 `Credits`) |
| **Wave 2 — Lane A2 (Entities/Desc)** | `4.505` | `161` | `<= 32` / `<= 3.500` | **100% Stateless** (gom nguyên khối từng Item/Thought/Actor/Quest/Newspaper + cô lập `Collage/CONTENT_POLICY`) |
| **Wave 3 — Lane C (Dialogue Graph)** | `73.726` | `2.200` | `<= 50` / `<= 3.200` | **O(1) Sliding-Window** (9 cụm địa điểm tiến trình, DFS đồ thị, `Alternate1..4`/`tooltip1..10` gắn liền nút cha, cờ `hostility_flip`) |
| **TỔNG** | **`79.559`** | **`2.378`** | **`0` vượt trần** | **Ngân sách O(1) <= 5.500 input tokens / batch** |

Sau **mỗi** micro-batch bắt buộc chạy 2 cổng QA 0-token trước khi ghi checkpoint:
1. `python scripts\qa_batch_validator.py --packet <pkt> --output <out>`
2. `python scripts\qa_pronoun_continuity.py --packet <pkt> --output <out> --fail-on-shifts` (riêng Wave 3)

### 6.2. Bước 4B — Kiểm Toán Hậu Dịch `JP` / `ZH` (`Role A ➔ Tường Lửa 0-CJK ➔ Role B`)
Sử dụng gói ngôn ngữ chính thức đọc-chỉ (`cjk_ref_readonly\jp_terms.json` `99,55%` phủ, `zh_terms.json` `99,33%` phủ):
- **Nhánh 1 (`0`-Token Python UI/Settings/Keybind Homograph Cross-Check):** Chạy `scripts\cjk_ui_homograph_check.py` ngay sau khi xong Wave 1+2 để đối chiếu `EN + ZH + JP` trên mọi nhãn ngắn (`2–30` ký tự), phát hiện lỗi đồng âm UI/đồ họa/phím bấm (lưu ý luôn ưu tiên `JP` khi `ZH` lệch dòng cài đặt!).
- **Nhánh 2 (Kiểm Toán Ngữ Dụng Hội Thoại — `JP` ưu tiên, `Role A ➔ 0-CJK Firewall ➔ Role B`):**
  1. **Tiền lọc Python (`~2–3%` ngữ liệu):** Chỉ chọn dòng có tín hiệu ngữ dụng mạnh trong `JP` (số nhiều ngôi 2 `-tachi/-ra`, phân cấp thái độ gắt, tuổi tác/sắc thái thán từ), bảo vệ toàn bộ nhân vật khóa cứng bằng `"canon_lock": true` từ `_memory\pronoun_ledger.json`.
  2. **Role A (`gemini-4-neon-xhigh`, 0 viết lại tiếng Việt):** Đọc `EN + JP` và xuất Thẻ Ngữ Dụng JSON (`number_2p`, `hierarchy`, `age_vibe`, `temperament`, `interjection_tone`, `is_stylization_only`, `actionable`, `note_vi` thuần tiếng Việt hiện đại).
  3. **Tường Lửa Python `0`-CJK:** Từ chối mọi thẻ chứa ký tự CJK (`\u3000-\u9fff\uff00-\uffef`) hoặc romaji/pinyin (`desu, sama, kisama, omae, ore, gexia...`); loại bỏ các thẻ `is_stylization_only == true` hoặc đề xuất đổi đại từ trên dòng `canon_lock == true`.
  4. **Role B (`gemini-4-neon-xhigh`, `0%` tiếp xúc CJK):** Chỉ đọc `EN + v100/v50 hiện tại + Thẻ Ngữ Dụng sạch + hàng xóm hội thoại + profile modern_noir_realist`, giữ bảo thủ `changed: false` (~70–80%) nếu bản tiếng Việt đã chuẩn xác, rồi chạy lại toàn bộ cổng QA + `verify_readonly.py --check`.
