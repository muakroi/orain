---
layout: default
title: Giải bài
---

<style>
  /* Danh sách trượt dọc từ trên xuống */
  .prob-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-top: 20px;
  }

  /* Từng thanh bài tập (bấm vào cả thanh để mở bài) */
  .prob-row {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 12px;
    background-color: #161b22;
    border: 1px solid #30363d;
    border-radius: 8px;
    padding: 14px 20px;
    text-decoration: none !important;
    transition: all 0.2s ease;
  }

  .prob-row:hover {
    background-color: #1f242c;
    border-color: #58a6ff;
    transform: translateX(4px);
  }

  /* Tên bài */
  .prob-title {
    color: #f0f6fc;
    font-size: 1.08rem;
    font-weight: 700;
    letter-spacing: 0.3px;
  }

  .prob-row:hover .prob-title {
    color: #58a6ff;
  }

  /* Cụm nhãn bên phải */
  .prob-badges {
    display: flex;
    align-items: center;
    flex-wrap: wrap;
    gap: 8px;
  }

  /* 3 mức độ khó: Dễ - Khá - Khó */
  .diff-de, .diff-kha, .diff-kho {
    font-size: 0.8rem;
    font-weight: 700;
    padding: 3px 10px;
    border-radius: 20px;
  }
  .diff-de {
    color: #3fb950;
    background-color: rgba(63, 185, 80, 0.12);
    border: 1px solid rgba(63, 185, 80, 0.4);
  }
  .diff-kha {
    color: #d29922;
    background-color: rgba(210, 153, 34, 0.12);
    border: 1px solid rgba(210, 153, 34, 0.4);
  }
  .diff-kho {
    color: #f85149;
    background-color: rgba(248, 81, 73, 0.12);
    border: 1px solid rgba(248, 81, 73, 0.4);
  }

  /* Nhãn thuật toán */
  .algo-tag {
    font-size: 0.8rem;
    color: #8b949e;
    background-color: #0d1117;
    border: 1px solid #30363d;
    padding: 3px 10px;
    border-radius: 20px;
  }
</style>

<a href="BaiViet.html" class="back-btn">← Quay lại </a>

# 🧩 Giải Bài Tập

Lưu trữ đề bài, phân tích ý tưởng và lời giải chi tiết các bài lập trình thi đấu hay.

<div class="prob-list">

  <a href="BaiTap/KPSWAP.html" class="problem-card" style="display: flex; align-items: center; justify-content: space-between; gap: 12px; text-decoration: none;">
    <span style="font-weight: bold; color: #ffffff; font-size: 1.05rem;">KPSWAP</span>
  
    <div class="prob-row-right">
      <div class="tags-drawer">
        <span class="tag">Số học</span>
        <span class="tag">Mô phỏng</span>
      </div>
  
      <button type="button" class="tags-toggle-btn" onclick="toggleCardTags(event, this)">
        <span class="tags-toggle-arrow">◂</span> Dạng bài
      </button>
  
      <span class="diff-kha">Khá</span>
    </div>
  </a>

  <!-- Sau này thêm bài mới, chỉ cần copy khối <a href="...">...</a> ở trên và dán xuống dưới đây -->

</div>
