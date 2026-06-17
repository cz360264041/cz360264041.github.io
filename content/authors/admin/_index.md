---
# ====================================
# 作者档案：陈张俊一
# ====================================
title: 陈张俊一
role: 上海交通大学智能感知工程 2024 级本科生
avatar_filename: avatar.jpg
bio: "探索智能感知与人工智能的交叉前沿。"

# 组织信息
organizations:
  - name: 上海交通大学
    url: https://www.tsinghua.edu.cn/

# 教育经历
education:
  courses:
    - course: 智能感知工程 本科
      institution: 上海交通大学
      year: 2024

# 社交链接
social:
  - icon: github
    icon_pack: fab
    link: https://github.com/cz360264041
    label: GitHub
  - icon: envelope
    icon_pack: fas
    link: 'mailto:cz123456@sjtu.edu.cn'
    label: 邮箱

# 研究兴趣标签
interests:
  - 智能感知
  - 人工智能
  - 信号处理
  - 嵌入式系统

# 个人简介（长文）
long_bio: |
  <div style="font-size: 1.05rem; line-height: 1.9;">

  <p>我是<strong>陈张俊一</strong>，<strong>上海交通大学</strong><strong>智能感知工程</strong>专业 <strong>2024 级本科生</strong>。目前正在探索智能感知与人工智能的交叉前沿，对信号处理、嵌入式系统以及智能传感技术有浓厚兴趣。</p>

  <p>在校期间积极参与科研与实践活动，致力于将理论知识转化为解决实际问题的能力。希望通过不断学习与积累，为智能感知领域的发展贡献自己的力量。</p>

  <p>课余时间喜欢徒步、摄影与阅读，热爱探索自然与科技的交汇之美。</p>

  </div>
---

## 🎓 专业

智能感知工程

## 📚 年级

2024 级本科生

<h2 id="bioLabel" style="cursor:pointer; user-select:none;" title="点击切换简介">📝 简介</h2>

<span id="bioText">上海交通大学智能感知工程专业在读本科生，对信号处理、嵌入式系统与人工智能方向充满热情。目前正积极探索智能传感与感知技术的前沿应用。</span>

<script>
(function() {
  var label = document.getElementById('bioLabel');
  var text = document.getElementById('bioText');
  if (!label || !text) return;
  var labels = ['📝 简介', '📝 真实简介'];
  var texts = [
    '上海交通大学智能感知工程专业在读本科生，对信号处理、嵌入式系统与人工智能方向充满热情。目前正积极探索智能传感与感知技术的前沿应用。',
    '作为上海交通大学的一员留存着微弱的骄傲，但时时感到前路迷茫。有着不太严重的拖延症，是很普通的一个本科生，现在正在竭力改变，希望能成为更好的自己。'
  ];
  var idx = 0;
  label.addEventListener('click', function() {
    idx = (idx + 1) % texts.length;
    label.textContent = labels[idx];
    text.textContent = texts[idx];
  });
})();
</script>

<h2 id="mottoLabel" style="cursor:pointer; user-select:none;" title="点击切换格言">💬 人生格言</h2>

<blockquote id="mottoText"><p>道阻且长，行则将至；行而不辍，未来可期。</p></blockquote>

<script>
(function() {
  var label = document.getElementById('mottoLabel');
  var text = document.getElementById('mottoText');
  if (!label || !text) return;
  var labels = ['💬 人生格言', '💬 真实人生格言'];
  var texts = [
    '<p>道阻且长，行则将至；行而不辍，未来可期。</p>',
    '<p>不要失去对生活哈气的勇气！</p>'
  ];
  var idx = 0;
  label.addEventListener('click', function() {
    idx = (idx + 1) % texts.length;
    label.textContent = labels[idx];
    text.innerHTML = texts[idx];
  });
})();
</script>
