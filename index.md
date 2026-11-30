---
layout: default
title: 홈
---

<style>
  .category-bar {
    display: flex;
    flex-wrap: wrap;
    gap: 8px;
    margin-bottom: 24px;
  }
  .cat-btn {
    padding: 6px 14px;
    border: 1px solid #d0d7de;
    border-radius: 20px;
    background: #ffffff;
    color: #24292f;
    cursor: pointer;
    font-size: 14px;
    transition: all 0.15s ease;
  }
  .cat-btn:hover {
    background: #f3f4f6;
  }
  .cat-btn.active {
    background: #24292f;
    color: #ffffff;
    border-color: #24292f;
    font-weight: 600;
  }
  .post-item {
    padding: 12px 0;
    border-bottom: 1px solid #eaecef;
  }
  .post-cat-badge {
    display: inline-block;
    font-size: 12px;
    color: #57606a;
    background: #f6f8fa;
    padding: 2px 8px;
    border-radius: 10px;
    margin-right: 6px;
  }
</style>

<!-- 1. 메인 페이지 상단 카테고리 선택 버튼 -->
<div class="category-bar" id="category-bar">
  <button class="cat-btn active" data-filter="all">전체 ({{ site.posts.size }})</button>
  {% for category in site.categories %}
    <button class="cat-btn" data-filter="{{ category[0] }}">
      {{ category[0] }} ({{ category[1].size }})
    </button>
  {% endfor %}
</div>

<!-- 2. 게시글 목록 -->
<div id="post-list">
  {% for post in site.posts %}
    <article class="post-item" data-categories="{{ post.categories | join: ',' }}">
      <div>
        {% for cat in post.categories %}
          <span class="post-cat-badge">{{ cat }}</span>
        {% endfor %}
        <small style="color: #6e7781;">{{ post.date | date: "%Y-%m-%d" }}</small>
      </div>
      <h3 style="margin: 6px 0 0;">
        <a href="{{ post.url | relative_url }}" style="text-decoration: none; color: inherit;">
          {{ post.title }}
        </a>
      </h3>
    </article>
  {% endfor %}
</div>

<!-- 3. 클릭 시 즉시 필터링 스크립트 -->
<script>
  document.addEventListener("DOMContentLoaded", function () {
    const buttons = document.querySelectorAll(".cat-btn");
    const posts = document.querySelectorAll(".post-item");

    buttons.forEach((btn) => {
      btn.addEventListener("click", () => {
        // 활성 버튼 스타일 변경
        buttons.forEach((b) => b.classList.remove("active"));
        btn.classList.add("active");

        const selected = btn.getAttribute("data-filter");

        posts.forEach((post) => {
          const postCats = post.getAttribute("data-categories").split(",");
          if (selected === "all" || postCats.includes(selected)) {
            post.style.display = "block";
          } else {
            post.style.display = "none";
          }
        });
      });
    });
  });
</script>
