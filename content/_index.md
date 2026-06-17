---
# ====================================
# 主页 Widget 布局
# ====================================
type: landing
sections:
  # ---- Hero 横幅 ----
  - block: hero
    content:
      title: |
        👋 你好，我是**陈张俊一**
      text: |
        上海交通大学智能感知工程 2024 级本科生  
        探索智能感知与人工智能的交叉前沿。
    design:
      background:
        gradient_start: '#0ea5e9'
        gradient_end: '#0369a1'
        text_color_light: true
      spacing:
        padding: ['4rem', '0', '5rem', '0']

  # ---- 关于我 / Bio ----
  - block: about.avatar
    id: about
    content:
      title: 📖 个人简介
      username: admin
    design:
      css_class: 'bio-with-photo'
      spacing:
        padding: ['3rem', '0', '3rem', '0']

  # ---- 数据可视化区 ----
  - block: markdown
    id: visualization
    content:
      title: 📊 数据可视化区
      text: |
        <div class="viz-container">
          <div class="viz-chart">
            <canvas id="stepsChart"></canvas>
          </div>
          <div class="viz-stats">
            <div class="stat-item">
              <span class="stat-label">🔝 单日最高步数</span>
              <span class="stat-value">23,794 步</span>
            </div>
            <div class="stat-item">
              <span class="stat-label">🔻 单日最低步数</span>
              <span class="stat-value">1,668 步</span>
            </div>
            <div class="stat-item">
              <span class="stat-label">📊 日均步数</span>
              <span class="stat-value">6,548 步</span>
            </div>
            <div class="stat-item">
              <span id="evalLabel" class="stat-label" style="cursor:pointer; user-select:none;" title="点击切换评价">📝 评价</span>
              <span id="evalText" class="stat-value stat-comment">日均步数低于8000步健康标准，步数波动较大。建议制定每日最低步数目标。</span>
        <script>
        (function() {
          var label = document.getElementById('evalLabel');
          var textEl = document.getElementById('evalText');
          if (!label || !textEl) return;
          var labels = ['📝 评价', '📝 真实评价'];
          var texts = [
            '日均步数低于8000步健康标准，步数波动较大。建议制定每日最低步数目标。',
            '间歇性踌躇满志，持续性混吃等死。'
          ];
          var idx = 0;
          label.addEventListener('click', function() {
            idx = (idx + 1) % texts.length;
            label.textContent = labels[idx];
            textEl.textContent = texts[idx];
          });
        })();
        </script>
            </div>
          </div>
        </div>
        <script src="https://cdn.jsdelivr.net/npm/chart.js@4"></script>
        <script>
        (function() {
          var ctx = document.getElementById('stepsChart');
          if (!ctx) return;
          var days = [];
          for (var i = 1; i <= 30; i++) { days.push('第' + i + '天'); }
          var steps = [5642, 3025, 5041, 4279, 10518, 8245, 23794, 8320, 4701, 4828, 8309, 8952, 8968, 5722, 2630, 4769, 1668, 5720, 3721, 9019, 7710, 3825, 4235, 1763, 3309, 8338, 9445, 6408, 3637, 9898];
          new Chart(ctx, {
            type: 'line',
            data: {
              labels: days,
              datasets: [{
                label: '每日步数',
                data: steps,
                borderColor: '#0284c7',
                backgroundColor: 'rgba(14, 165, 233, 0.1)',
                fill: true,
                tension: 0.3,
                pointRadius: 3,
                pointBackgroundColor: '#0284c7',
                pointBorderColor: '#fff',
                pointBorderWidth: 2,
                pointHoverRadius: 6,
                borderWidth: 2.5
              }]
            },
            options: {
              responsive: true,
              maintainAspectRatio: false,
              plugins: {
                legend: {
                  display: false
                },
                tooltip: {
                  callbacks: {
                    label: function(ctx) { return ctx.parsed.y.toLocaleString() + ' 步'; }
                  }
                }
              },
              scales: {
                x: {
                  grid: { color: '#f0f9ff' },
                  ticks: { color: '#64748b', font: { size: 11 } }
                },
                y: {
                  grid: { color: '#f0f9ff' },
                  ticks: { color: '#64748b', font: { size: 11 }, callback: function(v) { return v.toLocaleString(); } },
                  beginAtZero: false
                }
              }
            }
          });
        })();
        </script>
    design:
      spacing:
        padding: ['3rem', '0', '3rem', '0']

---
