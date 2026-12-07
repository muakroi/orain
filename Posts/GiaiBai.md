---
layout: default
title: Giải bài
---

<style>
  /* Thanh kêu gọi tham gia Group Codeforces */
  .cf-join-bar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 14px;
    background: linear-gradient(90deg, rgba(31, 111, 235, 0.12) 0%, #161b22 65%);
    border: 1px solid #30363d;
    border-left: 4px solid #58a6ff;
    border-radius: 8px;
    padding: 14px 18px;
    margin: 18px 0 22px 0;
  }

  .cf-join-info {
    display: flex;
    flex-direction: column;
    gap: 3px;
  }

  .cf-join-title {
    color: #f0f6fc;
    font-weight: 700;
    font-size: 0.98rem;
  }

  .cf-join-desc {
    color: #8b949e;
    font-size: 0.88rem;
  }

  /* Nút JOIN GROUP */
  .cf-join-btn {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    background: linear-gradient(180deg, #2176ff 0%, #1f6feb 100%);
    color: #ffffff !important;
    font-size: 0.86rem;
    font-weight: 700;
    letter-spacing: 0.5px;
    padding: 9px 16px;
    border-radius: 6px;
    border: 1px solid rgba(240, 246, 252, 0.15);
    text-decoration: none !important;
    white-space: nowrap;
    box-shadow: 0 2px 6px rgba(31, 111, 235, 0.25);
    transition: transform 0.15s ease, background 0.2s ease, box-shadow 0.2s ease;
  }

  .cf-join-btn:hover {
    background: linear-gradient(180deg, #388bfd 0%, #2176ff 100%);
    transform: translateY(-1px);
    box-shadow: 0 4px 12px rgba(56, 139, 253, 0.4);
  }

  .cf-join-btn:active {
    transform: translateY(0);
  }

  /* Danh sách trượt dọc từ trên xuống */
  .prob-list {
    display: flex;
    flex-direction: column;
    gap: 10px;
    margin-top: 16px;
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
</style>

<a href="BaiViet.html" class="back-btn">← Quay lại</a>

# 🧩 Giải Bài Tập

Lưu trữ đề bài, phân tích ý tưởng và lời giải chi tiết các bài lập trình thi đấu hay.

<div class="cf-join-bar">
  <div class="cf-join-info">
    <span class="cf-join-title">🚀 Hệ thống chấm bài trực tuyến (Codeforces)</span>
    <span class="cf-join-desc">Tham gia Group 1 lần duy nhất để mở quyền nộp code cho toàn bộ bài tập bên dưới.</span>
  </div>
  <a href="https://codeforces.com/group/rH26Rauhh3/contests" target="_blank" rel="noopener noreferrer" class="cf-join-btn">
    JOIN GROUP ↗
  </a>
</div>

<div class="prob-list">
  <a href="BaiTap/KPSWAP.html" class="problem-card">
    <span style="font-weight: bold; color: #ffffff; font-size: 1.05rem; flex-shrink: 0;">KPSWAP</span>
    <div class="prob-row-right">
      <div class="tags-drawer">
        <span class="tag">Số học</span>
        <span class="tag">Mô phỏng</span>
      </div>
      <button type="button" class="tags-toggle-btn" onclick="toggleCardTags(event, this)">
        <span class="drawer-arrow">◂</span> Dạng bài
      </button>
      <span class="diff-kha" style="flex-shrink: 0;">Khá</span>
    </div>
  </a>
</div>
