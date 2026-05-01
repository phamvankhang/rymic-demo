# Rymic AI Demo - Tạo bài "Mắt Mẹ Xa Xăm"

Walkthrough chi tiết quá trình tạo bài hát từ đầu đến cuối.

---

## Input

```
/write-lyrics viết bài hát về mẹ, sử dụng hình ảnh ánh mắt mẹ nhìn xa xăm
```

---

## Step 0: Memory Initialization

**SONG_ID:** `mat-me-xa-xam-2026-05-01`

```
output/mat-me-xa-xam-2026-05-01/
├── .memory/
│   ├── state.json      # Workflow state
│   ├── concept.md      # IDEATOR output
│   ├── melody.md       # RHYTHM EXPERT output
│   ├── draft.md        # Current lyrics draft
│   └── feedback.md     # Accumulated feedback
├── lyrics.md           # Final output (full)
└── lyrics.txt          # Final output (plain)
```

---

## Step 1: PRODUCER - Initial Review

**Đánh giá:**
- Tính khả thi: **CAO** - Chủ đề mẹ universal, giàu cảm xúc
- Hình ảnh "ánh mắt xa xăm": Đủ sâu để khai thác
- Thể loại đề xuất: **Piano Ballad**
- Tempo: 60-75 BPM

**Quyết định:** ✅ APPROVE → Chuyển IDEATOR

---

## Step 2: IDEATOR - Concept Brief

### Core Concept

| Element | Value |
|---------|-------|
| **Tên** | Mắt Mẹ Xa Xăm |
| **Perspective** | Người con trưởng thành nhìn lại |
| **Message** | Ánh mắt xa xăm không phải vô tâm - đó là đại dương tình yêu |

### Emotional Arc

```
[Mở] Quan sát - Con nhận ra ánh mắt mẹ hay nhìn xa xăm
        ↓
[Giữa] Thấu hiểu - Từng lớp nghĩa dần mở ra
        ↓
[Kết] Xót xa + Biết ơn - Con muốn ôm mẹ
```

### Emotional Blueprint

| Element | Decision |
|---------|----------|
| Climax location | Final Chorus |
| Climax type | Explosive - vỡ oà |
| Build up | V1 nhẹ → V2 sâu → Bridge nén → Final Chorus bùng |
| Ending | Fade out piano |

### Imagery Bank

| Hình ảnh | Ý nghĩa | Section |
|----------|---------|---------|
| Ánh mắt xa xăm | Tình yêu thầm lặng | Motif xuyên suốt |
| Hiên nhà | Không gian mẹ | Verse 1 |
| Chiều tà | Tuổi già | Verse 1 |
| Tóc bạc | Thời gian, hy sinh | Verse 2 |
| Bàn tay chai sần | Lao động | Verse 2 |

### Keyword Bank

**Từ Hán-Việt:** xa xăm, ưu sầu, thiên thu, hoài niệm

**Từ láy:** xa xăm, lặng lẽ, vời vợi, bồi hồi

---

## Step 3: RHYTHM EXPERT - Phase 1 (Melody Brief)

### Thông tin cơ bản

| Thuộc tính | Giá trị |
|------------|---------|
| **Key** | Am (La thứ) |
| **Tempo** | 68 BPM |
| **Thể loại** | Piano Ballad |
| **Mood** | Hoài niệm, xót xa |

### Chord Progression + Instrumentation

| Section | Chords | Instrumentation |
|---------|--------|-----------------|
| Intro | Am - F | Solo piano, soft reverb |
| Verse 1 | Am - F - C - G | Gentle piano only |
| Chorus | C - G - Am - F | + Light strings, soft pad |
| Verse 2 | Am - F - C - G | + Cello/bass, fuller piano |
| Bridge | Dm - G - E - Am | Strip to piano + voice |
| Final Chorus | C - G - Am - F - C | CLIMAX: Full strings, drums, choir |
| Outro | Am - F - Am | Solo piano, fading |

### Emotional Build

```
V1(20%) → C1(40%) → V2(55%) → C2(70%) → Bridge(50%↓) → Final C(100%) → Outro(30%↓)
```

---

## Step 4: POET - Draft

**Draft đầu tiên:**

```
[Verse 1]
Chiều buông nghiêng bóng nắng trên hiên nhà
Mẹ ngồi đó lặng im như bao giờ
Khói bếp bay tan trong gió mùa
Mắt mẹ xa xăm lạc tận phương nào

[Chorus]
Mắt mẹ xa xăm mẹ nhìn về đâu
Nơi ấy có gì mà mẹ ưu sầu
Con muốn hỏi mà chẳng nói nên lời
Mắt mẹ xa xăm vời vợi cuối trời

[Verse 2]
Nhớ xưa mẹ tiễn con đi xa
Đôi mắt xa xăm theo bước con qua
Bàn tay chai sần vẫy hoài không thôi
Giờ đây tóc mẹ đã bạc màu rồi    ← Sẽ sửa

[Bridge]
Con lớn rồi, con hiểu rồi
Bao năm mẹ giấu nỗi niềm
Cho con được ôm mẹ thật lâu       ← Sẽ sửa

[Final Chorus]
Mắt mẹ xa xăm mẹ nhìn về đâu
Nơi ấy có gì mà mẹ ưu sầu
Giờ con đã hiểu, con yêu mẹ nhiều  ← Sẽ sửa
Mắt mẹ xa xăm, tình mẹ thiên thu
```

---

## Step 5-6: RHYTHM EXPERT Phase 2 + EDITOR

**Chord mapping hoàn chỉnh:**

```
[Am] Chiều buông nghiêng bóng [F] nắng trên hiên nhà
[C] Mẹ ngồi đó lặng [G] im như bao giờ
```

**Quality Gate Check:** ✅ PASS
- Scene-setting: PASS (hình ảnh thuần túy)
- 5 câu đầu: 5/5 PASS
- Không lỗi nghiêm trọng

---

## Step 7-8: LINGUIST + CRITIC (3 Loops)

### Loop 1 - Major Issues

**Score:** 8.7/10

**Focus:**
1. V2 câu 4: "bạc màu" → cần ẩn dụ đẹp hơn
2. Bridge câu 3: "thật lâu" → intimate hơn

**Điểm mạnh (giữ nguyên):**
- Verse 1 scene-setting xuất sắc
- Hook "Mắt mẹ xa xăm" mạnh
- Hoán dụ "bàn tay chai sần"

---

### Loop 2 - Minor Polish

**Score:** 8.8/10 (+0.1)

**Thay đổi đã áp dụng:**
- "bạc màu" → **"phai sương"** ✓ (ẩn dụ tóc bạc như sương)
- "thật lâu" → **"thêm lần"** ✓ (intimate hơn)

---

### Loop 3 - Final Polish

**Score:** 8.85/10 (+0.05)

**Thay đổi:**
- "con yêu mẹ" → **"con thương mẹ"** ✓ (đúng văn hóa VN)

**Verdict:** ✅ PASS

---

## Step 9: PRODUCER - Final Review

**Checklist:**

| Tiêu chí | Đánh giá |
|----------|----------|
| Hook đáng nhớ | ✅ "Mắt mẹ xa xăm" 7 lần |
| Mạch cảm xúc | ✅ Quan sát → Hiểu → Thương |
| Ngôn ngữ | ✅ Hán-Việt + Từ láy cân bằng |
| Singability | ✅ Am-F-C-G dễ chơi |

**Quyết định:** ✅ APPROVE

---

## Final Output

### Scores

| Tiêu chí | Trọng số | Điểm |
|----------|----------|------|
| Emotional Impact | 25% | 9.2 |
| Lyrical Craft | 25% | 8.8 |
| Memorability | 20% | 9.0 |
| Singability | 15% | 9.0 |
| Originality | 15% | 8.0 |
| **TỔNG** | **100%** | **8.85** |

### Lyrics (Excerpt)

```
[Verse 1 - Gentle piano only]
[Am] Chiều buông nghiêng bóng [F] nắng trên hiên nhà
[C] Mẹ ngồi đó lặng [G] im như bao giờ
[Am] Khói bếp bay tan [F] trong gió mùa
[C] Mắt mẹ xa xăm [G] lạc tận phương nào

[Chorus - + Light strings]
[C] Mắt mẹ xa xăm [G] mẹ nhìn về đâu
[Am] Nơi ấy có gì [F] mà mẹ ưu sầu
[C] Con muốn hỏi mà [G] chẳng nói nên lời
[Am] Mắt mẹ xa xăm [F] vời vợi cuối trời

[Final Chorus - CLIMAX: Full strings, drums, choir]
[C] Mắt mẹ xa xăm [G] mẹ nhìn về đâu
[Am] Nơi ấy có gì [F] mà mẹ ưu sầu
[C] Giờ con đã hiểu, [G] con thương mẹ nhiều
[Am] Mắt mẹ xa xăm, [F] tình mẹ [C] thiên thu
```

### Từ ngữ đặc biệt

| Từ | Nghĩa | Ghi chú |
|----|-------|---------|
| xa xăm | mênh mông, vô định | Hán-Việt, motif chính |
| ưu sầu | lo buồn sâu sắc | Hán-Việt |
| thiên thu | ngàn năm | Hán-Việt, kết bài |
| phai sương | tóc bạc như sương | Ẩn dụ, thêm ở Loop 2 |
| chai sần | da tay thô ráp | Hoán dụ |
| vời vợi | xa xôi vô tận | Từ láy |

---

## Timeline

| Phase | Duration |
|-------|----------|
| Memory Init | 1s |
| PRODUCER Initial | 2s |
| IDEATOR | 5s |
| RHYTHM Phase 1 | 3s |
| POET | 8s |
| RHYTHM Phase 2 | 2s |
| EDITOR | 3s |
| LINGUIST | 3s |
| CRITIC × 3 loops | 15s |
| PRODUCER Final | 2s |
| **Total** | **~44s** |

---

## Key Takeaways

1. **Per-song memory** đảm bảo context không bị lẫn
2. **3 loops minimum** giúp polish lyrics qua nhiều lần
3. **Emotional Blueprint** định hướng từ đầu
4. **Hình ảnh scene-setting** không dùng narrator action
5. **Scoring system** đa chiều, không chỉ cảm tính

Nghe thử demo tại: 

[Link Demo](https://suno.com/s/YDAB1Dh2nQrCZWck)

Thanks!

