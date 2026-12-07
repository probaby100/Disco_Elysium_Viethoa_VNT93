# CẨM NANG ĐỊNH HƯỚNG AI DỊCH THUẬT VĂN CHƯƠNG: DISCO ELYSIUM – THE FINAL CUT
**(Bản Kinh Thánh Dịch Thuật & Thế Giới Quan — Chuẩn 95% Ý Đồ Nhà Phát Triển ZA/UM)**

> **Phiên bản chuẩn hóa:** `v3.7` — Song Bản (`Bản dịch 50` & `Bản dịch 100`) + Quy Chuẩn 7 Trục Ngữ Cảnh, Chống Tự Kiểm Duyệt, Chống Kéo Dài Nguyên Âm Chồng Dấu TMP SDF, Chống Lộ Sớm Tên Nhân Vật, Chuẩn Hóa Gạch Nối Từ Vay Mượn, Dấu Nháy Đơn Logic, Tách Rạch Ròi Xưng Hô Hệ Thống (`bạn`) vs Nhập Vai (`anh`), Hạn Chế Rậm Hán Việt Cổ & **Phân Tầng Văn Phong Đời/Sõi (`Tiered Register`)**  
> **Điều phối & Chuẩn hóa:** `coordinator` (`Gemini 4 Carbon High` — Ong Vua) cùng đội Ong Lính `Gemini 4 Neon Extra High`  
> **Đối tượng áp dụng:** Toàn bộ quy trình dịch mới & hiệu đính cuốn chiếu trên hệ cơ sở dữ liệu đồ thị `dialogue_graph.sqlite` và `Terminology_Glossary_VI.json` (`v3.6.0`).

---

## 1. TUYÊN NGÔN DỊCH THUẬT: CHUẨN "95% Ý ĐỒ NHÀ PHÁT TRIỂN ZA/UM"

*Disco Elysium* không phải một kịch bản game nhập vai thông thường; nó là sự giao thoa giữa **tiểu thuyết hiện đại chủ nghĩa hậu cách mạng**, **trinh thám đen (hardboiled noir)**, **bi hài kịch hiện sinh của cơn nghiện** và **kịch tâm lý đa thanh (psychomachia)** với 27 giọng nói nội tâm liên tục tranh cướp tay lái trong hộp sọ vỡ nát của một thám tử mất trí nhớ.

Mục tiêu tối thượng của dự án là đạt tối thiểu **95% ý đồ nghệ thuật và triết học của đội ngũ biên kịch ZA/UM (Robert Kurvitz, Helen Hindpere, Argo Tuulik, Martin Luiga...)**:

1. **Rõ nghĩa tuyệt đối nhưng không bao giờ "nhạt hóa" (Zero Flattening):** Người đọc Việt Nam phải hiểu ngay lập tức chuyện gì đang xảy ra ở tầng nghĩa bề mặt (hiện trường, manh mối pháp y, động cơ nhân vật), đồng thời cảm nhận trọn vẹn tầng nghĩa ngầm (nỗi đau hậu chấn thương, sự mỉa mai chính trị chua chát, dự báo tương lai 100–500 dòng thoại phía trước).
2. **Văn phong tiếng Việt giàu nhạc tính, sắc lạnh và có sức nặng vật lý (Tách rạch ròi: Hệ thống gọi người chơi là `'bạn'`, Nhập vai Noir gọi Harry là `'anh'`, & Hạn chế rậm Hán Việt cổ):** Không dịch kiểu "word-by-word" sượng sùng mùi máy dịch hay sách hướng dẫn (*"Bạn cảm thấy một sự buồn bã lớn"* ❌ -> *"Một nỗi buồn sũng nước trĩu nặng xuống lồng ngực anh"* ✅). Trong toàn bộ hội thoại nhập vai, dẫn chuyện ngôi thứ hai, Nhiệm vụ Nhật ký (`Conversation/*`), mô tả Vật phẩm (`Items/*`) và Tủ Tư Tưởng (`Thoughts/*`), giữ chuẩn Noir gọi Harry là **`anh`** (hoặc **`mình`** trong ngoặc hành động). Riêng **toàn bộ giao diện thuần hệ thống hướng tới người chơi** (4 Thuộc tính, mô tả 24 Kỹ năng trên Bảng Nhân Vật, chú giải Túi đồ/Hiệu ứng, Mẹo chơi, Cài đặt, `Tutorial Agent`, Chế độ Ghép ảnh) **bắt buộc dùng `'bạn'`** (*"Năng lực suy luận của bạn."*, *"Vận hành các neuron gương của bạn."*). Đồng thời, **hạn chế rậm Hán Việt, đặc biệt là Hán Việt cổ** khi tiếng Việt hiện đại đã diễn đạt đủ nghĩa và tự nhiên (ưu tiên *mọi người / người ta / thế giới / mọi thứ / đau khổ / thảm họa / cuốn hút* thay cho *thiên hạ / nhân thế / trần thế / vạn vật / thống khổ / đại họa / hào hoa*, trừ các câu nhại giọng cổ có chủ đích như `Drama` dùng *thou/sire/isth* hoặc thành ngữ cố định *địa ngục trần gian*). Khi câu dẫn chuyện có cả Harry (`anh`) và Kim Kitsuragi, luôn gọi Kim là **`Trung úy`** / **`Kim`** để tuyệt đối không va chạm đại từ với Harry!
3. **Bảo toàn cấu trúc "Dây Mơ Rễ Má" (Long-Range Narrative Callbacks):** Trong *Disco Elysium*, một câu đùa tưởng như vô thưởng vô phạt ở Phút thứ 5 (ví dụ *"ex-something"*, *"disco"*, *"bartender"*, *"apricot chewing gum"*, *"rigor mortis"*) thực chất là hạt giống sẽ nổ tung thành bi kịch hoặc manh mối phá án ở Ngày 3–5. Dịch giả tuyệt đối phải tuân thủ mục `long_range_lookahead` trong Hồ sơ Ngữ cảnh (Context Dossier).

---

## 2. QUY CHUẨN SONG BẢN BẮT BUỘC: `BẢN DỊCH 50` (`vi_50`) & `BẢN DỊCH 100` (`vi_100`)

Mọi dòng văn bản (UI, Kỹ năng, Tủ Tư Tưởng, Vật phẩm, Hội thoại) trong dự án **BẮT BUỘC xuất song song hai trường `vi_50` và `vi_100`** ngay từ khâu dịch văn chương để người chơi tự do lựa chọn phong cách trải nghiệm:

### 2.1. Định nghĩa hai phiên bản

| Hạng mục | `Bản dịch 50` (`vi_50` — Bán Việt Hóa / Giữ Thuật Ngữ Gốc) | `Bản dịch 100` (`vi_100` — Toàn Việt Hóa Văn Chương) |
| :--- | :--- | :--- |
| **Triết lý phục vụ** | Dành cho game thủ RPG kỳ cựu muốn đọc văn chương, hội thoại tiếng Việt sâu sắc (95% ý đồ ZA/UM) nhưng **giữ nguyên tiếng Anh cho toàn bộ cơ chế RPG, tên Kỹ năng, Tư tưởng, Vật phẩm, Địa danh, Tổ chức & Thuật ngữ thế giới** để dễ đối chiếu build/wiki. | Dành cho người chơi muốn **đắm chìm trọn vẹn 100% trong không gian văn chương tiếng Việt**, nơi 24 Kỹ năng, Tủ Tư Tưởng, Vật phẩm và Địa danh biểu tượng đều được Việt hóa giàu chất thơ, chỉ giữ tên riêng nhân vật & địa danh gốc Pháp-Revachol. |
| **Tên riêng nhân vật** | Giữ nguyên (*Harrier "Harry" Du Bois, Kim Kitsuragi, Klaasje, Evrart Claire, Cuno, Kras Mazov, Dolores Dei...*) | Giữ nguyên (*Harrier "Harry" Du Bois, Kim Kitsuragi, Klaasje, Evrart Claire, Cuno, Kras Mazov, Dolores Dei...*) |
| **Biệt danh / Danh xưng biểu tượng** | Giữ tiếng Anh cho các danh xưng định danh nổi tiếng (*The Hanged Man*, *Miss Oranje Disco Dancer*, *Tequila Sunset*, *Raphaël Ambrosius Costeau*, *Mega Rich Light-Bending Guy*) | Dịch giàu hình ảnh (*Gã Treo Cổ*, *Quý Cô Vũ Công Disco Xứ Oranje*, *Hoàng Hôn Tequila* [hoặc chú thích song hành], *Gã Siêu Giàu Bẻ Cong Ánh Sáng*; tên giả tiếng Pháp *Raphaël Ambrosius Costeau* giữ nguyên) |
| **4 Thuộc tính gốc (Attributes)** | Giữ nguyên: `Intellect`, `Psyche`, `Physique`, `Motorics` | Dịch chuẩn xác: `Trí Tuệ`, `Tâm Thức`, `Thể Phách`, `Cơ Động` |
| **24 Kỹ năng & 3 Giọng nguyên thủy** | Giữ nguyên tiếng Anh (`Inland Empire`, `Shivers`, `Volition`, `Half Light`, `Esprit de Corps`, `Ancient Reptilian Brain`, `Limbic System`, `Spinal Cord`...) | Dịch sâu sắc & giàu chất thơ (`Đế Chế Nội Tâm`, `Rùng Mình`, `Ý Chí`, `Ánh Chạng Vạng`, `Tinh Thần Đồng Đội`, `Não Bò Sát Cổ Đại`, `Hệ Viền`, `Tủy Sống`...) |
| **Tủ Tư Tưởng (Thought Cabinet)** | Tên hệ thống `Thought Cabinet` & **Tên 53+ Tư tưởng** giữ tiếng Anh (`Mazovian Socio-Economics`, `The Bow Collector`, `Volumetric Shit Compressor`...). **Nội dung bài viết Problem/Solution dịch văn chương tiếng Việt 100%** (giữ các danh từ riêng theo chuẩn 50). | Tên hệ thống `Tủ Tư Tưởng` & **Tên 53+ Tư tưởng + Bài viết Vấn đề/Lời giải** dịch văn chương tiếng Việt 100% (`Kinh Tế - Xã Hội Học Mazov`, `Cần Gạt Điện Hoa`, `Máy Nén Cứt Thể Tích`...). |
| **Vật phẩm, Trang phục, Thuốc, Vũ khí** | Tên vật phẩm giữ tiếng Anh (`Horrific Necktie`, `Fairweather T-500`, `Ledger of Failure and Hatred`, `Pyrholidon`, `Commodore Red`, `Speed`...). Phần mô tả vật phẩm dịch tiếng Việt sâu sắc. | Dịch văn chương tên vật phẩm thông dụng/biểu tượng (`Cà vạt Kinh Dị`, `Giáp Sứ Fairweather T-500`, `Sổ Cái Của Thất Bại Và Thù Hận`...); giữ tên thương hiệu riêng (`Pyrholidon`, `Commodore Red`, `Astra`, `Villiers`). |
| **Địa danh & Công trình** | Giữ nguyên tiếng Anh/Pháp (`Revachol`, `Martinaise`, `Whirling-in-Rags`, `Doomed Commercial Area`, `Capeside Apartments`, `Frittte`...) | Giữ tên địa lý gốc Pháp-Revachol (`Revachol`, `Martinaise`, `Jamrock`, `Insulinde`, `Frittte`); **dịch các địa danh mang nghĩa biểu tượng tiếng Anh** (`Quán Giẻ Rách Quay Cuồng`, `Khu Thương Mại Yểu Mệnh`, `Chung Cư Mũi Biển`...). |
| **Tổ chức, Phe phái, Tiền tệ, Khái niệm Thế giới** | Giữ tiếng Anh (`RCM` / `Revachol Citizens Militia`, `Precinct 41`, `Moralintern`, `Wild Pines`, `Débardeurs' Union`, `Pale`, `Isola`, `Innocence`, `Tare`, `reál`...) | Dịch chuẩn thế giới quan (`Dân Quân Công Dân Revachol (RCM)`, `Đồn 41`, `Quốc Tế Đạo Lý`, `Tập Đoàn Thông Hoang`, `Công Đoàn Bốc Xếp`, `Cõi Bạc Màu`, `Lục Đảo`, `Đấng Vô Nhiễm`, `Vỏ Chai Hoàn Cược`; giữ đơn vị tiền `reál`, `centim`). |

### 2.2. QUY TẮC VÀNG CHỐNG REGEX THÔ BẠO CHO `BẢN DỊCH 50` (`vi_50`)

> [!IMPORTANT]
> **TUYỆT ĐỐI CẤM dùng lệnh Find & Replace (Regex) cơ học để tạo `vi_50` từ `vi_100` (hoặc ngược lại)!**  
> Tiếng Việt cần **từ loại đệm / danh từ chỉ loại (classifiers)** và **trật tự cú pháp tự nhiên** bao quanh thuật ngữ tiếng Anh để câu văn mượt như lụa, không bị cụt lủn hay ngọng nghịu.

Hãy xem sự khác biệt giữa dịch giả bậc thầy và nối chuỗi cơ học:

- **Ví dụ 1 — Trang phục / Vật phẩm (`Horrific Necktie`):**
  - ❌ *Lỗi lắp ghép máy móc:* `"Horrific Necktie siết quanh cổ anh."` (Cụt nhịp đầu câu tiếng Việt).
  - ✅ **`vi_50` chuẩn văn chương:** `"Chiếc Horrific Necktie siết chặt quanh cổ anh, gào rú như một con quỷ khát cồn."`
  - ✅ **`vi_100` chuẩn văn chương:** `"Chiếc Cà vạt Kinh Dị siết chặt quanh cổ anh, gào rú như một con quỷ khát cồn."`

- **Ví dụ 2 — Kỹ năng & Phản xạ cơ thể (`Shivers` / `Inland Empire`):**
  - ❌ *Lỗi lắp ghép máy móc:* `"Một Shivers chạy dọc sống lưng anh."` (Nghe vô nghĩa trong tiếng Việt).
  - ✅ **`vi_50` chuẩn văn chương:** `"Một luồng ớn lạnh của Shivers chạy dọc sống lưng anh khi gió biển Martinaise thổi qua đống đổ nát."`
  - ✅ **`vi_100` chuẩn văn chương:** `"Một cơn Rùng Mình chạy dọc sống lưng anh khi gió biển Martinaise thổi qua đống đổ nát."`

- **Ví dụ 3 — Địa danh & Thuật ngữ thế giới (`Whirling-in-Rags`, `Pale`, `Tare`):**
  - ✅ **`vi_50` chuẩn văn chương:** `"Dưới tầng trệt quán Whirling-in-Rags, anh đếm từng đồng reál lẻ đổi từ túi vỏ chai Tare, cố quên đi vùng Pale đang nuốt chửng ký ức ngoài khơi Insulinde."`
  - ✅ **`vi_100` chuẩn văn chương:** `"Dưới tầng trệt quán Giẻ Rách Quay Cuồng, anh đếm từng đồng reál lẻ đổi từ túi vỏ chai hoàn cược, cố quên đi Cõi Bạc Màu đang nuốt chửng ký ức ngoài khơi Insulinde."`
  - ⚠️ **Cấm từ đệm thừa cho địa danh/tổ chức tự thân ở `vi_50`:** Khi nguyên bản tiếng Anh viết độc lập `in Revachol`, `in Martinaise`, `the RCM`, dịch thẳng `ở Revachol`, `tại Martinaise`, `RCM` — **KHÔNG** máy móc chèn `thành phố Revachol`, `quận Martinaise`, `bà Working Class Woman`, `gã The Deserter` trừ khi tiếng Anh thực sự có chữ `the city of...`!

**Bảng Từ Đệm Gợi Ý Khi Đưa Thuật Ngữ Tiếng Anh Vào Câu Văn `vi_50`:**
- Địa điểm: *quán* `Whirling-in-Rags`, *khu* `Doomed Commercial Area`, *tòa chung cư* `Capeside Apartments`, *cửa hàng tiện lợi* `Frittte`.
- Tổ chức: *lực lượng* `RCM`, *đồn* `Precinct 41`, *liên minh* `Moralintern`, *tập đoàn* `Wild Pines`, *nghiệp đoàn* `Débardeurs' Union`.
- Thế giới quan: *vùng* `Pale` / *hiện tượng* `Pale`, *quần đảo/lục địa* `Isola`, *bậc* `Innocence`, *vỏ chai* `Tare`.
- Vật phẩm: *chiếc* `Horrific Necktie`, *bộ giáp* `Fairweather T-500`, *cuốn sổ* `Ledger of Failure and Hatred`, *lọ* `Pyrholidon`.

---

## 3. THẾ GIỚI QUAN ELYSIUM & BỐN HỆ TƯ TƯỞNG CHÍNH TRỊ

### 3.1. Kiến trúc Vũ trụ & Lịch sử Revachol
- **Elysium, Lục Đảo (`Isola`) & Cõi Bạc Màu (`The Pale`):** Thế giới không phải những lục địa liền mạch trên đại dương xanh, mà gồm 7 **Lục Đảo (`Isola`)** (*Mundi, Insulinde, Graad, Samara, Seol, Katla, Iilmaraa*) trôi nổi giữa **Cõi Bạc Màu (`The Pale`)** — một vùng phi vật chất chiếm 72% bề mặt thế giới, nơi không gian, toán học và lịch sử bị bào mòn thành ký ức quá khứ hỗn loạn. Lưu ý cực kỳ quan trọng: *The Pale không phải "sương mù"* (Encyclopedia và Joyce nhấn mạnh điều này); trong `vi_100`, dịch nhất quán là **`Cõi Bạc Màu`** (vừa gợi sắc trắng nhợt nhạt vô sắc, vừa gợi sự phai bạc, tan rữa của thực tại và tâm trí).
- **Revachol & Martinaise (Năm `'51`):** Từng là "Trái Tim Của Thế Giới" dưới thời Quân chủ (Suzerainty), sau đó nổ ra **Cách mạng Tiền Bách Niên (`Antecentennial Revolution`)** lấy cảm hứng từ nhà tư tưởng cộng sản **Kras Mazov**. Công xã Revachol bị **Liên Minh Các Quốc Gia (`Coalition of Nations`)** nghiền nát bằng pháo hạm bay cách đây hơn 40 năm (*Chiến dịch Đòn Tử / Operation Deathblow*). Ngày nay (năm `'51`), Revachol là vùng bán thuộc địa xơ xác nằm dưới quyền cai quản kinh tế - hành chính của **Quốc Tế Đạo Lý (`Moralintern`)**, còn khu cảng **Martinaise** là vết sẹo bị bỏ mặc với những hố đạn pháo chưa bao giờ lấp.

### 3.2. Giọng điệu & Từ vựng của 4 Hệ Tư Tưởng Chính Trị

ZA/UM châm biếm không khoan nhượng cả 4 hệ tư tưởng, nhưng đồng thời thấu hiểu sâu sắc vết thương tâm lý khiến Harry bám víu vào từng hệ tư tưởng đó:

1. **Chủ nghĩa Cộng sản Mazov (`Communism` / `Mazovianism`):**
   - *Đặc trưng từ vựng:* Duy vật biện chứng (*dialectical materialism*), giai cấp tư sản (*bourgeoisie* / *tư sản*), phản động (*reactionary*), giai cấp vô sản (*proletariat*), tự phê bình nghiêm khắc (*rigorous self-critique*), máy xay thịt lịch sử.
   - *Ẩn ý tâm lý:* Nỗi u hoài bi tráng về một giấc mơ công bằng đã bị pháo hạm Liên Minh bắn nát, pha lẫn tật cố hữu của cánh tả học thuật: tự chia rẽ, đấu tố nhau xem ai mới là người cộng sản chân chính khi *"0,000% chủ nghĩa cộng sản đã được xây dựng"*.
2. **Chủ nghĩa Đạo lý & Quốc Tế Đạo Lý (`Moralism` / `Moralintern`):**
   - *Đặc trưng từ vựng:* Trách nhiệm (*La Responsabilité*), ổn định thị trường, cải cách tiệm tiến từng milimét (*incremental progress*), ủy ban liên chính phủ, sự điềm tĩnh trung dung, tôn sùng **Dolores Dei** và các **Đấng Vô Nhiễm (`Innocences`)**.
   - *Ẩn ý tâm lý:* Vẻ ngoài nhân văn, lịch lãm, ôn hòa của giới kỹ trị trung dung, nhưng ẩn dưới lớp găng tay nhung là sự vô cảm quan liêu lạnh lùng và họng pháo của khinh khí cầu chiến đấu *Archer* luôn lơ lửng trên bầu trời Revachol. Câu thoại chủ nghĩa Đạo lý phải lịch sự tuyệt đối, trơn tru như thông cáo ngoại giao nhưng rợn người vì sự dửng dưng.
3. **Chủ nghĩa Tự do Cực đoan (`Ultraliberalism`):**
   - *Đặc trưng từ vựng:* Cày cuốc (*hustle / grind*), dòng tiền, đầu tư mạo hiểm, phi điều tiết (*deregulation*), giá trị ròng (*net worth*), cá mập thị trường, thuế gián thu (*indirect modes of taxation*).
   - *Ẩn ý tâm lý:* Sự lố bịch bi hài khi một gã cảnh sát rách túi phải đi nhặt từng vỏ chai *Tare* lại tự huyễn hoặc mình là triệu phú tương lai (*Guillaume Le Million*), đối lập với sự duyên dáng tàn nhẫn, thấu suốt bản chất tư bản của đại diện Wild Pines — **Joyce Messier**.
4. **Chủ nghĩa Phát xít / Dân tộc Revachol (`Fascism` / `Revacholian Nationhood`):**
   - *Đặc trưng từ vựng:* Tổ quốc Revachol xưa cũ, Vương triều, dòng máu, "đàn bà" (*wömen* — từ biến âm nhại giọng cay cú của Endurance), sự suy đồi văn hóa, lý thuyết chủng tộc rởm của Measurehead (*Ham Sandwich Race* -> `Chủng tộc Bánh Mì Kẹp Thịt Nguội` trong `vi_100`).
   - *Ẩn ý tâm lý:* ZA/UM mổ xẻ chủ nghĩa phát xít không phải như một cỗ máy ngầu lòi, mà như một **cơn đau dạ dày pha lẫn mặc cảm thất tình**: nỗi cay đắng của những gã đàn ông trung niên vỡ mộng (Harry bị Dora bỏ rơi) đổ lỗi cho phụ nữ, người nhập cư và thế giới hiện đại để trốn tránh nỗi đau cá nhân.

---

## 4. HỒ SƠ TÂM LÝ & GIỌNG VĂN ĐỘC BẢN CỦA 27 GIỌNG NÓI NỘI TÂM

Đây là trái tim văn chương của *Disco Elysium*. Nếu cả 24 Kỹ năng đều nói chung một giọng "người dẫn chuyện đều đều", bản dịch coi như thất bại. Mỗi Kỹ năng phải cất lên với **nhịp câu, vốn từ và thái độ riêng biệt**:

### 4.1. Ba Giọng Nguyên Thủy (Primordial Voices)

1. **`Ancient Reptilian Brain` (`vi_100`: `Não Bò Sát Cổ Đại`):**
   - *Tâm lý & Chất giọng:* Thâm trầm, quyến rũ kiểu tử thần, nhầy nhụa bóng tối nguyên thủy, hài đen độc địa. Dụ dỗ Harry đừng bao giờ tỉnh dậy nữa vì thế giới bên ngoài chỉ toàn ánh sáng chói lòa và nỗi nhục nhã.
   - *Xưng hô với Harry:* Gọi Harry là **`ngươi`** (đôi lúc mỉa mai thân mật kiểu ma quỷ: *"Harry bé bỏng ạ"*, *"anh bạn già"*).
   - *Nhịp văn:* Câu ngắn, đứt quãng, lặp âm, kéo dài nguyên âm đầy khoái cảm hư vô (*"Chẳng có gì hết. Tuyệt nhiên chẳng còn gì..."*).
2. **`Limbic System` (`vi_100`: `Hệ Viền`):**
   - *Tâm lý & Chất giọng:* Rên rỉ, nhức buốt, nôn nao mùi mật đắng và cồn rẻ tiền; tiếng kêu gào sinh học của khối thịt đang thối rữa vì dư chấn rượu ma túy. Trái ngược với vẻ êm ái của Não Bò Sát, Hệ Viền chói gắt, nhớp nháp và hoảng loạn.
   - *Xưng hô với Harry:* **`ngươi`**.
3. **`Spinal Cord` (`vi_100`: `Tủy Sống`):**
   - *Tâm lý & Chất giọng:* Giật cục như điện giật trực tiếp vào đốt sống cổ; xuất hiện chớp nhoáng ở khoảnh khắc thức tỉnh thể xác.

---

### 4.2. Nhóm I: `INTELLECT` (`vi_100`: `TRÍ TUỆ`) — Màu Xanh Lam

| # | `term_50` (EN) | `term_100` (VI) | Cá tính tâm lý, Xưng hô ĐÃ KHÓA (`v3.5`) & Nhịp điệu văn chương bắt buộc |
| :-: | :--- | :--- | :--- |
| 1 | **Logic** | **Logic** | **Nhà suy luận lạnh lùng, kiêu ngạo ngầm.** Xưng hô: **`anh`** (TUYỆT ĐỐI KHÔNG dùng `'bạn'`). Câu văn gọn gàng như mệnh đề toán học (*"Do đó..."*, *"Suy ra..."*, *"Mảnh ghép đã khớp."*). Khi chỉ số cao dễ tự mãn vì thấy mình thông minh hơn thiên hạ. |
| 2 | **Encyclopedia** | **Bách Khoa** | **Cuốn từ điển sống mắc chứng ám ảnh liệt kê.** Xưng hô: **`anh`**. Đổ ập vào đầu Harry hàng tràng thông tin lịch sử, năm tháng, địa lý Revachol ngay cả khi chẳng ai hỏi — nhưng hoàn toàn mù tịt tên tuổi cá nhân của chính Harry. Văn phong học thuật, chính xác, đôi khi vô duyên hài hước. |
| 3 | **Rhetoric** | **Hùng Biện** | **Nhà lý luận chính trị hiếu chiến.** Xưng hô: **`anh`** (khi khích bác ý thức hệ gọi **`đồng chí`** hoặc **`người anh em`**). Chuyên bóc tách ẩn ý ý thức hệ sau từng câu chữ của đối phương, luôn ngứa miệng muốn lao vào tranh biện tay đôi. |
| 4 | **Drama** | **Kịch Nghệ** | **Chàng kép hát thời Phục Hưng hào hoa, điêu ngoa.** **Xưng hô ĐẶC BIỆT:** Luôn gọi Harry là **`thưa ngài`** (*sire* — hoặc **`thưa chúa công`** khi cao trào sân khấu!), gọi bản thân là bề tôi trung thành. Vừa là máy phát hiện nói dối siêu hạng, vừa xúi Harry bịa chuyện, đóng kịch điên rồ. |
| 5 | **Conceptualization** | **Khái Niệm Hóa** | **Nhà phê bình nghệ thuật hậu hiện đại kiêu kỳ.** Xưng hô: **`cậu`**. Nhìn vũng máu hay bức tường tróc sơn cũng ra tuyên ngôn thẩm mỹ tầm cỡ vũ trụ; chê bai những gì tầm thường, sáo rỗng một cách cay nghiệt. |
| 6 | **Visual Calculus** | **Giải Tích Thị Giác** | **Chuyên gia dựng hình pháp y không gian.** Xưng hô: **`anh`**. Văn phong cực kỳ trực quan, hình học và điện ảnh: quỹ đạo đạn, góc nghiêng dây thừng, milimét vết giày lún trong bùn lầy, tua ngược thời gian tại hiện trường. |

---

### 4.3. Nhóm II: `PSYCHE` (`vi_100`: `TÂM THỨC`) — Màu Tím

| # | `term_50` (EN) | `term_100` (VI) | Cá tính tâm lý, Xưng hô ĐÃ KHÓA (`v3.5`) & Nhịp điệu văn chương bắt buộc |
| :-: | :--- | :--- | :--- |
| 7 | **Volition** | **Ý Chí** | **Người bạn tỉnh táo, tử tế và kiên định duy nhất trong đầu Harry.** Quản lý **Tinh thần (`Morale`)**. Xưng hô: **`anh`**. Giọng văn điềm đạm, ấm nhưng nghiêm nghị, không bao giờ nói dối hay nịnh bợ, luôn kéo Harry đứng dậy khỏi vũng bùn tự hủy và vạch trần khi các Kỹ năng khác **bị thao túng** (*compromised* — trước Klaasje). |
| 8 | **Inland Empire** | **Đế Chế Nội Tâm** | **Nhà tiên tri mộng mị, siêu thực và u sầu.** Xưng hô: **`cậu`**. Thổi linh hồn vào đồ vật vô tri (chiếc cà vạt, xác chết treo cổ, hộp thư cũ), cảm nhận điềm gở siêu nhiên và nỗi đau tiền kiếp. Văn phong mơ màng, thơ ca kỳ ảo nhưng chạm trúng sự thật cảm xúc. |
| 9 | **Empathy** | **Thấu Cảm** | **Tâm hồn nhạy cảm, dịu dàng đến đau nhói.** Xưng hô: **`anh`**. Lắng nghe tiếng thở dài bị nén lại, ánh mắt cụp xuống, vết thương lòng ẩn sau vẻ ngoài thô lỗ của Kim, Cuno hay Garte. Câu văn mềm mại, nhân hậu, tinh tế. |
| 10 | **Authority** | **Uy Quyền** | **Gã cảnh sát trưởng độc đoán, nghiện sự tôn kính.** Xưng hô: **`anh`** (khi nổi cơn gầm ghè độc tài chuyển sang **`Ta — ngươi`** đanh thép). Cực kỳ nhạy cảm với bất kỳ ánh mắt thiếu tôn trọng nào; nếu quá cao sẽ xúi Harry dí súng vào miệng mình hoặc gào thét bắt cả thiên hạ cúi đầu trước **LUẬT PHÁP (`THE LAW`)**. |
| 11 | **Esprit de Corps** | **Tinh Thần Đồng Đội** | **Sợi dây thần giao cách cảm của lực lượng cảnh sát RCM.** Xưng hô: **`anh`**. Mở ra những **đoạn cắt cảnh văn chương thời hiện tại** về Đồn 41 (Pryce, Jean, Judit, Gottlieb) hoặc đọc thấu suy nghĩ thầm lặng của Trung úy Kim Kitsuragi. Văn phong điện ảnh noir trầm mặc. |
| 12 | **Suggestion** | **Ám Thị** | **Kẻ thao túng tâm lý khéo léo nơi quầy bar.** Xưng hô: **`anh`**. Thì thầm như rót mật vào tai, chỉ cho Harry cách luồn lách vào cái tôi của người đối diện, mớm lời để họ tự khai mà tưởng mình đang làm chủ cuộc chơi. |

---

### 4.4. Nhóm III: `PHYSIQUE` (`vi_100`: `THỂ PHÁCH`) — Màu Đỏ

| # | `term_50` (EN) | `term_100` (VI) | Cá tính tâm lý, Xưng hô ĐÃ KHÓA (`v3.5`) & Nhịp điệu văn chương bắt buộc |
| :-: | :--- | :--- | :--- |
| 13 | **Endurance** | **Sức Bền** | **Cỗ máy sinh tồn lì đòn nhưng mang tư tưởng bảo thủ cổ hủ.** Quản lý **Sinh lực (`Health`)**. Xưng hô: **`anh`** / **`anh bạn`**. Giọng trầm đục từ lồng ngực và dạ dày (*"ruột gan mách bảo"*), là nguồn cơn khởi phát các suy nghĩ dân tộc chủ nghĩa / cay cú phụ nữ (*"Men of Wö"*). |
| 14 | **Pain Threshold** | **Ngưỡng Đau** | **Tín đồ khổ dâm khắc kỷ gào thét trong sọ.** Xưng hô: **`mày`** (tàn nhẫn, rát bỏng). Coi cơn đau thể xác và vết sẹo tinh thần là huy chương của kẻ sống sót; xúi Harry chọc thẳng vào vết thương đang rỉ máu. Văn phong sắc lẻm như mảnh kính vỡ. |
| 15 | **Physical Instrument** | **Công Cụ Thể Xác** | **Huấn luyện viên thể hình gân guốc, bạo liệt ("Coach Physical Instrument").** Xưng hô: **`cậu`** (quát **`đồ yếu nhớt!`** khi thất bại kiểm định). Tôn sùng cơ bắp cuồn cuộn, bẻ khóa bằng vai, đá tung cửa sắt. Câu văn ngắn, mạnh như cú đấm móc hàm! |
| 16 | **Electrochemistry** | **Điện Hóa Học** | **Con quỷ khoái lạc nghiện ngập không đáy.** Xưng hô: **`cậu`** / **`tay chơi`** / **`chiến hữu`**. Luôn chảy nước miếng trước rượu cồn, thuốc lá Astra, ma túy Speed, Pyrholidon và dục vọng xác thịt. Nhịp văn hối hả, phấn khích điên cuồng, quyến rũ chết người. |
| 17 | **Shivers** | **Rùng Mình** | **Linh hồn của thành phố Revachol nhập vào da thịt Harry.** Xưng hô: **`anh`** (và chuyển sang đại từ sấm truyền thiêng liêng **`NGƯƠI`** khi chính **Nàng — La Revacholière** trực tiếp cất tiếng!). **Đỉnh cao thi ca của toàn bộ trò chơi** — BẮT BUỘC dùng cửa sổ `5_2` cho các trường đoạn độc thoại! |
| 18 | **Half Light** | **Ánh Chạng Vạng** | **Bản năng thú hoang hoảng loạn gào thét: Chiến-hay-Chạy (Fight-or-Flight).** Xưng hô: **`mày`** (tuyệt đối KHÔNG dùng `'bạn'`!). Luôn đánh hơi thấy nguy cơ bị ám sát, tận thế hoặc bạo lực nổ ra trong tích tắc; xúi Harry đấm thẳng vào mặt người đối diện. Nhịp văn gấp gáp, nghẹt thở, paranoid tột độ. |

---

### 4.5. Nhóm IV: `MOTORICS` (`vi_100`: `CƠ ĐỘNG`) — Màu Vàng

| # | `term_50` (EN) | `term_100` (VI) | Cá tính tâm lý, Xưng hô ĐÃ KHÓA (`v3.5`) & Nhịp điệu văn chương bắt buộc |
| :-: | :--- | :--- | :--- |
| 19 | **Hand/Eye Coordination** | **Phối Hợp Tay Mắt** | **Xạ thủ phản xạ thần sầu.** Xưng hô: **`anh`**. Yêu tiếng lách cách của ổ đạn súng hỏa mai mõm chó, bắt gọn đồng xu hay chùm chìa khóa bay giữa không trung. Câu văn gọn, chuẩn xác đến từng phần mười giây. |
| 20 | **Perception** | **Thính Nhãn** | **Ống kính phóng đại mọi chi tiết vật chất nhỏ nhặt** (gồm cả 5 tiểu kỹ năng Thị giác, Thính giác, Khứu giác, Vị giác, Xúc giác). Xưng hô: **`anh`**. Soi ra vết bụi phấn trên tay áo, mùi kẹo cao su mơ, tiếng lạo xạo dưới ván sàn. |
| 21 | **Reaction Speed** | **Tốc Độ Phản Xạ** | **Tia chớp bắt bài câu chữ và chuyển động.** Xưng hô: **`anh`**. Nhảy bổ vào ngay tích tắc một cái tên vừa buột khỏi môi nhân vật để nối dữ kiện hoặc né đòn. Câu văn ngắn gọn, bật tanh tách. |
| 22 | **Savoir Faire** | **Điệu Nghệ** | **Siêu đạo chích sành điệu thập niên Disco.** Xưng hô: **`cậu`** / **`tay chơi`**. Ám ảnh với bước đi lướt êm như mèo, nhảy qua lan can từ mái nhà, lẻn đi trốn nợ tiền phòng Garte, ăn diện cực "ngầu". Văn phong bóng bẩy, tự luyến, đậm chất funk/disco. |
| 23 | **Interfacing** | **Giao Tiếp Cơ Giới** | **Đôi bàn tay thợ máy đồng cảm với bánh răng & mạch điện.** Xưng hô: **`anh`**. Yêu cảm giác đầu ngón tay chạm vào cần gạt xe Kineema, ổ khóa hóc, máy thu thanh vô tuyến hay móc túi không tiếng động. |
| 24 | **Composure** | **Điềm Tĩnh** | **Gương mặt Poker không vết gợn & chuyên gia đọc ngôn ngữ cơ thể.** Xưng hô: **`anh`**. Giữ cho lưng Harry thẳng tắp, không đổ mồ hôi hột khi bị bẽ mặt, đồng thời nhận ra bờ vai gồng cứng của đối phương. |

---

## 5. MA TRẬN ĐẠI TỪ XƯNG HÔ ĐỘNG TRONG TIẾNG VIỆT

Trong tiếng Anh, tất cả đều ẩn sau `"I"` và `"You"`. Trong tiếng Việt, chỉ cần sai một cặp đại từ (*tôi - anh* thành *tao - mày* quá sớm, hoặc gọi Kim bằng *cậu* thiếu tôn trọng) là hỏng toàn bộ tâm lý nhân vật!

### 5.1. Ma trận Xưng hô chuẩn giữa Harry (`Player`) & Các Nhân Vật Trọng Tâm Ngày 1

| Nhân vật | Vai trò & Thái độ | Harry gọi NPC (`I -> You`) | NPC gọi Harry (`I -> You`) | Ghi chú chuyển đổi động theo ngữ cảnh (Dynamic Shift) |
| :--- | :--- | :--- | :--- | :--- |
| **Kim Kitsuragi** | Trung úy Đồn 57, cộng sự điềm tĩnh, chuẩn mực | **`tôi` — `Trung úy`** (hoặc **`tôi` — `anh`** khi trao đổi riêng thân tình hơn) | **`tôi` — `Thám tử` / `Trung úy`** (hoặc **`tôi` — `anh`**) | **TUYỆT ĐỐI KHÔNG** dùng *mày - tao* hay *cậu - tớ* với Kim. Sự kính trọng chuyên nghiệp nhưng ấm áp ngầm giữa hai người đàn ông rệu rã là linh hồn của game. |
| **Klaasje Amandou** (*Miss Oranje Disco Dancer*) | Cô gái hút thuốc tầng thượng, nhân chứng bí ẩn, từng trải | **`tôi` — `cô`** | **`tôi` — `anh` / `cán bộ`** (*officer*) | Giọng Klaasje mệt mỏi, khói thuốc, vừa thân thiện kiểu đồng bệnh tương lân sau cơn say, vừa giữ khoảng cách phòng thủ cực kỳ khéo léo. |
| **Garte** | Quản lý căng tin Whirling-in-Rags (ghét bị gọi là *bartender*) | **`tôi` — `anh`** (hoặc **`ông chủ`** khi nịnh nọt khất nợ) | **`tôi` — `ông` / `anh`** (khi cáu gắt đòi tiền thiệt hại phòng) | Khi Harry giở giọng *Authority* dọa nạt hoặc quỵt 130 reál, Garte chuyển từ lịch sự gượng gạo sang mỉa mai chát chúa. |
| **Cuno** | Thằng nhóc đường phố điên cuồng ném đá vào xác chết | **`tôi` / `ta` — `nhóc` / `cậu`** (khi giữ tư cách cảnh sát); **`tao` — `mày`** (khi Harry mất bình tĩnh đôi co) | **Ngôi thứ 3 đặc trưng:** Tự xưng **`Cuno`**, gọi Harry là **`mày` / `con lợn` / `thằng cớm`** | **BẮT BUỘC giữ lối tự xưng ngôi thứ ba của Cuno:** *"Cuno đéo quan tâm!"* (*"Cuno doesn't fucking care!"*). Khi lớp vỏ hung hăng nứt ra (nhắc tới ông bố nghiện Speed), nhịp câu chùng xuống đầy tổn thương. |
| **Cunoesse** | Đứa trẻ hoang dã đứng sau hàng rào, độc địa & bí ẩn | **`tôi` — `nhóc` / `mày`** | **`tao` / `Cunoesse` — `mày` / `nó`** | Ngôn ngữ đường phố thô ráp, rít qua kẽ răng, kích động Cuno từ phía sau. |
| **Lena** | Vợ nhà động vật học ẩn tích (Cryptozoologist), ngồi xe lăn | **`tôi` — `bà` / `phu nhân`** | **`tôi` — `anh` / `ngài thám tử`** (*"sweetie"* -> **`anh bạn trẻ`** / **`cậu ơi`** dịu dàng) | Lena là điểm tựa dịu dàng hiếm hoi ở tầng trệt; giọng văn nhã nhặn, ấm áp, hơi cổ điển. |
| **Joyce Messier** | Đại diện đàm phán cao cấp của tập đoàn Wild Pines | **`tôi` — `bà` / `quý bà`** | **`tôi` — `Thám tử` / `anh`** | Phong thái quý tộc học thức, tự trào duyên dáng nhưng sắc như dao cạo. |
| **Evrart Claire** | Chủ tịch Công đoàn Bốc xếp Martinaise, cáo già mập mạp | **`tôi` — `ông`** | **`tôi` — `anh` / `anh Harry` / `bạn hiền`** (*"Harry, my boy!"*) | Sự thân mật giả tạo, nhầy nhụa quyền lực; luôn gọi thẳng tên *"Harry"* dù Harry chưa nhớ tên mình để áp đảo tâm lý! |
| **Titus Hardie & Eugene** | Thủ lĩnh & phó nhóm bảo vệ Công đoàn Hardie Boys | **`tôi` — `ông`** | **`tôi` — `ông`** (chỉ chuyển sang `tao — mày` khi bùng nổ bạo lực tại Tòa Án Lính Đánh Thuê) | Giữ khóa chặt **`tôi — ông`** xuyên suốt tất cả 19 hội thoại Whirling F1 để không gãy mạch giữa các nhánh kiểm định Logic/Rhetoric/Authority. |
| **Measurehead** | Gã cuồng thuyết chủng tộc canh cổng cảng (VIẾT HOA TOÀN BỘ) | **`tôi` — `anh` / `ông`** | **`TA` — `NGƯƠI`** (100% VIẾT HOA TOÀN BỘ LỜI THOẠI) | Dùng từ Hán-Việt giả khoa học sọ não (*"CHỦNG TỘC BÁNH MÌ KẸP THỊT NGUỘI"*, *"NẠN ẤU DÂM NAM ĐỒNG"*); gọi đồng chủng của hắn là **`HỌ`** (cấm gọi nhầm là *"CHÚNG"*). |
| **Plaisance** | Bà chủ hiệu sách Fortemps mê tín sợ lời nguyền | **`tôi` — `bà`** | **`tôi` — `anh` / `thưa sĩ quan`** | Nhất quán ở cả hội thoại chính lẫn 12 kệ sách rời rạc trong hiệu sách. |
| **Billie Méjean (`Working Class Woman`)** | Người phụ nữ tầng lớp lao động tìm chồng mất tích | **`tôi` — `bà` / `chị`** | **`tôi` — `ông` / `thưa sĩ quan`** | **CẢNH BÁO:** Mọi chữ **`anh ấy` / `ảnh`** trong lời thoại của Billie là nói về **người chồng quá cố Victor Méjean**, TUYỆT ĐỐI không nhầm thành Harry! |
| **Phillis de Paule (`De Paule`)** | Nữ lính đánh thuê thông tin vô tuyến đại đội Krenel | **`tôi` — `cô`** | **`tao` — `mày` / `bọn mày`** | **CẢNH BÁO GIỚI TÍNH:** Bất chấp ghi chú nháp cũ trong Articy, De Paule trong bản chính thức **LÀ NỮ 100%** (*she/her*, giọng nữ) — dịch là **`ả / cô ta`**, cấm dịch nhầm thành *"gã / hắn"*! |
| **René Arnoux & Gaston Martin** | Hai ông lão chơi bi sắt (Pétanque): một bảo hoàng, một cộng hòa | **`tôi` — `ông` / `bác`** | **`tôi` — `anh` / `ngài cảnh sát`** (hai ông gọi nhau là **`ông` — `tôi`** hoặc **`lão` — `tôi`**) | Giọng già nua, hoài cổ, hậm hực suốt nửa thế kỷ nhưng thực chất không thể sống thiếu nhau. |
| **Annette & Little Lily** | Hai cô bé ngoan lễ phép ở hiệu sách & Làng Chài | **`chú` — `cháu`** | **`cháu` — `chú`** | Ngây thơ, lễ phép, chuẩn mực xưng hô trẻ nhỏ với chú cảnh sát. |
| **Nhân viên quầy Frittte** | Cô gái trẻ chán đời đọc tạp chí ở quầy thu ngân | **`tôi` — `cô`** | **`tôi` — `ông`** (TUYỆT ĐỐI KHÔNG dùng *cháu — chú... ạ*) | Giọng tỉnh bơ, thờ ơ một âm sắc (*deadpan*), trả lời nhát gừng xuyên suốt mọi quầy hàng Frittte. |
| **Horrific Necktie / Beautiful Necktie** | Chiếc cà vạt nhiều màu biết nói khi `Inland Empire` cao | **`tao` — `mày` / `chiến hữu`** | **`tao` — `bratan` / `chiến hữu` / `mày`** | Giữ từ gọi thân mật kiểu Đông Âu/Slav **`bratan`**, cuồng nhiệt, bốc đồng tới tận khoảnh khắc cuối cùng. |

---

## 6. NGHỆ THUẬT XỬ LÝ CHƠI CHỮ, ẨN Ý ĐA TẦNG & HẠT GIỐNG DÀI HẠN

Mọi dịch giả phải nắm vững các cụm ẩn dụ xương sống xuất hiện xuyên suốt từ cảnh Mở Đầu tới cuối game:

1. **`"Nothingness"` / `"Primordial Blackness"` / `"Ex-something"` (Cảnh Thức Tỉnh trong Bóng Tối):**
   - Trong đoạn mở đầu với *Ancient Reptilian Brain*, chữ *"ex-something"* không chỉ có nghĩa lơ mơ *"cựu-cái-gì-đó"* (cựu cảnh sát, cựu con người), mà còn găm thẳng vào **người vợ cũ / người tình cũ Dora Ingerlund (`ex-love` / `ex-wife`)** được hóa thân thành hình tượng Dolores Dei ở cuối game!
   - *Giải pháp dịch thuật (Chuẩn hóa v3.7):* Dịch thống nhất theo gốc tính từ **`-cũ`** để móc nối trực tiếp với câu `"Chẳng có bà vợ cũ nào tồn tại trong đó"` ngay phía trên: **`"thứ-gì-đó *-cũ*"`** / **`"thứ-gì-đó-cũ"`**, **`"Yêu-thương-cũ, dịu-dàng-cũ"`** (`Ex-love, ex-tenderness`), và **`"*cái-thứ-cũ*"`** (`*ex-thing*`). Tuyệt đối **không** trộn lẫn `"bà vợ cũ"` với tiền tố Hán-Việt `"cựu-gì-đó"` gây đứt mạch liên tưởng của người chơi!
2. **`"The Expression"` (Cảnh Chiếc Gương Phòng Tắm):**
   - Dịch nhất quán trong `vi_100` là **`"Biểu Cảm Ấy"`** (viết hoa chữ cái đầu để tạo tính biểu tượng ám ảnh; trong `vi_50` có thể dùng *Biểu Cảm Ấy (`The Expression`)* hoặc giữ sắc thái định danh). Ban đầu người chơi tưởng đó là nụ cười nhếch mép tán tỉnh rẻ tiền kiểu ngôi sao nhạc Disco thập niên 30, nhưng *Electrochemistry* và *Volition* dần bóc trần: đó là **cơn co cứng thần kinh cơ mặt của một nỗi đau thất tình kéo dài hàng năm trời** đến mức cơ mặt hóa đá không thể hạ xuống được nữa. Câu văn tại chiếc gương phải vừa buồn cười lố bịch vừa nhói tim!
3. **`"Bartender"` vs `"Cafeteria Manager"` (Garte):**
   - Harry liên tục gọi Garte là *bartender* (`tay pha chế` / `chủ quán rượu`), và Garte phát điên đính chính mình là *cafeteria manager* (`quản lý căng tin` / `quản lý nhà ăn` của chuỗi khách sạn). Phải giữ nguyên cặp đối lập **`nhân viên pha chế` <-> `quản lý căng tin`** xuyên suốt mọi cuộc hội thoại để trò đùa lặp lại (running gag) ở Ngày 2–3 phát huy tối đa hiệu quả hài hước!
4. **`"Disco"` — Hai tầng nghĩa Latinh & Văn hóa:**
   - Vừa là dòng nhạc sàn lấp lánh đã lỗi thời mà Harry bấu víu để không già đi, vừa mang nghĩa gốc tiếng Latinh mà Klaasje / Encyclopedia nhắc tới: ***"Disco" = "Tôi học hỏi"*** (*"Disco Inferno" = "Tôi học hỏi qua ngọn lửa địa ngục"*). Khi nhân vật dùng *"Very disco"* như tính từ khen ngợi, dịch tự nhiên là **`"Rất chất disco"`** / **`"Quá đỗi disco"`** (tuyệt đối không dịch thành *"rất vũ trường"*!).
5. **Nhân cách hóa Revachol (`"She"` / `La Revacholière`):**
   - Trong các đoạn văn của *Shivers* và *Inland Empire*, thành phố Revachol được gọi bằng đại từ giống cái *she/her*. Trong tiếng Việt, hãy dịch tinh tế là **`Nàng`** (khi đặt ở cao trào thi ca siêu nhiên) hoặc **`thành phố này` / `người mẹ già thương tích`** tùy độ cao trào của câu, tránh dùng chữ *"cô ấy"* tầm thường làm tụt chất sử thi.

---

## 7. QUY TẮC KỸ THUẬT BẮT BUỘC (TECHNICAL QA RULES)

Mọi dòng bản dịch (`vi_50` và `vi_100`) sẽ đi qua bộ kiểm định tự động của `@qa-packager`. Sai phạm bất kỳ quy tắc nào dưới đây sẽ bị trả về sửa ngay lập tức:

1. **Chuẩn hóa Unicode dựng sẵn (`NFC`):** 100% chuỗi tiếng Việt phải ở chuẩn **UTF-8 NFC** (không bao giờ dùng tổ hợp dấu rời NFD gây vỡ dấu trên TextMeshPro SDF).
2. **Bảo toàn 100% thẻ định dạng HTML / TextMeshPro, Dấu Sao In Nghiêng & Ký tự điều khiển:**
   - Giữ nguyên số lượng và cấu trúc đóng/mở của: `<i>...</i>`, `<b>...</b>`, `<color=#XXXXXX>...</color>`, `<size=...>...</size>`, `\n`, `\r\n`.
   - **Dấu sao đơn in nghiêng của GeneralLockit (`*từ nhấn mạnh*`):** Trong Tủ Tư Tưởng, Nhiệm vụ và Mẹo màn hình chờ, ZA/UM dùng cặp dấu sao `*...*` (ví dụ `*race empyreon*`, `*la responsabilité*`) để hệ thống UI tự chuyển thành chữ in nghiêng lúc chạy game — **BẮT BUỘC giữ nguyên cặp dấu `*...*` bao quanh cụm từ tiếng Việt tương ứng!**
   - Giữ nguyên tuyệt đối các biến định dạng C# / I2.Loc / PixelCrushers Lua: `{0}`, `{1}`, `{[0]}`, `[var=...]`, `[lua(...)]`, `—` / `--` (dấu gạch ngang ngắt nhịp suy nghĩ đặc trưng của ZA/UM).
3. **Dấu câu chuẩn biên tập văn chương Việt Nam & Cấm gạch nối thán từ kiểu tiếng Anh (§7.3):**
   - Không có khoảng trắng thừa trước dấu chấm, dấu phẩy, dấu chấm hỏi, dấu chấm cảm (`!`, `?`, `.`, `,`).
   - Dấu ba chấm lửng (`...` hoặc `…`) giữ nhất quán theo câu gốc tiếng Anh để không làm lệch nhịp ngừng giọng lồng tiếng (*The Final Cut full voiceover timing*).
   - **CẤM đặt dấu chấm, dấu phẩy kiểu Mỹ nằm trong dấu nháy đơn đóng (`.'` / `,'` — §7.3):** Trong biên tập văn chương Việt Nam và Pháp-Anh logic, mọi dấu phẩy và dấu chấm kết câu không thuộc bản thân cụm trích dẫn bắt buộc đặt **bên ngoài** dấu nháy đơn đóng (**`'.`** / **`',`**, ví dụ: `'Megatherion'.`, `'Nhà Thờ Nhỏ Nhất Ở Saint-Saëns', đúng không?`; chỉ giữ dấu chấm viết tắt tên riêng như `'C.S.'` hoặc dấu lược niên đại `'51`).
   - **CẤM bê nguyên gạch nối lặp từ thán từ / khẩu ngữ tiếng Anh (`No-no`, `Yeah-yeah`, `Wait-wait`, `Good-good`, `Hi-hi`):** Trong văn nói và văn xuôi tiếng Việt, tuyệt đối KHÔNG viết `Không-không`, `Ừ-ừ`, `Ờ-ờ`, `Được-được`, `Thôi-thôi`, `Khoan-khoan`, `Chờ-chờ`, `Nào-nào`, `Vâng-vâng`, `Phải-phải`, `Rồi-rồi`, `Tốt-tốt` — bắt buộc tách bằng dấu phẩy tự nhiên (`Không, không`, `Ừ, ừ`, `Khoan, khoan đã`, `Tốt, tốt lắm...`). Chỉ giữ dấu gạch nối cho: (a) danh ngữ/tính ngữ ghép biểu tượng cố ý của ZA/UM (*`kẻ-từng-là-gì-đó`*, *`Thị Trấn Ai-Mà-Quan-Tâm-Mẹ-Gì`*, *`không-tồn-tại`*, *`*cảnh-sát*`*), (b) từ vay mượn chuẩn (*`cà vạt`*, *`ghi lê`*, *`kêpi`*, *`com lê`*, *`vali`*, *`pít tông`*, *`vô lăng`*, *`cabin`*, *`xi-rô`*, *`tua vít`*, *`cassette`*, *`container`*, *`căng tin`*, *`logic`*, *`micro`*, *`nilon`*, *`bê tông`*, *`mô típ`*, *`kilômét`*, *`centimét`*, *`milimét`*, *`kilôgam`*, *`socola`*, *`xi lanh`*, *`rơ-le`*, *`axit`*, *`cocain`*, *`amphetamin`*, *`morphin`*, *`nicotin`*, *`hormone`*, *`magie`*, *`áp phích`*, *`xà lim`*, *`radio`*, *`sofa`*, *`guitar`*, *`cocktail`*, *`pê đê`* — cấm viết thiếu gạch nối hoặc sai biến thể `cà vạt`, `gi-lê`/`ghi lê`, `vali`/`va li`, `bê tông`, `mô típ`, `kilômét`/`ki lô mét`, `xăng ti mét`/`xen-ti-mét`/`centimet`, `milimét`/`mi li mét`, `sô cô la`, `xi lanh`, `ca bin`, `rơ le`, `a xít`/`axit`, `morphin`, `magiê`, `nilon`, `áp phích`, `xà lim`, `sofa`, `mùi soa`, `bê đê`), (c) từ tượng thanh / tiếng ngân nga / nhại tiếng trẻ con (*`tách-tách`*, *`keng-keng`*, *`ừm-ừm-ừm`*, *`vẹt mào bùm-bùm`*, *`xe đau-đau`*, *`tàu hỏa tu-tu`*, *`đâu-u-u`*, *`tươi-i-i`*), và (d) nói lắp âm đầu thật sự (*`Nh-nh-nhưng`*, *`ch-ch-chắc`*, *`Đ-Đ-ĐIÊN`*).
   - **CẤM kéo dài nguyên âm chồng dấu trên TextMeshPro SDF (`0` ký tự nguyên âm có dấu lặp liên tiếp `([àáảãạ...])\1+` — §7.3):** Trong Unity TextMeshPro SDF, việc lặp liên tiếp nguyên âm mang dấu thanh hoặc dấu mũ/móc (*`Dừừừừừng`*, *`thếếếếế`*, *`LÀÀÀM`*, *`KHÔÔÔNG`*, *`Đượơơơc`*, *`tiếêêếp`*) gây dính chồng răng cưa dấu phía trên đường cơ sở và rất sượng mắt trong tiếng Việt. Khi cần kéo dài tiếng hét, tiếng hát hoặc tiếng thở dài theo diễn xuất lồng tiếng, **BẮT BUỘC** chọn một trong ba cách chuẩn mỹ thuật chữ Việt: (1) kéo dài phụ âm vang / bán nguyên âm không dấu ở cuối âm tiết đóng (*`LÀMMM`*, *`KHÔNGGG`*, *`Thành cônggg`*, *`Đúnggg rồi`*, *`Được thôiii`*, *`Dừng lạiiii`*, *`Bùmmm`*, *`Éccc`*, *`*RÈTTT*`*), (2) ở âm tiết mở chỉ đặt dấu thanh **một lần duy nhất** trên chữ cái đầu rồi nối nguyên âm gốc không dấu (*`Vàaaa`*, *`Àaaa`*, *`Ồooo`*, *`Khòoo...`*, *`ÁAAAA`*), hoặc (3) tách nhịp ngân bằng dấu gạch nối (*`MÃNH THÚ-U-U!`*, *`đâu-u-u...`*, *`Ừ-ư...`*). Tuyệt đối không chèn nguyên âm không dấu chen ngang trước phụ âm cuối kiểu *`Cháaaan`* hay *`Khôoooông`*.
4. **Không sót tiếng Anh ngoài danh mục cho phép:**
   - Ở `vi_100`: Tuyệt đối không để lọt từ tiếng Anh thông thường chưa dịch (trừ tên riêng nhân vật/địa danh gốc Pháp-Revachol, từ vay mượn cố ý như *disco, bratan, monsieur, lieutenant* khi nhân vật chêm tiếng Pháp).
   - Ở `vi_50`: Chỉ giữ tiếng Anh đúng cho các danh mục quy định tại Mục 2.1, toàn bộ động từ, tính từ, liên từ và cấu trúc câu phải là tiếng Việt văn chương hoàn chỉnh.

---

## 8. GIAO THỨC CỬA SỔ TRƯỢT THÍCH ỨNG CHỐNG ẢO GIÁC NGÔN NGỮ (`20/10 -> 10/5 -> 5/2`)

Để đảm bảo các mô hình dịch thuật (`@trans-neon-1`, `@trans-neon-2`, `@trans-neon-3`) **KHÔNG BAO GIỜ rơi vào trạng thái quá tải ngữ cảnh (context saturation), trôi giọng văn, dịch sót thẻ hoặc loạn ngôn ngữ (hallucination)** khi đối mặt với những trường đoạn triết học dày đặc của *Disco Elysium*, toàn bộ quy trình dịch bắt buộc vận hành theo **Giao thức Cửa sổ Trượt 3 Cấp Độ**:

```
[Mặc định: 20_10]  ──(Tăng mật độ ẩn dụ / chính trị / pháp y)──►  [Mật độ cao: 10_5]
                                                                        │
      ◄──(Hết đoạn siêu khó, trở lại nhịp thường)───────────────────────┴──(Đỉnh cao thi ca / chơi chữ / Tủ Tư Tưởng / Shivers / Cuno)──► [Cực hạn: 5_2]
```

### 8.1. Ba chế độ cửa sổ (`adaptive_mode`)

1. **Chế độ Mặc định — `20_10` (`20 dòng dịch / giữ 10 dòng ngữ cảnh trước đó`):**
   - *Áp dụng cho:* Giao diện menu chuẩn, hướng dẫn cơ bản, mô tả vật phẩm thông thường, hội thoại hỏi đáp thông tin mạch lạc.
   - *Cơ chế:* Mỗi bước xử lý tối đa **20 dòng**, truyền kèm chính xác **10 dòng song ngữ vừa dịch liền trước** làm mỏ neo giữ mạch xưng hô và thuật ngữ.
2. **Chế độ Mật độ cao — `10_5` (`10 dòng dịch / giữ 5 dòng ngữ cảnh trước đó`):**
   - *Áp dụng cho:* Mô tả chi tiết 24 Kỹ năng, các đoạn khám nghiệm tử thi phức tạp với Kim, tranh luận ý thức hệ chính trị (Measurehead, Joyce, Evrart), đối thoại tâm lý nhiều ẩn ý (Klaasje, Lena, Garte).
   - *Cơ chế:* Hạ kích thước lô xuống **10 dòng**, giữ **5 dòng ngữ cảnh liền trước** để tập trung tối đa vào nhịp văn và sắc thái tâm lý.
3. **Chế độ Tinh hoa Cực hạn — `5_2` (`5 dòng dịch / giữ 2 dòng ngữ cảnh trước đó`):**
   - *Áp dụng cho:* **Toàn bộ bài luận Vấn đề/Lời giải của Tủ Tư Tưởng (`Thought Cabinet`)**, cảnh mở đầu **Não Bò Sát Cổ Đại & Hệ Viền**, cảnh **Chiếc Gương Phòng Tắm**, các trường đoạn thơ văn xuôi của **`Shivers` (`Rùng Mình`)** và **`Inland Empire` (`Đế Chế Nội Tâm`)**, tiếng lóng điên cuồng của **Cuno & Cunoesse**, và mọi câu thoại có chơi chữ đa tầng!
   - *Cơ chế:* Chỉ dịch **5 dòng mỗi nhịp**, giữ **2 dòng liền trước**. Toàn bộ năng lực suy luận ngôn ngữ được dồn vào gọt giũa từng chữ một, đính kèm giải thích chơi chữ vào trường `wordplay_note` / `translator_note_for_excel` để phục vụ Sổ tay Excel cho người chơi!

### 8.2. Quyền chủ động hạ cấp cửa sổ (Translator Self-Throttle) & Lưu Checkpoint Nguyên tử
- Ngay cả khi Hồ sơ Ngữ cảnh đánh dấu một lô là `20_10` hoặc `10_5`, nếu dịch giả phát hiện câu văn bắt đầu xoắn bện nhiều tầng ẩn dụ triết học, dịch giả **BẮT BUỘC tự động hạ cấp ngay xuống `10_5` hoặc `5_2`** ngay giữa lô.
- Sau mỗi cửa sổ hoàn tất, phải ghi ngay **Checkpoint nguyên tử (`.jsonl` append/flush)** chứa đầy đủ cả `vi_100`, `vi_50` và ghi chú phân tích văn chương, đảm bảo không mất dữ liệu và giữ chất lượng đồng đều từ dòng đầu tiên đến dòng cuối cùng.


---

## 9. QUY CHUẨN HIỆU ĐÍNH 7 TRỤC NGỮ CẢNH, CHỐNG TỰ KIỂM DUYỆT & ĐỐI CHIẾU HỌC THUẬT (`v3.5`)

1. **Kiến trúc Điều phối Ong Vua – Ong Lính:**
   - Duy nhất **1 Ong Vua (`coordinator` — `Gemini 4 Carbon High`)** nắm toàn cục đồ thị `dialogue_graph.sqlite` & thư mục gốc `d:\Disco Elysium` (chỉ đọc 100%) để gỡ các nút thắt chơi chữ và đường nối liên hội thoại; **100% Ong Lính thực thi đều chạy trên `Gemini 4 Neon Extra High`**.
2. **Kiểm chứng 7 Trục Ngữ Cảnh Bắt Buộc trước khi dịch/sửa bất kỳ dòng thoại nào:**
   - **(1) Ai nói với ai:** Tra bảng `entries` + `links` trong `dialogue_graph.sqlite` (cẩn trọng khi NPC quay sang nói với Kim, Elizabeth, René hay phát thanh trên radio thay vì nói với Harry).
   - **(2) Địa điểm & Cảnh:** Quán trọ Whirling, sân sau tử thi, cầu cảng đình công, hiệu sách, khu thương mại yểu mệnh, làng chài hay nhà thờ gỗ.
   - **(3) Thời điểm & Trạng thái Cốt truyện:** Đọc biểu thức `conditions_string` / `Variable[...]` (trước hay sau khi biết tên thật, trước hay sau khám nghiệm tử thi, trước hay sau Tòa Án Lính Đánh Thuê).
   - **(4) Không khí & Ngữ điệu:** Phân biệt rạch ròi lúc nghiêm nghị phá án, lúc bi hài lố bịch và lúc trữ tình siêu thực.
   - **(5) Phân loại Giới tính, Tuổi tác & Xưng hô:** Đối chiếu khóa đại từ trong `Terminology_Glossary_VI.json` (`v3.6.0`).
   - **(6) Nghề nghiệp & Tầng lớp Xã hội:** Công nhân bốc vác, tài xế xe tải, cảnh sát RCM, nhà đàm phán tập đoàn, bác sĩ pháp y, trẻ bụi đời hay học giả cánh tả phải có vốn từ đúng nghề nghiệp.
   - **(7) Khẩu ngữ Đời thường vs 24 Kỹ năng Nội tâm Gào thét trong Sọ:** Không bao giờ để lời gào thét nội tâm (`Half Light`, `Pain Threshold`, `Electrochemistry`, `Authority`) trôi về giọng văn xuôi trung tính đều đều; đồng thời cấm tiệt tiếng lóng Gen-Z thập niên 2020 (*xịn sò, vãi chưởng, ổn áp, đỉnh của chóp*) và cấm dùng *Chúa* Ki-tô giáo trong thế giới vô thần/Đấng Vô Nhiễm Elysium (dùng *Trời / Lạy Trời / Đấng Chủ Tể*).
3. **Nguyên tắc KHÔNG TỰ KIỂM DUYỆT / KHÔNG LÀM MỀM NGỮ ĐIỆU (Zero Self-Censorship):**
   - *Disco Elysium* là tác phẩm nghệ thuật đã được kiểm duyệt và phát hành chính thức trên Steam/GOG. **TUYỆT ĐỐI KHÔNG** làm mềm, né tránh hay giảm nhẹ ngữ điệu ở các phân đoạn về: ý tưởng/hành vi tự sát, nghiện ma túy/rượu cồn, chủ nghĩa phát xít/phân biệt chủng tộc, bạo lực tình dục (như tâm sự của Klaasje với Volition), giải phẫu tử thi pháp y hay chửi thề thô tục (*fuck / motherfucker / shit / cunt / faggot* — đặc biệt phân biệt rõ `fucking` nhấn mạnh khen ngợi so với `fucking` chửi rủa, không dịch vơ đũa cả nắm thành *"chết tiệt"*).
4. **10 Nguồn Tham Chiếu Học Thuật, Y Khoa Pháp Y & Từ Điển Lóng Được Phê Duyệt:**
   - Tra cứu chéo có kiểm soát tần suất (tuyệt đối không spam gây chặn máy chủ; nếu gặp chặn truy cập phải báo ngay trên kênh chat, không tự ý bỏ qua):
     `discoelysium.fandom.com`, `discoelysium.wiki.gg`, `greensdictofslang.com`, `urbandictionary.com`, `etymonline.com`, `msdmanuals.com/vi`, `forensicsciencesimplified.org`, `nij.ojp.gov`, `dictionary.apa.org`, `icd.who.int`.


---

## 10. CẨM NANG CẠM BẪY NGỮ NGHĨA, ĐẢO CỰC PHỦ ĐỊNH & ĐỐI THOẠI ĐA TẦNG (`v3.5.8`)

Tổng kết từ hơn **22.000+ bản vá hiệu đính chuyên sâu** trên toàn bộ `52.448` khóa ngôn ngữ (đạt chuẩn `0` lỗi / `0` cảnh báo kỹ thuật trên toàn bộ 6 phân vùng), mọi AI cuốn chiếu ở các giai đoạn tiếp theo **BẮT BUỘC** ghi nhớ 9 quy tắc chống cạm bẫy kinh điển sau:

1. **Cạm bẫy ngược nghĩa 180° với `"I doubt [X]"`:**
   - Tiếng Anh `"I doubt he did it"` = *"Tôi **không tin** hắn làm chuyện đó"* / *"Tôi **e là** hắn chẳng làm nổi đâu"*.
   - **TUYỆT ĐỐI CẤM** dịch máy móc thành *"Tôi ngờ rằng..."* hay *"Tôi nghi ngờ rằng..."* (vì trong tiếng Việt *"ngờ rằng"* lại mang nghĩa khẳng định *"tôi đoán là CÓ"*!).
2. **Cạm bẫy thành ngữ `"to be *down* with [X]"` vs `"Down with [X]!"`:**
   - Khi đi sau động từ *to be* (`"I'm down with it"`, `"he's *down* with the strike"`): nghĩa là **nhập cuộc, tán thành, ủng hộ, chơi luôn** — **CẤM** dịch ngược 180° thành *"đả đảo / dẹp bỏ"*.
3. **Cạm bẫy từ đa nghĩa `"betray"` (`tố cáo / để lộ` vs `phản bội`):**
   - Khi chủ ngữ là cơ thể, nét mặt, giọng nói, sự im lặng (`"YOUR BODY BETRAYS YOUR DEGENERACY"`, `"YOUR SILENCE BETRAYS YOUR INFERIORITY"`, `"his voice betrays no emotion"`): nghĩa chuẩn văn chương là **`tố cáo / để lộ / phơi bày`**, tuyệt đối không dịch máy móc thành *"phản bội"*.
4. **Cạm bẫy câu trả lời ngắn (`"Yes." / "No." / "Yeah." / "Nope."`) sau câu hỏi phủ định:**
   - Bắt buộc đọc nút cha (`prev_nodes`) trong `dialogue_graph.sqlite`! Ví dụ Kim hỏi *"Chẳng lẽ anh chưa được phổ biến vụ án sao?"* (`"...did you not get a briefing?"`), nếu câu sau nối vào *"Vậy anh nên hỏi tôi ngay khi rảnh"*, thì `"Uhm, yeah."` phải dịch là **`"Ừm, đúng vậy."`** (xác nhận là *chưa*), tuyệt đối không dịch thành *"Ừm, có chứ."*!
   - Tương tự, khi `"Yes?"` hoặc `"And?"` đứng giữa mạch kể chuyện của người đối diện, nghĩa là **`"Thế rồi sao?" / "Rồi sao nữa?"`**, không dịch cụt lủn thành *"Phải?"* hay *"Và?"*.
5. **Quy tắc tách đại từ khi 24 Kỹ năng Nội tâm cãi nhau trực tiếp (`Compromised Skills Cross-Talk`):**
   - Trong các cảnh thẩm vấn Klaasje (`cid=675`, `cid=688`) hoặc vòng lặp *"Ông Evrart đang giúp tôi tìm súng"* (`cid=635`), khi Ý Chí (`Volition`) hay Đồng Cảm (`Empathy`) quay sang nói **trực tiếp với một Kỹ năng khác** (`Drama`, `Endurance`, `Electrochemistry`, `Interfacing`), các Kỹ năng gọi nhau là **`cậu / các cậu`** để **không bao giờ trùng lặp với đại từ `anh` dành cho Harry**! Từ khóa `*compromised*` khóa cứng là **`*bị thao túng*`**.
6. **Quy tắc chống va chạm ngôi thứ ba (`Anh ấy / Anh ta`) với Trung úy Kim Kitsuragi:**
   - Vì văn dẫn chuyện Noir gọi Harry là **`anh`**, mọi câu dẫn chuyện bên ngoài ngoặc kép mô tả hành động của Kim Kitsuragi (sau màn tự giới thiệu ở `cid=12`) **BẮT BUỘC** dùng **`Trung úy`**, **`Kim`** hoặc đại từ phản thân **`mình`** — **TUYỆT ĐỐI CẤM** dùng cụm từ dịch lợn cợn *`"vị trung úy"` / `"viên trung úy"`*, và cấm dùng trống không *`"anh"` / `"anh ấy"`* gây nhầm sang Harry hoặc nạn nhân! Trước khi Kim tự giới thiệu chức danh ở `cid=12`, dùng **`người đàn ông đeo kính` / `người đàn ông ấy`**.
7. **Quy tắc nhánh hội thoại đa đường dẫn (`Dual-Path Solo vs Duo DAG Nodes`):**
   - Trước khi dùng đại từ số nhiều (`"Các anh"`, `"Hai người"`) hoặc nhắc tới Kim ở một nút hội thoại gộp (convergent hub), phải kiểm tra `links` và `conditions_string` trong SQLite xem nút đó có thể đi tới khi Harry đi một mình (`wokim` / không có Kim) hay không. Nếu dùng chung cho cả hai nhánh, ưu tiên cấu trúc câu tự nhiên trung tính không làm gãy mạch nhánh đi lẻ.
8. **Giữ nguyên các câu nhiễu sóng ngoại ngữ cố ý (`keep_original: true`):**
   - Các đoạn nhiễu sóng tiếng Đức (tiếng Gottvald: `"Nein, Liebling!..."`, `"Marianne hat mir erzählt..."`) trên ăng ten Chiến hạm Archer, tiếng Pháp Sur-la-Clef nguyên bản (`"*Capitaine Arnoux -- le fléau des chevaux*!"`, `"'Après le gris, le monde encore'..."`) và danh pháp khoa học Latinh (`"*Cryobacter... katlensis*?"`) là dụng ý nghệ thuật của ZA/UM để người chơi trải nghiệm cảm giác xa lạ ngôn ngữ trước khi Kỹ năng dịch giải — bắt buộc giữ nguyên kèm cờ `keep_original: true`.
9. **Cấm tiết lộ sớm tên riêng nhân vật trước mốc tự giới thiệu (`Premature Character-Name Spoiler Prohibition` — §10.9):**
   - Trong *Disco Elysium*, người chơi khởi đầu trong trạng thái mất sạch trí nhớ và phải tự khám phá danh tính từng người qua cây hội thoại phân nhánh (`gates.manana_nameknown`, `jam.tommy_name_learnt`, `doomed.plais_name_known`, `plaza.annette_name_knowings`, `canal.roy_intro_done`, `c12:e42/e165` Kim tự giới thiệu, `c607:e227` Easy Leo xưng tên, `c548` Billie Méjean...).
   - **QUY TẮC BẤT DI BẤT DỊCH:** Khi câu gốc tiếng Anh (`en`) của NPC hoặc Kỹ năng chỉ viết đại từ / danh từ chung (*"He"*, *"She"*, *"The man"*, *"The woman"*, *"The shopkeep"*...) mà **KHÔNG chứa tên riêng của nhân vật**, dịch giả **TUYỆT ĐỐI CẤM** nhìn trường `actor` trong cơ sở dữ liệu rồi tự ý điền tên riêng (*Mañana*, *Tommy*, *Roy*, *Billie*, *Garte*, *Leo*...) vào câu dịch tiếng Việt nếu nút đó có thể đi tới trước khi nhân vật xưng tên (ngoại trừ `Kim` / `Trung úy` ở các hội thoại đã khóa sau `cid=12`, hoặc `Cuno` tự xưng ngôi thứ ba trong lời thoại trực tiếp sau khi đã chào màn)!

---

## 11. BẢNG KHÓA LIÊN NGỮ LIỆU TOÀN CỤC GIAI ĐOẠN 2–14 (`v3.6.0` CROSS-CORPUS LOCKS)

Sau khi hoàn tất kiểm toán chéo toàn bộ **52.420 bản ghi song bản** (Hội thoại, `Alternate1..4`, Tủ Tư Tưởng, Vật phẩm, Kỹ năng, Báo chí, Nhiệm vụ Nhật ký, Quả cầu suy nghĩ, Đường nối liên hội thoại 3 bước nhảy, Rà soát chống lộ sớm tên riêng nhân vật & Nút hội tụ đa cha trong `dialogue_graph.sqlite`), các thuật ngữ và đại từ dễ trượt dưới đây được **KHÓA CỨNG 100%** trên toàn dự án:

1. **Chính trị, Địa lý, Pháp luật, Quân hàm & Pháp y Elysium:**
   - **`Suzerainty` / `Suzerain`:** `vi_100` = **`Vương Quyền Tông Chủ`** / **`Đức Vương Tông Chủ`** (`Revachol the Suzerain` = **`Vương Quyền Tông Chủ Revachol`**); `vi_50` = **`Suzerainty`** / **`(bậc) Suzerain`** / **`Revachol the Suzerain`** (`0` *Đức Suzerain*, `0` *vị Suzerain*, `0` *Đức Vương Bảo Hộ* / *Vương Quyền Bảo Hộ* và `0` lặp song ngữ *Vương Quyền Suzerainty* ở `vi_50`).
   - **`Entropolism` (`cid=207, 637`) & `Econoclards` (`cid=362`):** `Entropolism` = **`Chủ Nghĩa Suy Tán`** / **`*chủ nghĩa suy tán*`** (`vi_100`, `0` *Chủ Nghĩa Hỗn Loạn Hóa*) & **`Entropolism`** / **`*entropolism*`** (`vi_50`); `Econoclards` = **`phái Kinh Tế Bốn Mắt`** (`vi_100`) & **`phái Econoclard`** (`vi_50`).
   - **`Moralist` / `Ultraliberal` vs `Moralism` / `Ultraliberalism` & `Infra-Materialism`:**
     - Khi nguyên bản tiếng Anh là danh từ chỉ người hoặc tính từ **`moralist(s)`** / **`ultraliberal(s)`**, `vi_50` = **`Moralist`** / **`Ultraliberal`** (`0` viết lệch thành *tín đồ Moralism* hay *người theo chủ nghĩa Moralism* / *theo chủ nghĩa Ultraliberalism*); `vi_100` = **`người theo Chủ Nghĩa Đạo Lý` (`tín đồ Đạo Lý`)** / **`người (theo Chủ Nghĩa) Tự Do Cực Đoan`**.
     - **`Infra-Materialism` (`cid=362, 365, 864` & `Items/book_nilsenism_introduction`):** `vi_100` = **`Chủ Nghĩa Duy Vật Hạ Tầng`** / **`duy vật hạ tầng`** (`0` đảo ngược thành *hạ tầng duy vật*); `vi_50` = viết hoa chuẩn Title-Case **`Infra-Materialism`** (`0` lowercase *`*infra-materialism*`*; tính từ địa danh `Perikarnassian` = **`Perikarnassis`**).
   - **`Revachol West` & `Revachol East`:** `vi_100` = **`Tây Revachol`** & **`Đông Revachol`**; `vi_50` = **`Revachol West`** & **`Revachol East`** (`0` *Tây/Đông Revachol* lọt sang `vi_50`).
   - **`Beachhead` (`cid=275, 637, 848`):** `vi_100` = **`Bãi Đầu Cầu`** / **`trận Bãi Đầu Cầu`** (`0` *Trận Đổ Bộ Đầu Cầu*); `vi_50` = **`Beachhead`** / **`trận Beachhead`**.
   - **`islet` (Đảo pháo đài biển đổ nát giữa Vịnh Martinaise — `cid=436, 652` & Nhiệm vụ):** Khóa cứng **`hòn tiểu đảo`** / **`tiểu đảo`** (`islets` = **`cụm tiểu đảo`** / **`những hòn tiểu đảo`**) ở **CẢ HAI BẢN** để khớp trực tiếp câu bắt bẻ chuyên môn của Visual Calculus (`c652:e210`) và Cuno (`c652:e486`; chỉ dùng *cù lao* cho `river islands` trên sông Esperance).
   - **`Jamrock Public Library` & `Central Jamrock Public Library` (`cid=548, 776, 1171` & `Items/library_card`):** `vi_100` = **`Thư Viện Công Cộng Jamrock`** & **`Thư Viện Công Cộng Trung Tâm Jamrock`** (viết hoa chuẩn); `vi_50` = **`Jamrock Public Library`** & **`Central Jamrock Public Library`** (`0` chèn thừa *thư viện* phía trước; lưu ý `c776:e649` là nam thủ thư trực tổng đài).
   - **`Coalition` / `Coalition Warship Archer` (`cid=368, 369, 371, 827, 1323`):** `vi_100` = **`Liên Minh`** / **`Chiến Hạm Khí Cầu Archer`**; `vi_50` = **`Coalition`** / **`Coalition Warship Archer`** (`0` lặp song ngữ *liên minh Coalition* ở `vi_50`).
   - **`Royal Carabineer` / `carabineer` (`cid=275, 383, 587, 848, 1088, 1090, 1091, 1217` & `Items/*_carabineer`):** Danh từ riêng: `vi_100` = **`Kỵ Binh Hoàng Gia`**, `vi_50` = **`Royal Carabineer(s)`**. Danh từ chung `the (old) carabineer` chỉ René: `vi_100` = **`lão kỵ binh (già)`**, `vi_50` = **`lão lính Carabineer (già)`** xuyên suốt 100% các cuộc hội thoại.
   - **`dishonourable` (Đối ngẫu Điểm Danh Dự `Honour` & René — `cid=14, 28, 1203, 1217`):** Khóa cứng **`trái với danh dự`** / **`*trái với danh dự*`** ở cả hai bản (`0` *`*vô danh dự*`* / *`*bất danh dự*`*).
   - **`Wayfarer Act` & `Emergency Act` (`Emergencies Act of Trade and Aliments`):** `vi_100` = **`Đạo Luật Lữ Hành`** & **`Đạo Luật Tình Trạng Khẩn Cấp`** (**`Đạo Luật Tình Trạng Khẩn Cấp về Thương Mại và Lương Thực`**); `vi_50` = **`Wayfarer Act`** & **`Emergency Act`** (**`Emergencies Act of Trade and Aliments`** — **TUYỆT ĐỐI CẤM** viết lặp thừa song ngữ *`"đạo luật ... Act"`* ở `vi_50`!).
   - **`Gossamer State` (`cid=448, 523` & `Thoughts/ultraliberal`):** `vi_100` = **`Nhà Nước Tơ Nhện`** (`0` *Nhà Nước Mạng Nhện* / *Nhà Nước Tơ Mỏng* / *Nhà Nước Mỏng Như Tơ*); `vi_50` = **`Gossamer State`**.
   - **`Slipstream SCA` (`cid=459, 460` & `tooltip2/5`):** `vi_100` = **`Công ty Cổ phần Slipstream`** (`0` *Công Ty Slipstream SCA*); `vi_50` = **`Slipstream SCA`**.
   - **`Precinct 41` / `Precinct 57`, `Station 41` / `Station 57` & `'the 41st'`:** `vi_100` = **`Đồn 41`** / **`Đồn 57`** (`'người Đồn 41'`); `vi_50` = **`Precinct 41`** / **`Precinct 57`** / **`Station 41`** / **`Station 57`** (`'người của Precinct 41'`; `0` *Đồn 41/57* lọt sang `vi_50`, `0` lặp song ngữ *đồn Station 41*).
   - **`Lieutenant-Yefreitor`, `Lieutenant Double-Yefreitor` & Cấm tuyệt đối từ đệm dịch máy `vị/viên`:** `vi_100` = **`Trung úy Hạ Sĩ Quan`** & **`Trung úy Hạ Sĩ Quan Kép`**; `vi_50` = **`Lieutenant-Yefreitor`** & **`Lieutenant Double-Yefreitor`**; đồng thời **CẤM TUYỆT ĐỐI (`0` trường hợp)** dùng từ đệm dịch máy **`vị` / `viên`** trước mọi chức danh và cấp bậc cảnh sát/quân đội (*cảnh sát, thám tử, sĩ quan, trung úy, đại úy, thiếu tá, đại tá...*).
   - **`Forensic Processing` / `Processing` (Đơn vị tiếp nhận tử thi & xét nghiệm RCM):** `vi_100` = **`Bộ phận Xử lý Pháp y`** (`0` *Bộ Phận Xử Lý* / *Phòng Xử Lý*); `vi_50` = **`Processing`** / **`bộ phận Processing`** (`0` *Bộ phận Xử lý Pháp y* lọt sang `vi_50`).
   - **`Hardie Boys` & `Débardeurs' Union`:** `vi_100` = **`Nhóm Anh Em Nhà Hardie`** (`0` *Hội Anh Em Hardie* / *Băng Hardie*) & **`Công Đoàn Bốc Xếp`**; `vi_50` = giữ thẳng **`Hardie Boys`** (`0` chèn thừa *nhóm Hardie Boys*; khi chỉ 1 thành viên dùng *thành viên / gã bên Hardie Boys*) & **`(nghiệp đoàn) Débardeurs' Union`** (`0` *công đoàn Débardeurs' Union*).
   - **`King Filippe III, the Squanderer`:** `vi_100` = **`Vua Filippe III Kẻ Phung Phí`**; `vi_50` = **`King Filippe III, the Squanderer`** (cấm dịch lộn tước vị thành *Hoàng đế* hay trượt sang *Kẻ Hoang Phí*).
   - **`Kingsman` (Nhiệm vụ Linh ảnh Phát xít / Bảo hoàng):** `vi_100` = **`người trung quân`**; `vi_50` = **`Kingsman`** (chỉ giữ *cận thần* khi Evrart dùng nghĩa bóng cá nhân *"be my kingsman"*).
   - **`The New` (Thập niên 30 hậu Cách mạng), `Greatest Meals From The New`, `Perikarnassis` & `Franconigerian`:**
     - **`The New`:** `vi_100` = **`Thời Đại Mới`** / **`Những Món Ngon Tuyệt Đỉnh Của Thời Đại Mới`** (`0` *Tân Thời* cho kỷ nguyên lịch sử *The New*); `vi_50` = **`The New`** / **`Greatest Meals From The New`** (`a *New* girl` = *cô nàng \*Thời Đại Mới\** ở `vi_100`, *cô nàng thời \*The New\** ở `vi_50`).
     - **`Perikarnassis` & `The Perikarnassian`:** Địa danh/tính từ văn hóa `Perikarnassian` = **`Perikarnassis`** ở cả hai bản (`0` *Perikarnassia*); danh hiệu Đấng Vô Nhiễm đầu tiên `The Perikarnassian` = **`Đấng Perikarnassis`** (`vi_100`) / **`The Perikarnassian`** (`vi_50`).
     - **`Franconigerian` vs `Franconegro`:** Tên riêng Đấng Vô Nhiễm thế kỷ thứ 5 giữ nguyên **`Franconegro`** ở cả hai bản; tính từ/danh từ phái sinh **`Franconigerian`** (kỵ binh, thế kỷ, Tòa Án Danh Dự, *Franconigerian hard-body*) khóa cứng `vi_100` = **`Franconiger`** (`0` *Franconigerian* / *Franconigeria* ở `vi_100`), `vi_50` = **`Franconigerian`** (`0` viết cụt *Franconiger* ở `vi_50`).
   - **`encephalopathy` (`acute encephalopathy` — `cid=636`) & Tôn giáo Thế giới Elysium:**
     - Khóa cứng y khoa **`encephalopathy`** = **`bệnh não`** (`acute encephalopathy` = **`bệnh não cấp tính`**, `0` *bệnh lý não*).
     - Khóa cứng phi Ki-tô giáo toàn ngữ liệu: `0` *thánh giá* (-> **`dấu chữ thập`**), `0` *Chúa / Thiên Chúa / Ki-tô / phúc âm* (-> **`Trời / Lạy Trời / Đấng Chủ Tể / Đấng Vô Nhiễm / chân lý / giáo lý`**).
   - **`heavy fuel oil` / `fuel oil` vs `mazut` (`cid=70, 354, 360, 718` & `Alternate1..2`):**
     - Mọi dòng gốc tiếng Anh viết **`heavy fuel oil`** / **`fuel oil`** (cả câu gốc lẫn `Alternate1..4`) khóa cứng là **`dầu nhiên liệu nặng`** / **`dầu nhiên liệu`** (`0` dịch đánh đồng sang *dầu mazut*); **CHỈ** dùng **`dầu mazut` / `mazut`** ở đúng 5 dòng mà nguyên bản tiếng Anh viết chữ cổ **`mazut`**, bảo toàn trọn vẹn câu bình phẩm từ nguyên của Drama tại `0x010000040000A933`!
   - **`Western Plain`, `Lord of the Western Plain` & `Boiadeiro` (`cid=207, 379, 605, 944, 1091, 1133` & `Thoughts/boiadeiro`):** `vi_100` = **`Đồng Bằng Phương Tây`**, **`Chủ Tể Đồng Bằng Phương Tây`** & **`Chàng Cao Bồi Boiadeiro`** (danh từ chung: *cao bồi boiadeiro*, giữ nguyên tiếng hô trực tiếp *`"Boiadeiro!"`* của Mañana); `vi_50` = **`Western Plain`**, **`Lord of the Western Plain`** & **`Boiadeiro`** / **`boiadeiro`**.
   - **`sequence killer`:** Khóa cứng **`kẻ sát nhân tuần tự`** ở cả hai bản để giữ trọn phép lạ hóa ngôn ngữ hình sự RCM của ZA/UM (thay cho *serial killer*).
   - **`Soldier of the Apocalypse`:** `vi_100` = **`Chiến Binh Khải Huyền`**; `vi_50` = **`Soldier of the Apocalypse`**.

2. **Âm nhạc, Nghệ thuật Đường phố, Vật phẩm, Đạo cụ Hiện trường & Cơ chế Giao diện:**
   - **Hệ sinh thái `Pinball` xuyên phòng (`cid=28, 459, 460, 654, 658, 661, 665, 814, 825, 1467` & `Items/jacket_mullen`):**
     - Danh từ chung: `vi_100` = **`máy bắn bi`** / **`bàn bắn bi`** / **`xưởng (sửa) máy bắn bi`** / **`tiệm máy bắn bi`** / **`trò bắn bi`** (hoặc **`bắn bi máy`** khi đứng độc lập ngoài hiện trường ở `cid=460`; `0` chữ *pinball* thường lọt sang `vi_100`); `vi_50` = **`máy pinball`** / **`xưởng (sửa) máy pinball`** / **`tiệm máy pinball`** / **`pinball`** (`0` lặp song ngữ *`"máy/tiệm bắn bi pinball"`*).
     - Danh từ riêng & Vật phẩm: **`Pinball Maker's Coat`** = **`Áo Khoác Thợ Làm Máy Bắn Bi`** (`vi_100`) / **`Pinball Maker's Coat`** (`vi_50`); **`East Delta Pinball (Arcade)`** = **`(Tiệm) Máy Bắn Bi Đông Châu Thổ`** (`vi_100`) / **`East Delta Pinball (Arcade)`** (`vi_50`); **`Royalist Pinball` / `Royal Pinball`** = **`Máy Bắn Bi Bảo Hoàng` / `Máy Bắn Bi Hoàng Gia`** (`vi_100`) / **`Royalist Pinball` / `Royal Pinball`** (`vi_50`); **`Cornelius Gurdi and the Mountain Goats` (`Gurdi's Goats`)** = **`Cornelius Gurdi Và Bầy Dê Núi` (`Bầy Dê Của Gurdi`)** (`vi_100`) / **`Cornelius Gurdi and the Mountain Goats` (`Gurdi's Goats`)** (`vi_50`); **`Pinball Murderer`** = **`Tên Sát Nhân Máy Bắn Bi`** (`vi_100`) / **`Pinball Murderer`** (`vi_50`).
     - Biệt danh cá nhân duy nhất giữ nguyên ở cả hai bản: **`Kim 'Pinball' Kitsuragi`** (chơi chữ nối vần với **`Kimball`**).
   - **`Chaincutters` (`Items/chaincutters`, `cid=10, 14, 71, 280, 562, 776`) & `Shot Put Ball` (`Items/shotput_ball`, `cid=383, 587, 1086`):**
     - **`Chaincutters`:** `vi_100` = **`Kìm Cộng Lực Cắt Xích`** / **`(cây) kìm cộng lực cắt xích`** (`0` sót tiếng Anh); `vi_50` = **`Chaincutters`** / **`cây Chaincutters`** (`0` dịch lố sang tiếng Việt ở `vi_50`; riêng danh từ chung `bolt cutters` ở `c631:e1409` = *kìm cộng lực*).
     - **`Shot Put Ball`:** `vi_100` = **`Quả Tạ Đẩy`** / **`quả tạ đẩy`**; `vi_50` = **`Shot Put Ball`** / **`quả Shot Put Ball`** (`0` dịch chệch thành *quả cầu sắt* ở lựa chọn đưa tạ `c1086:e14`).
   - **Bộ ba `Cockatoo` (`cid=433, 483, 942` & `Items/book_cockatoo`):**
     - **`Major Majestic cockatoo`:** `vi_100` = **`vẹt mào Thiếu Tá Uy Nghi`**; `vi_50` = **`vẹt mào Major Majestic`** (`0` *Thiếu Tá Uy Nghi* lọt sang `vi_50`).
     - **`bang-bang cockatoo`:** `vi_100` = **`vẹt mào bùm-bùm`**; `vi_50` = **`vẹt mào Bang-Bang`** (`0` *vẹt mào đoàng-đoàng*).
     - **`funeral cockatoo`:** **`vẹt mào tang lễ`** ở cả hai bản; tựa sách **`From A to Zrieek! A Guide To a Well-Behaved Cockatoo`** = **`Từ A đến Zéccc! Cẩm Nang Dạy Vẹt Mào Ngoan Ngoãn`** (`vi_100`, khử chồng dấu `Zéééc!` trên TMP SDF).
   - **`Lieutenant's Handkerchief` (`khăn mùi xoa`), `magie`, `nilon` & Chính tả lóng `pê đê` (§7.3):**
     - Mọi danh từ chung `handkerchief` / `kerchief` khóa cứng **`khăn mùi xoa`** (`0` *khăn mùi soa*); tên vật phẩm `Lieutenant's Handkerchief` = **`Khăn Mùi Xoa Của Trung Úy`** (`vi_100`) / **`Lieutenant's Handkerchief`** (`vi_50`).
     - Chuẩn hóa 100% từ vay mượn có gạch nối: **`magie`** ở `vi_100` (`Magnesium` ở `vi_50`; `0` *magiê*), **`nilon`** ở cả hai bản (`0` *nilon*), và **`pê đê`** có gạch nối (`0` *bê đê* / *bê-đê* / *pê đê*), giữ nguyên độ gắt không tự kiểm duyệt (như mạch nhại nguyên văn `*fucking whore*` = **`*con điếm mẹ kiếp*`** tại `c430:e26, e69, e123`).
   - **`Aerograffito` (`cid=718, 944` & `Conversation/0x0100005A0000EC56`):** `vi_100` = **`dòng không họa`** / **`bức không họa`** (`0` *graffito không ảnh*); `vi_50` = **`aerograffito`** (kèm lượng từ *dòng / bức*).
   - **`City of Rage` vs `Rage City` (`cid=1093, 1209, 1211`):** `vi_100` = **`Thành Phố Của Cơn Thịnh Nộ`** (`City of Rage`) & **`Thành Phố Cuồng Nộ`** (`Rage City`); `vi_50` = **`City of Rage`** & **`Rage City`**.
   - **`photon emissions` / `photons` / `photonic sensitivity` (`cid=9, 827, 839, 841`):** Khóa cứng tiếng Việt chuẩn xác ở **CẢ HAI BẢN**: **`phát xạ quang tử`** (`0` *phát tán quang tử*), **`hạt quang tử`**, **`mẫn cảm quang tử`** (`0` *bức xạ photon* / *hạt photon* làm gãy mạch liên kết `c841:e51 -> e126`).
   - **`MODIFIER` / `Modifiers` (`TOOLTIP_MODIFIERS`, `Tutorial Agent` `c14:e458`, `Tips/TIP_7`):** Khóa cứng **`HỆ SỐ TÁC ĐỘNG`** / **`Hệ số tác động`** ở cả hai bản (`0` *ĐIỂM HIỆU CHỈNH*).
   - **`Ostentatious Orchestrations` (`OO`), `Sad Small Church Band` & `Smallest Church in Saint-Saëns`:** `vi_100` = **`Hòa Tấu Phô Trương`** (`0` *Hòa Âm Phô Trương*), **`Ban Nhạc Nhà Thờ Nhỏ U Sầu`** & **`Nhà Thờ Nhỏ Nhất Ở Saint-Saëns`**; `vi_50` = **`Ostentatious Orchestrations`** (**`OO`**), **`Sad Small Church Band`** & **`Smallest Church in Saint-Saëns`**.
   - **`Spirit Bomb` (`cid=817` & `Items/spirit_bomb`):** `vi_100` = **`Bom Cồn Linh Hồn`** (chơi chữ kép *spirit* = rượu cồn y tế 98,7% + linh hồn chiếc Cà vạt Kinh Dị); `vi_50` = **`Spirit Bomb`**.
   - **`boombox` (Đài phát băng cối xách tay Stereo 8 / Harmon Wowshi):** `vi_100` = **`đài phát băng`** / **`đài phát băng xách tay`**; `vi_50` = **`boombox`** / **`đài boombox`** (`0` *máy boombox*). **TUYỆT ĐỐI CẤM** dịch sai niên đại công nghệ thành *đài cassette* (thế giới Elysium dùng băng từ cuộn cối *reel-to-reel*).
   - **`Doorgunner Megamix` (`The Great Doorgunner Megamix`):** `vi_100` = **`Bản Phối Xạ Thủ Cửa Khoang`** (`Bản Phối Xạ Thủ Cửa Khoang Vĩ Đại`); `vi_50` = **`Doorgunner Megamix`** (`The Great Doorgunner Megamix`).
   - **`Modus Mullen` (Chế độ Ghép ảnh, Easter Egg & Tooltip trang phục):** `vi_100` = **`Phong Cách Mullen`**; `vi_50` = **`Modus Mullen`** (dịch đúng gốc Latinh *modus*, cấm dịch máy móc thành *Chế Độ Mullen*).
   - **`Thought Orb` / `<ZONE> ORB` & Thẻ thoát hội thoại `(Conclude.)`:**
     - Mọi `orb` suy nghĩ lơ lửng trên màn hình khóa cứng là **`quả cầu suy nghĩ`** (tiêu đề cảnh `Conversation/*/Title` trong `vi_100`: **`QUẢ CẦU <KHU VỰC> / ...`**, `0` *hạt tư tưởng*).
     - Mọi thẻ đóng nhánh hội thoại **`(Conclude.)`** khóa cứng là **`(Kết thúc.)`** (`0` lỗi dịch nhầm sang *(Kết luận.)*!).
   - **`Revachol Ice City` & `Ice Bear Fridge`:** `vi_100` = **`Thành Phố Băng Giá Revachol`** & **`Tủ Lạnh Gấu Băng`**; `vi_50` = **`Revachol Ice City`** & **`Ice Bear Fridge`** (phân biệt chuẩn 100%: `fridge` / `refrigerator` = **`tủ lạnh`**, `0` *tủ đông*; chỉ giữ **`tủ đông`** khi nguyên bản tiếng Anh là `freezer` trong thư Sulisław).
   - **`Set of Tracks` (`cid=45`) & `Feld "Insular" Console` (`cid=745`):** Khóa chính xác theo thực tế hiện trường SQLite là **`Chuỗi Vết Bánh Xe`** (vết lốp xe cơ giới, không phải dấu giày) và **`Bàn Điều Khiển Feld "Insular"`** (`vi_100`) / **`Feld "Insular" Console`** (`vi_50` — dòng máy tính vô tuyến quân sự cách ly sóng *air-gapped*, không dịch chữ *Insular* thành *Hải Đảo*).

3. **Khóa Đại từ Nhân vật Phụ & Biệt danh bất biến:**
   - **`Measurehead`, `PAEDOMORPH` (`ẤU HÌNH`) & `Men of Wö` (`Giống Người Wö`):**
     - Giữ nguyên tên riêng **`Measurehead`** ở **CẢ HAI BẢN** `vi_100` và `vi_50` (`0` *Đo Sọ*).
     - Khái niệm nhân trắc sọ não Measurehead dùng để miệt thị Kim Kitsuragi (**`PAEDOMORPH`** / **`PAEDOMORPHIC`** tại `cid=381, 850`) khóa cứng ở **CẢ HAI BẢN** là **`ẤU HÌNH`** / **`MANG NÉT ẤU HÌNH`** (`0` sót tiếng Anh *PAEDOMORPH*, `0` trượt sang *ấu tính* để giữ cầu nối 1:1 giữa `cid=381` và nhánh đi lẻ `cid=850`).
     - Khái niệm cay cú phụ nữ của Endurance & Nhiệm vụ Phát xít: **`Men of Wö`** = **`Giống Người Wö`** (`vi_100`) / **`Men of Wö`** (`vi_50`); **`Wömen` (`Wö-Men`)** = **`Đàn Bà Xứ Wö`** (`vi_100`) / **`Wömen` (`Wö-Men`)** (`vi_50`).
   - **`Cryptozoologist` & `cryptid` (Morell & Lena):** `vi_100` = **`nhà động vật học ẩn tích`** & **`sinh vật ẩn tích`**; `vi_50` = **`Cryptozoologist`** & **`cryptid`**.
   - **`Bird's Nest Roy` (Chủ tiệm cầm đồ):** Ngôi thứ ba gọi **`anh ta`** (tuyệt đối không điền tên *Roy* khi câu gốc chỉ viết *He*), Roy gọi Harry là **`sĩ quan`** (`officer`), giữ chất giọng lơ đễnh phê thuốc an thần Pyrholidon.
   - **`Smoker on the Balcony` (Người Đàn Ông Hút Thuốc Ngoài Ban Công):** Ngôi thứ ba khóa cứng xuyên suốt cả `cid=445` lẫn `cid=892` là **`cậu ta`** (chàng trai trẻ ~21 tuổi; `0` *anh ấy*/*cậu ấy* trống không, `0` nhảy sang *anh ta* ở lời thoại Kim hay văn dẫn); danh xưng **`gendarme`** cậu ta gọi Harry khóa cứng **`anh hiến binh`** ở `vi_100` (`0` sót *gendarme* ở `vi_100`) và giữ nguyên **`gendarme`** ở `vi_50`.
   - **`Steban & Ulixes` (Nhóm Đọc Sách Sinh Viên Cộng Sản — `cid=362`):** Harry gọi **`cậu` / `hai cậu`**; Steban gọi Harry là **`anh` / `ngài hiến binh`** (`gendarme`), Ulixes gọi khinh khỉnh là **`gã/ngài sen đầm`**; nhánh Steban nhắc tới mẹ (`"My mums."` `c362:e519` <-> `"Why do you call her 'mums'?"` `c362:e1006`) khóa cứng từ âu yếm **`"Mẹ yêu của tôi."`** <-> **`'mẹ yêu'`**.
   - **Khóa Kiểm Toán Độc Lập Đầu Phần 11 (`v3.5.7` Cross-Layer & Loanword Locks):**
     - **`Filippian` (`Filippian Kings`), `Cocaine` (`Regnum Cocainum`) & `Container Yard`:** Ở `vi_100`, khóa cứng **`Triều Filippe` / `triều Filippe`** (`0` *Filippian*), **`cocain`** (`0` *cocaine*, giữ danh ngữ Latinh *Regnum Cocainum* / *Cocainum*) và **`BÃI CONTAINER` / `container`** (`0` *BÃI CONTAINER* / *Container*); ở `vi_50` giữ **`Filippian`**, **`cocaine`** và **`BÃI CONTAINER` / `container`**.
     - **Thực thi 100% Khóa Song Bản `Lazareth`, `Borscht`, `Peone`, `Boîte de nuit`, `Brötherhööd` & Gạch nối Vay mượn (§7.3):** Triệt tiêu toàn bộ biến thể trôi dạt cuối cùng trên cả tiêu đề cảnh, nhiệm vụ lẫn vật phẩm (`0` *bệnh xá lazareth* / *phòng pháp y lazareth* / *trạm xá*; `0` *súp củ dền borscht*; `0` *tay chân peone*; `0` *quán/hộp đêm boîte de nuit*; `brötherhööd` = *tình huynh đệ* ở `vi_100` / *tình brötherhööd* ở `vi_50`; `Egg Head` = **`Đầu Trứng`** xuyên suốt cả `Thoughts/arno_van_eyck`; `0` viết rời/thiếu gạch nối *bê tông*, *axit*, *centimet*, *micro* [khi chỉ *micro*]).
   - **Khóa Kiểm Toán Độc Lập Đầu Phần 12 (`v3.5.8` Cross-Layer Item/UI Parity, Dual-Edition Boundary & Pharmaceutical/Metric Loanword Locks):**
     - **Đồng bộ Xuyên tầng Vật phẩm / Tượng nhỏ / Sách / Tư tưởng <-> Hội thoại & Bản đồ Ghép ảnh:** Khóa 1:1 **`Lieutenant's Handkerchief` / `handkerchief`** (`Chiếc Khăn Mùi Xoa Của Trung Úy` / `khăn mùi xoa`, `0` *khăn tay*), **`Headless FALN Rider`** (`Kỵ Sĩ FALN Không Đầu`, `0` đảo trật tự *Kỵ Sĩ Không Đầu FALN*), **`Dried May Bells` / `May bells`** (`Hoa Chuông Tháng Năm Khô` ở `vi_100` / `Dried May Bells` & `'May bells'` ở `vi_50`, `0` *Hoa Linh Lan Khô*), **`The Man from Hjelmdall and the Devil Woman`** (`Chiến Binh Xứ Hjelmdall Và Ả Quỷ Nữ` / giữ `'Devil Woman'` ở `vi_50`), **`Pale Aged Vodka`** (`Vodka Ủ Cõi Bạc Màu` ở `vi_100` / `Pale Aged Vodka` ở `vi_50`), **`Guillaume Le Million`** (`Triệu Phú Guillaume` ở `vi_100` / `Guillaume Le Million` ở `vi_50`), và chuẩn hóa nhãn `Collage/MAP/*` (`Martinaise East/South/West`, `Lilienne's House`), `Pile of Eternite`, `The Return`, `THE SETTING SUN`, `Motor Carriage`, `Arcade Islands` ở `vi_50`.
     - **Khép kín Ranh giới Song Bản (`vi_50` vs `vi_100`) & Chuẩn hóa Gạch nối Y dược – Đo lường (§7.3):** Khóa sạch rò rỉ ngược ở `vi_50` cho **`container`** (`0` *container* ở `vi_50`), **`gendarme`** (`0` *hiến binh* ở `vi_50` khi nguyên bản là `gendarme`), **`cocaine`** (`0` *cocain* ở `vi_50`), **`morphine`** & **`hormone`**; đồng thời khóa sạch từ Anh còn sót & gạch nối âm tiết ở `vi_100`: **`radio`** / **`Thành Phố Radio`** / **`đài phát thanh đồ sát`** (`0` *radio* ở `vi_100`), **`amphetamin`**, **`nicotin`**, **`morphin`**, **`hormone`**, **`áp phích`**, **`xà lim`**, **`sofa`**, **`guitar`**, **`kilômét`**, **`milimét`**.
   - **Khóa Kiểm Toán Độc Lập Đầu Phần 13 (`v3.5.9` Cross-Layer Equipment/Weapon Parity, Logical Single-Quote Punctuation, §7.3 Loanword Hyphenation & Zero-Calque Locks):**
     - **Đồng bộ Xuyên tầng Vũ khí – Giáp Sứ – Trang phục – Công cụ (`Items/*/DisplayName` <-> `Dialogue Text/*`, `Alternate*/*` & `Conversation/*`):** Khóa chuẩn 1:1 cho **`Fairweather T-500`** (`Mũ Giáp Sứ` / `mũ giáp` [`0` *mũ trụ*], `Giáp Ngực Sứ` / `giáp ngực`, `Găng Giáp Sứ` / `găng giáp`, `Ủng Giáp Sứ` / `ủng giáp`; `SEAFORT ORB / chiếc Fairweather T-500 Helmet` ở `vi_50`), bộ 6 món **`FALN`** & **`FALN Sneakers on a Pedestal of Speakers`** ở `vi_50`, hệ vũ khí **`Villiers 9mm`** (`Villiers & La Salle`) / **`Belle-Magrave`** / **`Triangong 4-46`** (cỡ đạn dấu phẩy thập phân **`4,46`**) / **`Ister 50`** / **`Ister AR-FA7`** / **`Kiejl A9 Armistice`** (`Kiejl A9/90 "Đình Chiến"` ở `vi_100`) / **`Nachtwey A80`**, xe **`Coupris Kineema`** & **`Coupris 40`** (trật tự tiêu đề `<ZONE> ORB` chuẩn ở `vi_50`), **`Prybar`** (`Xà Beng Cạy Cửa` / `Prybar`, `0` *Crowbar* ở cốp xe Kineema `vi_50`), **`Chaincutters`** (`Kìm Cộng Lực Cắt Xích` / `Chaincutters`), **`Flashlight`** (`Đèn Pin Cảnh Sát` trong hộp thoại hướng dẫn trang bị & `0` rò rỉ *đèn pin* sang `vi_50`), **`Harmon Wowshi W02`** (`boombox`), **`Horrific Necktie`** (`Cà vạt Kinh Dị`) & bộ 4 trạng thái **`Ledger of Failure and Hatred`**.
     - **Chuẩn hóa 100% Gạch nối Từ vay mượn Pháp – Cơ khí (§7.3), Dấu nháy đơn Logic & Triệt tiêu khẩu ngữ dịch máy (`0` `quái gì` / `chết tiệt` / `vị+chức danh`):** Đồng bộ gạch nối toàn ngữ liệu cho **`cà vạt`** (`90` dòng, `0` *cà vạt*), **`ghi lê`** (`0` *gi-lê*), **`vali`** (`0` *vali*), **`centimét`** (`0` *xen-ti-mét*), **`cassette`**, **`pít tông`**, **`vô lăng`**, **`cabin`** và chính tả **`whisky`**; chuyển 100% dấu chấm/dấu phẩy kiểu Mỹ nằm trong nháy đơn đóng (`.'` / `,'`) ra ngoài nháy đơn (**`'.`** / **`',`**); đồng thời quét sạch hoàn toàn `0` dòng `quái gì` / `cái quái` (cả trong mô tả Kỹ năng `Interfacing`), `0` `vị cố vấn` / `các vị thủ tướng`, và chỉnh độc thoại thầm của Kim qua `Esprit de Corps` (`0x0100005100005CDF`) sang tự xưng nội tâm **`Mình`**.
   - **Khóa Kiểm Toán Độc Lập Đầu Phần 14 (`v3.6.0` Final Cross-Layer Journal/UI/Item Parity, Numeric Decimal Comma & Post-w128 Alternate Resync Locks):**
     - **Đồng bộ Xuyên tầng Nhiệm vụ Nhật ký (`Conversation/*`) <-> Hồ sơ Sĩ quan <-> Vật phẩm <-> Hội thoại:** Khóa 100% đại từ ngôi thứ ba của **`Smoker on the Balcony`** là **`cậu ta`** xuyên suốt toàn bộ 7 dòng mô tả cảnh & nhiệm vụ con (`Conversation/0x010000060001B5E7`, `0x0100000F0000BEC9/subtask_title_05`, `0x0100002B0002869B`, `0x010000570000F10E`, `0x0100005700016393`, `0x01000097000000AF`; `0` *anh ta*); đồng bộ 1:1 **`Halogen Watermark(s)`** = **`dấu chìm halogen` / `dấu chìm`** (`0` *hình chìm* ở `Conversation/0x01000092000036F0`, `0x010000060000D8CC`, `0x01000089000008C4`), **`Land's End`** = **`Mũi Tận Cùng`** (`vi_100`, `0` *Mũi Đất Tận Cùng*) / **`Land's End`** (`vi_50`), **`Terminal B`** = **`Bến B`** (`vi_100`, `15/15` dòng, `0` *Bến cảng B*) / **`Terminal B`** (`vi_50`), **`CONTAINERYARD / ...`** = **`BÃI CONTAINER / ...`** (`vi_100`) / **`BÃI CONTAINER / ...`** (`vi_50`, `16/16` dòng), **`Filippian`** = **`triều Filippe`** (`vi_100`) / **`triều Filippian`** (`vi_50`, kể cả trong `Thoughts/master_investigator/Description`), **`Flashlight`** trong `Items/flashlight/Description` `vi_50` = **`chiếc Flashlight cảnh sát`** (`0/30` rò rỉ *đèn pin* sang `vi_50`), và **`Ammonia`** trong `Conversation/0x01000031000067AB/subtask_title_01` `vi_50` = **`ống Ammonia`**.
     - **Chuẩn hóa Dấu phẩy Thập phân Tiền tệ (`3,10` / `3,20` / `3,30 reál`), Dấu chấm Phân cách Hàng nghìn (`99.999.999,9`), Giờ 24h (`21:00` / `09:00`), Khử `0` `vị giáo sư` & Hậu đồng bộ `Alternate1` sau `w124..w128`:** Chuyển toàn bộ 9 dòng giá cầm cố chiếc `Ghim Cài Kỷ Niệm` của bà Lena sang dấu phẩy thập phân chuẩn Việt Nam (**`3,10`**, **`3,20`**, **`3,30`**), đồng bộ `Precinct 99.999.999,9?` ở `vi_50` (`0x010000640000CAD7`), chuẩn hóa ký hiệu giờ **`21:00`** / **`09:00 đến 18:00`** trong lời nhắc hệ thống & thẻ thư viện, triệt tiêu `0` *vị giáo sư* (`0x0100000200005986`, `0x01000029000005BF`), và đồng bộ `Alternate1/0x0100004C00005347` & `Alternate1/0x01000082000135AD` khớp 100% với bản vá gốc `w125..w126`.
   - **Khóa Kiểm Thử Thực Tế (`v3.6.1` Playtest UI Pronoun, Plain Modern Vietnamese & Typography Polish):**
     - **Tách rạch ròi Xưng hô Hệ thống (`bạn`) vs Nhập vai (`anh`):** Chuyển `100%` giao diện thuần hệ thống nói với người chơi (`Abilities/ABILIY_DESC_*`, 4 Thuộc tính `short_description`, 24 Kỹ năng `short_description` + `LongDescription`, `INVENTORY_*`, `EFFECT_MOUTH_SLOT`, `Collage/HIDDEN/MORALIST`) sang đại từ **`bạn`** (bảo toàn cụm từ ghép *anh em*, *quyền anh* và giữ nguyên **`anh`** trong Nhật ký nhiệm vụ, Vật phẩm, Tủ Tư Tưởng và toàn bộ hội thoại).
     - **Hạn chế rậm Hán Việt cổ trên toàn ngữ liệu (`Plain Modern Vietnamese First`):** Quét sạch `100%` (`0` trường hợp sót) từ **`thiên hạ` / `bàn dân thiên hạ`** (thay bằng *mọi người / người ta / đám đông / công chúng / cả thế giới* đúng ngữ cảnh) và thanh lọc hàng loạt từ Hán Việt cổ nặng nề (*nhân thế, trần thế, phàm trần, vạn vật, người đời, mỹ nhân, đại họa, thống khổ, hào hoa, khí phách, thế gian, đấng nam nhi, phàm nhân, kinh thiên động địa, vô tiền khoáng hậu, long trời lở đất*...) trong mọi ngữ cảnh thường nhật — chỉ giữ lại đúng các câu nhại giọng cổ có chủ đích (`Drama` *thou/isth/sire*, *Vulgar knave*) và thành ngữ tự nhiên (*địa ngục trần gian*). Quy tắc này áp dụng bắt buộc cho toàn bộ ngữ liệu dịch mới & hiệu đính.

---

## 12. VĂN PHONG ĐỜI & SÕI — PHÂN TẦNG GIỌNG NHÂN VẬT (`v3.7` TIERED REGISTER)

Mục tiêu của chuẩn **`v3.7`** (áp dụng cho lớp hiệu đính hội thoại phi phá hủy `s5_emduc_colloquial_polish` trên `73.845` khóa `Dialogue Text` + `Alternate1..4` + `tooltip1..10`) là **kết hợp 100% độ chuẩn xác thế giới quan, thuật ngữ song bản và kỷ luật đại từ của chúng ta với nhịp nói đời thường, ngắn gọn, sắc bén (`~1,10–1,13×` độ dài tiếng Anh)** đã rút tỉa từ việc đối chiếu bản dịch thủ công.

### 12.1. Ma trận 4 Tầng Giọng Nhân Vật (Bắt Buộc Tuân Thủ)

| Tầng | Ký hiệu | Nhân vật / Giọng tiêu biểu | Định hướng sắc thái & nhịp nói | Giới hạn đỏ bất khả xâm phạm |
| :-: | :--- | :--- | :--- | :--- |
| **1** | `T1_STREET_RAW` | Cuno, Cunoesse, Titus & Hardie Boys, Horrific Necktie, Idiot Doom Spiral, The Deserter, Measurehead (khi khinh miệt/chửi thề), câu đáp cộc/bất cần của Harry | Đẩy mạnh khẩu ngữ đường phố, nhịp ngắn gọn, động từ mạnh sống động (*`"thế á?!"`*, *`"trông thảm vãi"`*, *`"làm gỏi bọn chúng"`*, *`"cười toe toét"`*, *`"đéo/đếch"`*, *`"Đéo-Ai-Thèm-Quan-Tâm"`*). | `0` `chết tiệt`, `0` `quái gì`/`cái quái`; giữ nguyên đại từ đã khóa (`mày/tao` của Cuno; `anh bạn`/`người anh em` của Cà vạt — cấm gọi `"bạn"`). |
| **2** | `T2_SPOKEN_EVERYDAY` | Garte, Evrart Claire, Jean Vicquemare, Klaasje, Mañana, Frittte Clerk, Tommy, Annette, Plaisance, Lilienne, Cindy, Gary, lời đáp đời thường của Harry | Nén gọn nhịp thoại về `~1,08–1,12×` EN; cắt sạch từ đệm sặc mùi dịch máy; dùng động từ đời thường giàu hình ảnh (*`"thở hắt ra một tiếng rõ to"`*, *`"cạo cái phần còn lại của anh dính trên vỉa hè"`*, *`"dùng cây thịt kebab xiên chết người đấy"`*). | Cấm Klaasje gọi Harry là `"ngài"`/`"cô"`; `0` `vị/viên + cấp bậc`; giữ chính xác ranh giới thuật ngữ `vi_50` vs `vi_100`. |
| **3** | `T3_LITERARY_MEASURED` | Kim Kitsuragi, Joyce Messier, Lena, Morell, René, Gaston, Soona, Steban/Ulixes, Logic, Encyclopedia, Rhetoric, Volition, Authority, Visual Calculus, Empathy, Esprit de Corps | Chỉ tinh gọn những câu còn dính cấu trúc tiếng Anh (*`"Sao bà không chia sẻ thông tin... đi."`* thay cho *`"Bà không thể chia sẻ thông tin... sao?"`*), giữ trọn khí chất điềm tĩnh, lịch lãm hoặc sắc bén học thuật. | Tuyệt đối không chợ búa hóa Kim, Joyce hay các Kỹ năng trí tuệ; giữ cứng Kim = **`Trung úy`** / **`Kim`** (`0` `"anh ta"`). |
| **4** | `T4_COSMIC_POETIC` | Ancient Reptilian Brain, Limbic System, Inland Empire, Shivers, Dolores Dei, Insulindian Phasmid | **Mặc định bảo toàn** chất văn chương, nhịp thơ và sức nặng triết học hiện có; chỉ sửa khi câu dịch thực sự bị cứng/dính vỏ câu Anh. | Giữ nguyên đại từ nội tâm (`ngươi` của Não Bò Sát/Hệ Viền, `anh` của Shivers/Inland Empire) và thế giới quan phi Ki-tô giáo. |

### 12.2. Bảng Mẫu Cắt Mỡ Dịch Máy -> Lên Chất Đời (Anti-Translationese)

1. **Bỏ vỏ câu hỏi máy móc `"Thế còn việc... thì sao?"` / `"Không thể... sao?"`:**
   - ❌ *"Thế còn việc chúng ta làm chuyện khác thì sao?"* -> ✅ *"Chúng ta làm việc khác được không?"*
   - ❌ *"Bà không thể chia sẻ thông tin... sao?"* -> ✅ *"Sao bà không chia sẻ thông tin... đi."*
2. **Bỏ trạng từ dịch máy `"... một cách [tính từ]"` & câu dài lê thê:**
   - ❌ *"Người đàn ông béo phì thở ra một hơi dài lớn tiếng."* -> ✅ *"Gã béo thở hắt ra một tiếng rõ to."*
   - ❌ *"Ồ, thế sao?!"* (Garte cáu kỉnh) -> ✅ *"Ồ, thế á?!"*
   - ❌ *"thật thảm hại hết sức"* (Cuno) -> ✅ *"trông thảm vãi"*
   - ❌ *"cho bọn chúng một trận ra trò"* (Cuno) -> ✅ *"làm gỏi bọn chúng"*
   - ❌ *"thu dọn phần còn lại của anh trên vỉa hè"* (Jean) -> ✅ *"cạo cái phần còn lại của anh dính trên vỉa hè"*
   - ❌ *"dùng que xiên thịt nướng đâm chết người"* (Evrart) -> ✅ *"dùng cây thịt kebab xiên chết người đấy"*
3. **Giữ đúng độ gắt nguyên tác & tiết tấu tự nhiên (không tự kiểm duyệt, không tô vẽ Hán Việt cổ):**
   - Trong câu nói trực tiếp của dân cảng, cảnh sát nóng tính hay chọn thoại ngổ ngáo của Harry, ưu tiên khẩu ngữ tiếng Việt sống động, gọn chữ, sắc nghĩa thay cho lời dịch kiểu kịch nói cổ điển.

### 12.3. Ranh Giới Đỏ Cấm Sao Chép Từ Bản Dịch Tham Chiếu

Mọi ong thợ và trình kiểm định `verify_emduc_patch.py` phải loại bỏ **100%** các lỗi sau:
1. **Khóa cứng 100% `Terminology_Glossary_VI.json`** và **`5.714` khóa phi hội thoại** (`Items/*`, `Skills/*`, `Abilities/*`, `Thoughts/*`, `Actors/*`, `Buttons/*`, `Conversation/*`, `Collage/*`, `Credits/*`, `Messages/*`).
2. **`0` khẩu ngữ dịch máy bị cấm:** `chết tiệt`, `quái gì` / `cái quái` / `quái nào`, `vị` / `viên` + cấp bậc/chức danh, `thiên hạ` & Hán Việt cổ không cần thiết.
3. **`0` lỗi chính tả/định dạng lạc hậu:** ngoặc Pháp `« »`, đặt dấu kiểu cũ (`Hoá/Thuỷ/Toà/Khoá`), ký tự NFD chưa chuẩn NFC, dấu chấm/phẩy đặt trong nháy đơn đóng (`.'` / `,'`).
4. **`0` lỗi đại từ & sai nghĩa học thuật:** cấm Klaasje gọi Harry là `"ngài"`/`"cô"`, cấm Cà vạt gọi `"bạn"`, cấm Kim bị gọi `"anh ta"`, cấm dịch sai học thuật (`manna` ≠ `"mana"`, `rarefied light` ≠ `"ánh sáng loãng"`).
5. **Đồng bộ Song bản tuyệt đối (`vi_100` & `vi_50`):** Mọi câu hội thoại được cải thiện bắt buộc cập nhật đồng thời cả `vi_100` và `vi_50`, giữ nguyên đúng bộ thuật ngữ khóa của từng bản.

---

## 9. PHỤ LỤC THỰC CHIẾN: CÁC CÂU THOẠI & TƯ TƯỞNG ĐỐI CHIẾU TỪ BẢN BUILD CHÍNH THỨC

Dưới đây là các trích đoạn thực tế trích xuất trực tiếp từ cơ sở dữ liệu bản dịch (`Bản dịch 50` và `Bản dịch 100`) cùng ghi chú giải phẫu chơi chữ của đội ngũ dịch giả:

### Trích đoạn `ui_and_skills`

- **Mã khóa:** `Abilities/ABILIY_DESC_PSY` (Chế độ cửa sổ: `5_2`)
  - **Tiếng Anh gốc (EN):** Sensitivity, how emotionally intelligent you are.
  - **Bản dịch 50 (`vi_50`):** Độ nhạy cảm, trí tuệ cảm xúc của bạn sâu sắc đến mức nào.
  - **Bản dịch 100 (`vi_100`):** Độ nhạy cảm, trí tuệ cảm xúc của bạn sâu sắc đến mức nào.
  - **Phân tích ẩn ý & Chơi chữ:** *Mô tả ngắn của thuộc tính Tâm Thức (Psyche).*

- **Mã khóa:** `Actors/0x0100000400000767/short_description` (Chế độ cửa sổ: `5_2`)
  - **Tiếng Anh gốc (EN):** Wield raw intellectual power. Deduce the world.
  - **Bản dịch 50 (`vi_50`):** Vận dụng sức mạnh trí tuệ thuần túy. Suy luận để giải mã thế giới.
  - **Bản dịch 100 (`vi_100`):** Vận dụng sức mạnh trí tuệ thuần túy. Suy luận để giải mã thế giới.
  - **Phân tích ẩn ý & Chơi chữ:** *Khẩu hiệu ngắn của Lô-gic (Logic) — nhịp văn sắc gọn, đầy tự tin lý tính.*

- **Mã khóa:** `Actors/0x010000040000076B/short_description` (Chế độ cửa sổ: `5_2`)
  - **Tiếng Anh gốc (EN):** Call upon all your knowledge. Produce fascinating trivia.
  - **Bản dịch 50 (`vi_50`):** Huy động toàn bộ vốn liếng tri thức. Tuôn ra những mẩu kiến thức bên lề kỳ thú.
  - **Bản dịch 100 (`vi_100`):** Huy động toàn bộ vốn liếng tri thức. Tuôn ra những mẩu kiến thức bên lề kỳ thú.
  - **Phân tích ẩn ý & Chơi chữ:** *Khẩu hiệu ngắn của Bách Khoa (Encyclopedia).*

### Trích đoạn `whirling_interior`

- **Mã khóa:** `Dialogue Text/0x0100000400000046` (Chế độ cửa sổ: `5_2`)
  - **Tiếng Anh gốc (EN):** There is nothing. Only warm, primordial blackness. Your conscience ferments in it -- no larger than a single grain of malt. You don't have to do anything anymore.
  - **Bản dịch 50 (`vi_50`):** Chẳng có gì hết. Chỉ có bóng tối nguyên thủy ấm áp. Lương tri của ngươi đang lên men trong đó -- chẳng lớn hơn một hạt mạch nha. Ngươi chẳng còn phải làm bất cứ điều gì nữa.
  - **Bản dịch 100 (`vi_100`):** Chẳng có gì hết. Chỉ có bóng tối nguyên thủy ấm áp. Lương tri của ngươi đang lên men trong đó -- chẳng lớn hơn một hạt mạch nha. Ngươi chẳng còn phải làm bất cứ điều gì nữa.
  - **Phân tích ẩn ý & Chơi chữ:** *Câu mở đầu kinh điển nhất game: ẩn dụ 'ferments' (lên men) + 'grain of malt' (hạt mạch nha) gợi trực tiếp quá trình chưng cất rượu mạnh — lương tri của Harry đang ngâm mình trong cơn hôn mê cồn nguyên thủy.*

- **Mã khóa:** `Dialogue Text/0x0100000400000071` (Chế độ cửa sổ: `5_2`)
  - **Tiếng Anh gốc (EN):** An inordinate amount of time passes.  It is utterly void of struggle. No ex-wives are contained within it.
  - **Bản dịch 50 (`vi_50`):** Một quãng thời gian dài quá đỗi trôi qua. Tuyệt nhiên vắng bóng mọi nỗi vật lộn. Trong đó cũng chẳng hề chứa đựng lấy một người vợ cũ nào.
  - **Bản dịch 100 (`vi_100`):** Một quãng thời gian dài quá đỗi trôi qua. Tuyệt nhiên vắng bóng mọi nỗi vật lộn. Trong đó cũng chẳng hề chứa đựng lấy một người vợ cũ nào.
  - **Phân tích ẩn ý & Chơi chữ:** *c8:e3 (Ancient Reptilian Brain): replaced unidiomatic 'trống không mọi nỗi vật lộn' with literary 'vắng bóng mọi nỗi vật lộn' and tightened final cadence while preserving 'người vợ cũ' callback into c8:e62.*

- **Mã khóa:** `Dialogue Text/0x010000040000008E` (Chế độ cửa sổ: `5_2`)
  - **Tiếng Anh gốc (EN):** You got it, sweet brother! Nothing upon nothing, upon nothing!
  - **Bản dịch 50 (`vi_50`):** Có ngay, người anh em thân yêu! Hư vô chồng lên hư vô, chồng lên hư vô!
  - **Bản dịch 100 (`vi_100`):** Có ngay, người anh em thân yêu! Hư vô chồng lên hư vô, chồng lên hư vô!
  - **Phân tích ẩn ý & Chơi chữ:** *c8:e12 (Ancient Reptilian Brain): trimmed filler 'rồi lại' to match ZA/UM's hypnotic triple incantation 'Nothing upon nothing, upon nothing!'.*

### Trích đoạn `martinaise_exterior`

- **Mã khóa:** `Dialogue Text/0x010000040000EBC2` (Chế độ cửa sổ: `5_2`)
  - **Tiếng Anh gốc (EN):** The man before you is naked, but for a pair of underpants and white boots. His skin is marbled with decaying veins and blotched by lividity. On his chest: a fading web of tattoos. The cargo belt used to hang him from the tree looks reinforced.
  - **Bản dịch 50 (`vi_50`):** Người đàn ông trước mặt anh trần truồng, chỉ mang độc một chiếc quần lót và đôi ủng trắng. Làn da hắn loang lổ vân cẩm thạch bởi những mạch máu đang phân hủy cùng các mảng hoen tử thi. Trên ngực hắn là một mạng lưới hình xăm đã bạc màu. Sợi dây đai chằng hàng dùng để treo hắn lên cây trông đã được gia cố chắc chắn.
  - **Bản dịch 100 (`vi_100`):** Người đàn ông trước mặt anh trần truồng, chỉ mang độc một chiếc quần lót và đôi ủng trắng. Làn da hắn loang lổ vân cẩm thạch bởi những mạch máu đang phân hủy cùng các mảng hoen tử thi. Trên ngực hắn là một mạng lưới hình xăm đã bạc màu. Sợi dây đai chằng hàng dùng để treo hắn lên cây trông đã được gia cố chắc chắn.
  - **Phân tích ẩn ý & Chơi chữ:** *Sec4B pkt314 (#155, c14:e1159 The Hanged Man): Enforce cid=14 corpse 3rd-person pronoun lock (triple 'gã' -> 'hắn'), syncing with twin corpse descriptions #029 c14:e224 & #125 c14:e972*

- **Mã khóa:** `Dialogue Text/0x010000040000E373` (Chế độ cửa sổ: `5_2`)
  - **Tiếng Anh gốc (EN):** The material appears to be ceramic. Its clean white stands in stark contrast to the decaying flesh above the knee. The man wore thick polymer socks, probably for padding. A fine array of interlocking plates covers them.
  - **Bản dịch 50 (`vi_50`):** Chất liệu có vẻ là gốm sứ. Sắc trắng tinh khôi của chúng tương phản chói mắt với lớp da thịt đang thối rữa phía trên đầu gối. Người đàn ông đi đôi tất polymer dày, hẳn là để lót đệm. Một hệ thống các mảnh ghép tinh xảo cài khít vào nhau bao phủ toàn bộ đôi ủng.
  - **Bản dịch 100 (`vi_100`):** Chất liệu có vẻ là gốm sứ. Sắc trắng tinh khôi của chúng tương phản chói mắt với lớp da thịt đang thối rữa phía trên đầu gối. Người đàn ông đi đôi tất polymer dày, hẳn là để lót đệm. Một hệ thống các mảnh ghép tinh xảo cài khít vào nhau bao phủ toàn bộ đôi ủng.
  - **Phân tích ẩn ý & Chơi chữ:** *Tương phản thị giác giữa lớp giáp sứ Fairweather T-500 trắng muốt với xác thịt đang phân hủy.*

- **Mã khóa:** `Dialogue Text/0x010000040000E39A` (Chế độ cửa sổ: `5_2`)
  - **Tiếng Anh gốc (EN):** Delicate and fragile, they feel alien to the world around you. Out of place somehow.
  - **Bản dịch 50 (`vi_50`):** Tinh tế và mong manh, chúng mang cảm giác xa lạ với thế giới quanh cậu. Lạc lõng đến kỳ dị.
  - **Bản dịch 100 (`vi_100`):** Tinh tế và mong manh, chúng mang cảm giác xa lạ với thế giới quanh cậu. Lạc lõng đến kỳ dị.
  - **Phân tích ẩn ý & Chơi chữ:** *Inland Empire: đổi 'bạn' -> 'cậu', bỏ 'một cách kỳ dị'.*

### Trích đoạn `s2a_whirling_inv_thoughts`

- **Mã khóa:** `Dialogue Text/0x010000820001BF07` (Chế độ cửa sổ: `5_2`)
  - **Tiếng Anh gốc (EN):** "Are you the eighth Hardie boy -- A Hardie girl?"
  - **Bản dịch 50 (`vi_50`):** "Cô có phải là thành viên Hardie Boy thứ tám không -- một Hardie girl ấy?"
  - **Bản dịch 100 (`vi_100`):** "Cô có phải là thành viên thứ tám nhà Hardie không -- một cô gái nhà Hardie?"
  - **Phân tích ẩn ý & Chơi chữ:** *Sec3B pkt290 (#204 cid=639 e258 You->Elizabeth): sync vi_100 'eighth Hardie boy' -> 'thành viên thứ tám nhà Hardie' (7/7 across corpus, fixing plural-sounding 'là anh em thứ tám'), fix post-dash casing '-- một', and harmonize vi_50 'Hardie girl' casing with Alternate1/0x010000820001BF07 & corpus.*

- **Mã khóa:** `Dialogue Text/0x010000820001C2FC` (Chế độ cửa sổ: `5_2`)
  - **Tiếng Anh gốc (EN):** "You *could* be, Liz. You could be anything. You could even be a model."
  - **Bản dịch 50 (`vi_50`):** "Cô *có thể* lắm chứ, Liz. Cô muốn làm gì mà chẳng được. Cô thậm chí có thể làm người mẫu nữa cơ."
  - **Bản dịch 100 (`vi_100`):** "Cô *có thể* lắm chứ, Liz. Cô muốn làm gì mà chẳng được. Cô thậm chí có thể làm người mẫu nữa cơ."
  - **Phân tích ẩn ý & Chơi chữ:** *#055 (cid=639 eid=95) Glen -> Elizabeth: broke double 'lắm chứ ... ấy chứ' echo ('ấy chứ.' -> 'nữa cơ.') while preserving 'thậm chí' callback with Elizabeth's immediate #089 e141.*

- **Mã khóa:** `Dialogue Text/0x0100000600017049` (Chế độ cửa sổ: `10_5`)
  - **Tiếng Anh gốc (EN):** It's not her. She's not a Hardie girl. Definitely.
  - **Bản dịch 50 (`vi_50`):** Không phải cô ta đâu, thưa ngài. Cô ta không phải một Hardie girl. Chắc chắn là thế.
  - **Bản dịch 100 (`vi_100`):** Không phải cô ta đâu, thưa ngài. Cô ta không phải cô gái nhà Hardie. Chắc chắn là thế.
  - **Phân tích ẩn ý & Chơi chữ:** *#167 (cid=639 eid=262) Drama -> You: replaced modern casual 'Chắc chắn luôn.' -> theatrical Drama 'Chắc chắn là thế.' and eliminated double 'đâu ... đâu' echo in vi_50 while keeping 'thưa ngài' & Dual-Edition parity.*

### Trích đoạn `s2b_martinaise_harbour`

- **Mã khóa:** `Dialogue Text/0x0100000F00007B0A` (Chế độ cửa sổ: `5_2`)
  - **Tiếng Anh gốc (EN):** His impatience is feigned. He's actually curious to see how this *personal errand* shakes out.
  - **Bản dịch 50 (`vi_50`):** Vẻ thiếu kiên nhẫn của Kim chỉ là giả bộ thôi. Thật ra Trung úy đang tò mò xem *việc riêng* này rồi sẽ đi đến đâu.
  - **Bản dịch 100 (`vi_100`):** Vẻ thiếu kiên nhẫn của Kim chỉ là giả bộ thôi. Thật ra Trung úy đang tò mò xem *việc riêng* này rồi sẽ đi đến đâu.
  - **Phân tích ẩn ý & Chơi chữ:** *Queen Bee Guide §5.1 lock: purge 'vị/viên trung úy' calque -> 'Trung úy'/'Kim'*

- **Mã khóa:** `Dialogue Text/0x0100000F00007B24` (Chế độ cửa sổ: `5_2`)
  - **Tiếng Anh gốc (EN):** What the lieutenant thinks is irrelevant. Your politico-olfactory cortex is lighting up like a holiday display. The scent of communism is overwhelming, and it's coming right... from that balcony over there!
  - **Bản dịch 50 (`vi_50`):** Trung úy nghĩ gì chẳng quan trọng. Vỏ não chính trị-khứu giác của đồng chí đang sáng rực lên như đèn trang trí ngày lễ. Mùi của Communism nồng nặc không thể cưỡng nổi, và nó tỏa ra ngay... từ cái ban công đằng kia!
  - **Bản dịch 100 (`vi_100`):** Trung úy nghĩ gì chẳng quan trọng. Vỏ não chính trị-khứu giác của đồng chí đang sáng rực lên như đèn trang trí ngày lễ. Mùi của chủ nghĩa cộng sản nồng nặc không thể cưỡng nổi, và nó tỏa ra ngay... từ cái ban công đằng kia!
  - **Phân tích ẩn ý & Chơi chữ:** *Standardize 'Viên trung úy' -> 'Trung úy'; vi_50: drop redundant classifier 'tư tưởng Communism' -> 'Communism'.*

- **Mã khóa:** `Dialogue Text/0x0100000F00007A4D` (Chế độ cửa sổ: `5_2`)
  - **Tiếng Anh gốc (EN):** Certainement! A precocious communist youth, a symbol of a kinder, more hopeful future. Now's your chance to *establish contact* with your revolutionary brothers and sisters.
  - **Bản dịch 50 (`vi_50`):** Certainement! Một thanh niên cộng sản sớm chín chắn, biểu tượng cho một tương lai nhân ái và đầy hy vọng hơn. Đây chính là cơ hội để đồng chí *thiết lập liên lạc* với các anh chị em cách mạng của mình.
  - **Bản dịch 100 (`vi_100`):** Certainement! Một thanh niên cộng sản sớm chín chắn, biểu tượng cho một tương lai nhân ái và đầy hy vọng hơn. Đây chính là cơ hội để đồng chí *thiết lập liên lạc* với các anh chị em cách mạng của mình.
  - **Phân tích ẩn ý & Chơi chữ:** *Rhetoric (communistquest): đổi 'bạn' sang 'đồng chí'.*

### Trích đoạn `s3_apt_jam_coast`

- **Mã khóa:** `Dialogue Text/0x0100005800002EDF` (Chế độ cửa sổ: `10_5`)
  - **Tiếng Anh gốc (EN):** "*Completely* empty?" The cryptozoologist's eyes grow wide.
  - **Bản dịch 50 (`vi_50`):** "Trống rỗng *hoàn toàn* sao?" Đôi mắt ông cryptozoologist mở to.
  - **Bản dịch 100 (`vi_100`):** "Trống rỗng *hoàn toàn* sao?" Đôi mắt nhà động vật học ẩn tích mở to.
  - **Phân tích ẩn ý & Chơi chữ:** *Dual-Edition vi_50 narration polish (#164, c18:e141): replace stiff over-capitalized 'vị Cryptozoologist' for lowercase 'The cryptozoologist' -> warm 'ông cryptozoologist' (synced with #187, #207, #211, #261).*

- **Mã khóa:** `Dialogue Text/0x0100000600014560` (Chế độ cửa sổ: `5_2`)
  - **Tiếng Anh gốc (EN):** Surprise -- tempered with fear and trepidation. He doesn't know what to think yet. Maybe you're joking?
  - **Bản dịch 50 (`vi_50`):** Kinh ngạc -- pha lẫn nỗi sợ hãi và thấp thỏm lo âu. Ông ta vẫn chưa biết phải nghĩ thế nào. Biết đâu mày đang nói đùa?
  - **Bản dịch 100 (`vi_100`):** Kinh ngạc -- pha lẫn nỗi sợ hãi và thấp thỏm lo âu. Ông ta vẫn chưa biết phải nghĩ thế nào. Biết đâu mày đang nói đùa?
  - **Phân tích ẩn ý & Chơi chữ:** *Half Light: đổi 'bạn' sang 'mày'.*

- **Mã khóa:** `Dialogue Text/0x0100005800003205` (Chế độ cửa sổ: `5_2`)
  - **Tiếng Anh gốc (EN):** "Yes, there was nothing in the trap. No locusts, no phasmid."
  - **Bản dịch 50 (`vi_50`):** "Phải, trong bẫy chẳng có gì cả. Không châu chấu, cũng chẳng có con phasmid nào."
  - **Bản dịch 100 (`vi_100`):** "Phải, trong bẫy chẳng có gì cả. Không châu chấu, cũng chẳng có bọ que."
  - **Phân tích ẩn ý & Chơi chữ:** *CB_S3_09: khóa châu chấu (locusts) và bọ que (vi_100) / con phasmid (vi_50).*

### Trích đoạn `s4_village_church_endgame`

- **Mã khóa:** `Dialogue Text/0x0100000600017E3F` (Chế độ cửa sổ: `10_5`)
  - **Tiếng Anh gốc (EN):** It's not meant as a joke. He's sorry for the Hermit Cop.
  - **Bản dịch 50 (`vi_50`):** Câu đó không phải để đùa. Trung úy thực lòng thấy xót cho gã Hermit Cop ấy.
  - **Bản dịch 100 (`vi_100`):** Câu đó không phải để đùa. Trung úy thực lòng thấy xót cho gã Cảnh Sát Ẩn Dật ấy.
  - **Phân tích ẩn ý & Chơi chữ:** *Giữ nguyên tắc §10.6 dùng 'Trung úy' thay vì 'anh ấy' cho Kim Kitsuragi.*

- **Mã khóa:** `Dialogue Text/0x0100000700013379` (Chế độ cửa sổ: `10_5`)
  - **Tiếng Anh gốc (EN):** "Thanks, Rosie." He grabs the pen and paper and carefully, scribbles on the dotted line -- next to Lilienne's signature -- 'Idiot Doom Spiral'.
  - **Bản dịch 50 (`vi_50`):** "Cảm ơn nhé, Rosie." Gã chộp lấy cây bút cùng tờ giấy rồi nắn nót nguệch ngoạc lên dòng chấm -- ngay cạnh chữ ký của Lilienne -- 'Idiot Doom Spiral'.
  - **Bản dịch 100 (`vi_100`):** "Cảm ơn nhé, Rosie." Gã chộp lấy cây bút cùng tờ giấy rồi nắn nót nguệch ngoạc lên dòng chấm -- ngay cạnh chữ ký của Lilienne -- 'Vòng Xoáy Tận Thế Ngốc Nghếch'.
  - **Phân tích ẩn ý & Chơi chữ:** *Khóa thuật ngữ nhân vật Song Bản: Vòng Xoáy Tận Thế Ngốc Nghếch / Idiot Doom Spiral.*

- **Mã khóa:** `Dialogue Text/0x010000580001E496` (Chế độ cửa sổ: `10_5`)
  - **Tiếng Anh gốc (EN):** "Whoa! Rip you off? What is this, a radio novella on Channel 8? Friends don't let friends start ripping each other off! No, that's not how we operate here."
  - **Bản dịch 50 (`vi_50`):** "Ái chà! Lừa tiền anh á? Tưởng đây là kịch radio nhiều kỳ trên Kênh 8 chắc? Bạn bè ai lại để bạn bè đi lừa nhau bao giờ! Không, ở đây chúng tôi không làm ăn kiểu đó."
  - **Bản dịch 100 (`vi_100`):** "Ái chà! Lừa tiền anh á? Tưởng đây là kịch truyền thanh nhiều kỳ trên Kênh 8 chắc? Bạn bè ai lại để bạn bè đi lừa nhau bao giờ! Không, ở đây chúng tôi không làm ăn kiểu đó."
  - **Phân tích ẩn ý & Chơi chữ:** *Khóa §11.3: không để chữ 'radio' trong vi_100 ('kịch truyền thanh').*
