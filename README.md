# feiyi-puzzle
<!DOCTYPE html>
<html lang="zh-CN">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>非遗AI拼图 · 拾艺寻纹</title>
  <style>
    :root {
      --bg: #f6f1e7;
      --paper: #fcf9f2;
      --ink: #2b2522;
      --muted: #6e635b;
      --red: #b63628;
      --red-dark: #8f251a;
      --gold: #c69f59;
      --border: #dfd3be;
      --shadow: 0 10px 30px rgba(43, 37, 34, 0.12);
    }

    * {
      box-sizing: border-box;
      user-select: none;
      -webkit-user-select: none;
    }

    body {
      margin: 0;
      font-family: "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", serif;
      background:
        radial-gradient(circle at top left, rgba(198, 159, 89, 0.14), transparent 36%),
        radial-gradient(circle at bottom right, rgba(182, 54, 40, 0.1), transparent 40%),
        var(--bg);
      color: var(--ink);
      min-height: 100vh;
      display: flex;
      flex-direction: column;
      align-items: center;
      padding: 16px 12px 32px;
    }

    header {
      text-align: center;
      max-width: 860px;
      width: 100%;
      margin-bottom: 14px;
    }

    .title-wrap {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      margin-bottom: 6px;
    }

    .seal {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 30px;
      height: 30px;
      border-radius: 6px;
      background: var(--red);
      color: #fff8ee;
      font-size: 14px;
      font-weight: 700;
      letter-spacing: 1px;
      box-shadow: inset 0 0 0 1.5px rgba(255, 248, 238, 0.55);
    }

    h1 {
      margin: 0;
      font-size: clamp(22px, 4vw, 30px);
      letter-spacing: 3px;
      font-weight: 700;
    }

    .subtitle {
      margin: 0;
      font-size: 13px;
      color: var(--muted);
    }

    /* 控制栏 */
    .panel {
      width: 100%;
      max-width: 860px;
      background: var(--paper);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 14px;
      box-shadow: var(--shadow);
      margin-bottom: 14px;
    }

    .theme-tabs {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      justify-content: center;
      margin-bottom: 12px;
    }

    .tab-btn {
      border: 1px solid var(--border);
      background: #fff;
      color: var(--ink);
      padding: 7px 14px;
      border-radius: 999px;
      font-size: 14px;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    .tab-btn:hover {
      border-color: var(--gold);
      transform: translateY(-1px);
    }

    .tab-btn.active {
      background: var(--red);
      color: #fff;
      border-color: var(--red);
      box-shadow: 0 4px 12px rgba(182, 54, 40, 0.25);
    }

    .controls {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      padding-top: 10px;
      border-top: 1px dashed var(--border);
    }

    .control-group {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 8px;
    }

    .btn {
      border: 1px solid var(--border);
      background: #fff;
      color: var(--ink);
      padding: 6px 12px;
      border-radius: 8px;
      font-size: 13px;
      cursor: pointer;
      transition: all 0.15s ease;
    }

    .btn:hover {
      background: #f3eadc;
    }

    .btn.primary {
      background: var(--ink);
      color: #fff;
      border-color: var(--ink);
    }

    .btn.primary:hover {
      background: #403833;
    }

    .select {
      border: 1px solid var(--border);
      background: #fff;
      color: var(--ink);
      padding: 6px 10px;
      border-radius: 8px;
      font-size: 13px;
      cursor: pointer;
    }

    .stats {
      display: flex;
      align-items: center;
      gap: 14px;
      font-size: 13px;
      color: var(--muted);
    }

    .stats strong {
      color: var(--red);
      font-size: 15px;
    }

    /* 拼图主舞台 */
    .stage-card {
      width: 100%;
      max-width: 860px;
      background: var(--paper);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 16px;
      box-shadow: var(--shadow);
      position: relative;
      overflow: hidden;
    }

    #stage {
      position: relative;
      width: 100%;
      min-height: 620px;
      touch-action: none;
    }

    #board {
      position: relative;
      margin: 0 auto;
      border: 2px solid var(--gold);
      border-radius: 10px;
      background: #efe6d5;
      box-shadow: inset 0 0 24px rgba(43, 37, 34, 0.08);
      overflow: visible;
    }

    #ghost {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      border-radius: 8px;
      opacity: 0.16;
      pointer-events: none;
      transition: opacity 0.25s ease;
    }

    #ghost.peek {
      opacity: 0.72;
    }

    .tray-label {
      text-align: center;
      margin-top: 16px;
      font-size: 12px;
      color: var(--muted);
      letter-spacing: 1px;
    }

    #tray {
      margin-top: 8px;
      width: 100%;
      height: 220px;
      border-radius: 12px;
      background: rgba(223, 211, 190, 0.28);
      border: 1px dashed var(--gold);
    }

    .piece {
      position: absolute;
      cursor: grab;
      touch-action: none;
      filter: drop-shadow(0 5px 8px rgba(0, 0, 0, 0.22));
      transition: filter 0.15s ease;
    }

    .piece.dragging {
      cursor: grabbing;
      filter: drop-shadow(0 12px 16px rgba(0, 0, 0, 0.34));
    }

    .piece.locked {
      cursor: default;
      pointer-events: none;
      filter: none;
    }

    /* 过关非遗科普弹窗 */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(25, 20, 18, 0.62);
      backdrop-filter: blur(4px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 9999;
    }

    .modal-backdrop.open {
      display: flex;
      animation: fadeIn 0.25s ease;
    }

    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }

    .modal {
      background: var(--paper);
      border: 2px solid var(--gold);
      border-radius: 18px;
      max-width: 500px;
      width: 100%;
      overflow: hidden;
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.35);
      animation: popUp 0.3s cubic-bezier(0.2, 0.9, 0.3, 1.1);
    }

    @keyframes popUp {
      from { transform: translateY(20px) scale(0.95); opacity: 0; }
      to { transform: translateY(0) scale(1); opacity: 1; }
    }

    .modal-header {
      background: linear-gradient(135deg, var(--red), var(--red-dark));
      color: #fff8ee;
      padding: 16px 20px;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .modal-header h2 {
      margin: 0;
      font-size: 20px;
      letter-spacing: 2px;
    }

    .badge {
      background: rgba(255, 255, 255, 0.18);
      padding: 4px 10px;
      border-radius: 999px;
      font-size: 12px;
    }

    .modal-body {
      padding: 18px 20px;
    }

    .modal-preview {
      display: flex;
      gap: 14px;
      align-items: center;
      margin-bottom: 14px;
    }

    .modal-preview img {
      width: 96px;
      height: 96px;
      border-radius: 10px;
      border: 1.5px solid var(--gold);
      object-fit: cover;
      flex-shrink: 0;
    }

    .meta-row {
      margin-bottom: 10px;
      font-size: 14px;
      line-height: 1.6;
    }

    .meta-label {
      display: inline-block;
      background: #efe4d0;
      color: var(--red-dark);
      font-weight: 700;
      font-size: 12px;
      padding: 2px 8px;
      border-radius: 4px;
      margin-right: 6px;
    }

    .modal-footer {
      padding: 0 20px 18px;
      display: flex;
      gap: 10px;
      justify-content: flex-end;
    }

    @media (max-width: 600px) {
      #tray { height: 240px; }
      .controls { justify-content: center; }
      .modal-preview { flex-direction: column; text-align: center; }
    }
  </style>
</head>
<body>
  <header>
    <div class="title-wrap">
      <span class="seal">非遗</span>
      <h1>拾艺寻纹 · AI拼图</h1>
    </div>
    <p class="subtitle">AI随机生成传统纹样咬合切片 · 拖动碎片还原非遗之美 · 拼毕解锁文化图鉴</p>
  </header>

  <section class="panel">
    <div class="theme-tabs" id="themeTabs"></div>
    <div class="controls">
      <div class="control-group">
        <select id="gridSelect" class="select" title="选择难度">
          <option value="3">简单模式 (3×3 · 9片)</option>
          <option value="4">进阶模式 (4×4 · 16片)</option>
          <option value="5">大师模式 (5×5 · 25片)</option>
        </select>
        <button class="btn primary" id="reshuffleBtn">AI重新随机切割</button>
        <button class="btn" id="peekBtn">按住看原图</button>
        <label class="btn" for="uploadInput" style="margin:0;">上传自定义图</label>
        <input id="uploadInput" type="file" accept="image/*" hidden />
      </div>
      <div class="stats">
        <span>进度：<strong id="progressText">0 / 9</strong></span>
        <span>用时：<strong id="timerText">00:00</strong></span>
      </div>
    </div>
  </section>

  <main class="stage-card">
    <div id="stage">
      <div id="board">
        <canvas id="ghost"></canvas>
      </div>
      <div class="tray-label">▲ 将下方碎片拖入上方画框，靠近正确位置将自动吸附 ▲</div>
      <div id="tray"></div>
    </div>
  </main>

  <!-- 拼图完成科普弹窗 -->
  <div class="modal-backdrop" id="resultModal">
    <div class="modal">
      <div class="modal-header">
        <h2 id="modalTitle">非遗图鉴解锁</h2>
        <span class="badge" id="modalTime">用时 00:00</span>
      </div>
      <div class="modal-body">
        <div class="modal-preview">
          <img id="modalImg" alt="非遗图案" />
          <div>
            <div class="meta-row"><span class="meta-label">年代</span><span id="modalEra"></span></div>
            <div class="meta-row"><span class="meta-label">寓意</span><span id="modalMeaning"></span></div>
          </div>
        </div>
        <div class="meta-row">
          <span class="meta-label">非遗知识点</span>
          <span id="modalKnowledge"></span>
        </div>
      </div>
      <div class="modal-footer">
        <button class="btn" id="closeModalBtn">留在当前</button>
        <button class="btn primary" id="nextThemeBtn">挑战下一项非遗</button>
      </div>
    </div>
  </div>

  <script>
    // ===================== 1. 五大非遗数据与知识库 =====================
    const HERITAGE_LIST = [
      {
        id: 'papercut',
        name: '剪纸',
        fullTitle: '中国传统剪纸 · 团花窗花',
        era: '起源于汉代（造纸术发明后），南北朝已见成熟实物，唐宋繁盛，明清普及民间。',
        meaning: '以对称团花与谐音纹样寄托纳福迎祥、驱邪避灾、岁岁平安与阖家团圆的美好祈愿。',
        knowledge: '2009年入选联合国教科文组织《人类非物质文化遗产代表作名录》。以剪刀或刻刀在纸上镂空创作，形成北方粗犷豪放、南方纤巧秀丽两大艺术风格。',
        draw: drawPaperCut
      },
      {
        id: 'porcelain',
        name: '青花瓷纹样',
        fullTitle: '景德镇青花瓷 · 缠枝莲纹',
        era: '萌芽于唐代，成熟于元代景德镇，明清时期达到艺术与工艺巅峰。',
        meaning: '缠枝莲象征生生不息、清廉高洁；如意云头寓意吉祥顺遂，白地蓝花尽显东方清雅气韵。',
        knowledge: '青花瓷属于高温釉下彩瓷，以含氧化钴的钴矿料在瓷坯上绘纹，罩透明釉后经约1300℃高温一次烧成，发色沉静典雅且永不褪色。',
        draw: drawPorcelain
      },
      {
        id: 'shadow',
        name: '皮影',
        fullTitle: '中国皮影戏 · 戏韵光影',
        era: '相传始于西汉，兴于唐宋，盛于明清，被誉为世界上最早的“光影电影”。',
        meaning: '方寸幕布演绎忠孝节义与神话传奇，寄托百姓惩恶扬善、祈福禳灾的精神寄托。',
        knowledge: '2011年入选人类非遗代表作名录。多选用牛皮、驴皮经刮、磨、刻、染、缀等二十余道工序制成，融合雕刻、绘画、戏曲与操偶技艺。',
        draw: drawShadowPuppet
      },
      {
        id: 'opera',
        name: '脸谱',
        fullTitle: '京剧脸谱 · 忠义红脸',
        era: '源于唐代“代面”与宋元杂剧涂面，随清代徽班进京与京剧成型而系统化。',
        meaning: '以色彩定忠奸——红忠（关羽）、黑直（包拯）、白奸（曹操）、蓝勇、金神，一眼辨明人物性格。',
        knowledge: '京剧脸谱运用夸张、对称与写意构图，分整脸、三块瓦脸、十字门脸等谱式，是“寓褒贬、别善恶”的经典戏曲视觉符号体系。',
        draw: drawOperaMask
      },
      {
        id: 'batik',
        name: '苗族蜡染',
        fullTitle: '苗族蜡染 · 靛蓝蝶纹',
        era: '可追溯至秦汉时期的西南“点蜡慢”，唐宋盛行，在贵州丹寨、安顺等地代代相传。',
        meaning: '蝴蝶纹象征苗族创世始祖“蝴蝶妈妈”，涡纹（窝妥纹）寓意家族绵延与自然共生，被称作“穿在身上的史书”。',
        knowledge: '2006年列入首批国家级非遗名录。以铜蜡刀蘸蜂蜡在白布绘纹，浸染天然靛蓝后沸水脱蜡，蜡裂渗色形成的天然“冰纹”是其灵魂特征。',
        draw: drawMiaoBatik
      }
    ];

    // ===================== 2. 程序化绘制五大非遗纹样 =====================
    function drawPaperCut(ctx, s) {
      // 宣纸底色
      ctx.fillStyle = '#f8f1e1';
      ctx.fillRect(0, 0, s, s);

      // 朱红底盘与外框剪纸
      const cx = s / 2, cy = s / 2;
      ctx.fillStyle = '#c42b23';
      ctx.beginPath();
      ctx.roundRect(s * 0.05, s * 0.05, s * 0.9, s * 0.9, 18);
      ctx.fill();

      // 四角回纹镂空
      ctx.strokeStyle = '#f8f1e1';
      ctx.lineWidth = s * 0.014;
      ctx.strokeRect(s * 0.09, s * 0.09, s * 0.82, s * 0.82);

      // 八瓣对称团花（镂空效果）
      ctx.save();
      ctx.translate(cx, cy);
      for (let i = 0; i < 8; i++) {
        ctx.save();
        ctx.rotate((Math.PI * 2 / 8) * i);

        // 大花瓣镂空
        ctx.fillStyle = '#f8f1e1';
        ctx.beginPath();
        ctx.moveTo(0, -s * 0.09);
        ctx.quadraticCurveTo(s * 0.13, -s * 0.22, 0, -s * 0.37);
        ctx.quadraticCurveTo(-s * 0.13, -s * 0.22, 0, -s * 0.09);
        ctx.fill();

        // 花瓣内红芯（锯齿剪纸感）
        ctx.fillStyle = '#c42b23';
        ctx.beginPath();
        ctx.moveTo(0, -s * 0.14);
        ctx.quadraticCurveTo(s * 0.06, -s * 0.23, 0, -s * 0.31);
        ctx.quadraticCurveTo(-s * 0.06, -s * 0.23, 0, -s * 0.14);
        ctx.fill();

        // 祥云小孔
        ctx.fillStyle = '#f8f1e1';
        ctx.beginPath();
        ctx.arc(0, -s * 0.22, s * 0.022, 0, Math.PI * 2);
        ctx.fill();

        // 瓣间柳叶纹
        ctx.rotate(Math.PI / 8);
        ctx.beginPath();
        ctx.ellipse(0, -s * 0.34, s * 0.018, s * 0.055, 0, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      }

      // 中心喜字/菱形团心
      ctx.fillStyle = '#f8f1e1';
      ctx.beginPath();
      ctx.arc(0, 0, s * 0.085, 0, Math.PI * 2);
      ctx.fill();

      ctx.fillStyle = '#c42b23';
      ctx.beginPath();
      for (let i = 0; i < 8; i++) {
        const a = (Math.PI * 2 / 8) * i;
        const r = i % 2 === 0 ? s * 0.062 : s * 0.032;
        ctx[i === 0 ? 'moveTo' : 'lineTo'](Math.cos(a) * r, Math.sin(a) * r);
      }
      ctx.closePath();
      ctx.fill();
      ctx.restore();
    }

    function drawPorcelain(ctx, s) {
      const cx = s / 2, cy = s / 2;
      // 釉面微青白底
      const grad = ctx.createRadialGradient(cx, cy, s * 0.05, cx, cy, s * 0.65);
      grad.addColorStop(0, '#ffffff');
      grad.addColorStop(1, '#e6eef5');
      ctx.fillStyle = grad;
      ctx.fillRect(0, 0, s, s);

      const cobalt = '#173d7a';
      const cobaltLight = '#3c68ad';

      // 同心青花弦纹
      [0.46, 0.43, 0.31, 0.29].forEach((r, idx) => {
        ctx.strokeStyle = idx % 2 === 0 ? cobalt : cobaltLight;
        ctx.lineWidth = idx === 0 ? s * 0.015 : s * 0.007;
        ctx.beginPath();
        ctx.arc(cx, cy, s * r, 0, Math.PI * 2);
        ctx.stroke();
      });

      // 外圈莲瓣与缠枝卷草
      ctx.save();
      ctx.translate(cx, cy);
      for (let i = 0; i < 12; i++) {
        ctx.save();
        ctx.rotate((Math.PI * 2 / 12) * i);

        // 如意云头莲瓣
        ctx.strokeStyle = cobalt;
        ctx.lineWidth = s * 0.009;
        ctx.fillStyle = i % 2 === 0 ? 'rgba(23, 61, 122, 0.14)' : 'rgba(60, 104, 173, 0.08)';
        ctx.beginPath();
        ctx.moveTo(-s * 0.075, -s * 0.31);
        ctx.bezierCurveTo(-s * 0.09, -s * 0.42, s * 0.09, -s * 0.42, s * 0.075, -s * 0.31);
        ctx.closePath();
        ctx.fill();
        ctx.stroke();

        // 卷草叶
        ctx.fillStyle = cobalt;
        ctx.beginPath();
        ctx.arc(0, -s * 0.36, s * 0.018, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      }

      // 中心宝相花
      for (let i = 0; i < 8; i++) {
        ctx.save();
        ctx.rotate((Math.PI * 2 / 8) * i);
        ctx.fillStyle = cobalt;
        ctx.beginPath();
        ctx.moveTo(0, -s * 0.06);
        ctx.bezierCurveTo(s * 0.1, -s * 0.12, s * 0.08, -s * 0.26, 0, -s * 0.27);
        ctx.bezierCurveTo(-s * 0.08, -s * 0.26, -s * 0.1, -s * 0.12, 0, -s * 0.06);
        ctx.fill();

        ctx.fillStyle = '#eef4fa';
        ctx.beginPath();
        ctx.ellipse(0, -s * 0.17, s * 0.025, s * 0.055, 0, 0, Math.PI * 2);
        ctx.fill();
        ctx.restore();
      }

      // 花蕊
      ctx.fillStyle = cobalt;
      ctx.beginPath();
      ctx.arc(0, 0, s * 0.065, 0, Math.PI * 2);
      ctx.fill();
      ctx.fillStyle = '#ffffff';
      for (let i = 0; i < 6; i++) {
        const a = (Math.PI * 2 / 6) * i;
        ctx.beginPath();
        ctx.arc(Math.cos(a) * s * 0.035, Math.sin(a) * s * 0.035, s * 0.01, 0, Math.PI * 2);
        ctx.fill();
      }
      ctx.restore();
    }

    function drawShadowPuppet(ctx, s) {
      // 暖光幕布背景
      const bg = ctx.createRadialGradient(s * 0.5, s * 0.45, s * 0.05, s * 0.5, s * 0.5, s * 0.72);
      bg.addColorStop(0, '#fff4d4');
      bg.addColorStop(0.7, '#ebd09b');
      bg.addColorStop(1, '#b8844c');
      ctx.fillStyle = bg;
      ctx.fillRect(0, 0, s, s);

      // 舞台帷幕边
      ctx.fillStyle = '#4a2319';
      ctx.fillRect(0, 0, s, s * 0.08);
      ctx.fillRect(0, s * 0.92, s, s * 0.08);

      // 剪影武生/旦角人物（镂空彩绘皮影风）
      ctx.save();
      ctx.translate(s * 0.5, s * 0.53);

      // 背后靠旗（四面旗帜）
      const flagAngles = [-0.65, -0.35, 0.35, 0.65];
      flagAngles.forEach((ang, idx) => {
        ctx.save();
        ctx.rotate(ang);
        ctx.strokeStyle = '#2d1c16';
        ctx.lineWidth = s * 0.012;
        ctx.beginPath();
        ctx.moveTo(0, -s * 0.05);
        ctx.lineTo(0, -s * 0.38);
        ctx.stroke();

        ctx.fillStyle = idx % 2 === 0 ? 'rgba(186, 42, 30, 0.88)' : 'rgba(28, 118, 86, 0.88)';
        ctx.beginPath();
        ctx.moveTo(0, -s * 0.38);
        ctx.lineTo(s * 0.13, -s * 0.32);
        ctx.lineTo(0, -s * 0.24);
        ctx.closePath();
        ctx.fill();
        ctx.stroke();
        ctx.restore();
      });

      // 戏服袍身（彩绘镂空）
      ctx.fillStyle = 'rgba(176, 38, 28, 0.92)';
      ctx.strokeStyle = '#1f1614';
      ctx.lineWidth = s * 0.012;
      ctx.beginPath();
      ctx.moveTo(-s * 0.16, -s * 0.04);
      ctx.lineTo(s * 0.16, -s * 0.04);
      ctx.lineTo(s * 0.24, s * 0.32);
      ctx.lineTo(-s * 0.24, s * 0.32);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      // 袍身绿色云肩与金色镂空花纹
      ctx.fillStyle = 'rgba(30, 116, 86, 0.92)';
      ctx.beginPath();
      ctx.moveTo(-s * 0.22, -s * 0.04);
      ctx.quadraticCurveTo(0, s * 0.12, s * 0.22, -s * 0.04);
      ctx.lineTo(s * 0.14, -s * 0.12);
      ctx.lineTo(-s * 0.14, -s * 0.12);
      ctx.closePath();
      ctx.fill();
      ctx.stroke();

      // 镂空透光点（皮影经典透光孔）
      ctx.fillStyle = '#fff3cf';
      for (let i = -2; i <= 2; i++) {
        ctx.beginPath();
        ctx.arc(i * s * 0.065, s * 0.18, s * 0.018, 0, Math.PI * 2);
        ctx.fill();
      }
      ctx.beginPath();
      ctx.arc(0, s * 0.09, s * 0.032, 0, Math.PI * 2);
      ctx.fill();

      // 侧面头饰与脸部轮廓
      ctx.fillStyle = '#241815';
      ctx.beginPath();
      ctx.arc(0, -s * 0.2, s * 0.095, 0, Math.PI * 2);
      ctx.fill();
      ctx.fillStyle = '#f8e6c2';
      ctx.beginPath();
      ctx.arc(s * 0.025, -s * 0.19, s * 0.055, 0, Math.PI * 2);
      ctx.fill();

      // 凤冠/翎子装饰
      ctx.strokeStyle = '#d9982b';
      ctx.lineWidth = s * 0.012;
      ctx.beginPath();
      ctx.moveTo(-s * 0.04, -s * 0.28);
      ctx.quadraticCurveTo(-s * 0.26, -s * 0.42, -s * 0.32, -s * 0.22);
      ctx.moveTo(s * 0.04, -s * 0.28);
      ctx.quadraticCurveTo(s * 0.26, -s * 0.42, s * 0.32, -s * 0.22);
      ctx.stroke();

      // 操偶竹签
      ctx.strokeStyle = 'rgba(45, 28, 22, 0.45)';
      ctx.lineWidth = s * 0.008;
      ctx.beginPath();
      ctx.moveTo(0, s * 0.1);
      ctx.lineTo(0, s * 0.45);
      ctx.stroke();
      ctx.restore();
    }

    function drawOperaMask(ctx, s) {
      const cx = s / 2, cy = s / 2;
      // 暗金祥云底
      ctx.fillStyle = '#1f1c24';
      ctx.fillRect(0, 0, s, s);

      ctx.strokeStyle = 'rgba(216, 174, 92, 0.35)';
      ctx.lineWidth = s * 0.012;
      ctx.strokeRect(s * 0.06, s * 0.06, s * 0.88, s * 0.88);

      ctx.save();
      ctx.translate(cx, cy);

      // 脸型轮廓（红忠脸谱）
      ctx.fillStyle = '#c9261e';
      ctx.strokeStyle = '#f2c972';
      ctx.lineWidth = s * 0.015;
      ctx.beginPath();
      ctx.moveTo(0, -s * 0.38);
      ctx.bezierCurveTo(s * 0.34, -s * 0.38, s * 0.35, s * 0.08, s * 0.22, s * 0.29);
      ctx.quadraticCurveTo(0, s * 0.43, -s * 0.22, s * 0.29);
      ctx.bezierCurveTo(-s * 0.35, s * 0.08, -s * 0.34, -s * 0.38, 0, -s * 0.38);
      ctx.fill();
      ctx.stroke();

      // 对称眉眼与颊纹
      [-1, 1].forEach(dir => {
        ctx.save();
        ctx.scale(dir, 1);

        // 白色眼窝底
        ctx.fillStyle = '#fbf7ee';
        ctx.beginPath();
        ctx.moveTo(s * 0.04, -s * 0.03);
        ctx.quadraticCurveTo(s * 0.16, -s * 0.15, s * 0.25, -s * 0.06);
        ctx.quadraticCurveTo(s * 0.16, s * 0.04, s * 0.04, -s * 0.03);
        ctx.fill();

        // 墨黑丹凤眼眶与卧蚕眉
        ctx.fillStyle = '#141316';
        ctx.beginPath();
        ctx.moveTo(s * 0.04, -s * 0.11);
        ctx.quadraticCurveTo(s * 0.16, -s * 0.24, s * 0.28, -s * 0.14);
        ctx.quadraticCurveTo(s * 0.18, -s * 0.15, s * 0.05, -s * 0.06);
        ctx.closePath();
        ctx.fill();

        // 瞳孔
        ctx.beginPath();
        ctx.ellipse(s * 0.14, -s * 0.05, s * 0.035, s * 0.02, -0.2, 0, Math.PI * 2);
        ctx.fill();

        // 金色法令纹
        ctx.strokeStyle = '#f2c972';
        ctx.lineWidth = s * 0.016;
        ctx.beginPath();
        ctx.moveTo(s * 0.06, s * 0.06);
        ctx.quadraticCurveTo(s * 0.2, s * 0.12, s * 0.18, s * 0.25);
        ctx.stroke();

        // 黑色髯口/腮纹
        ctx.strokeStyle = '#141316';
        ctx.lineWidth = s * 0.018;
        ctx.beginPath();
        ctx.moveTo(s * 0.08, s * 0.16);
        ctx.quadraticCurveTo(s * 0.16, s * 0.28, s * 0.05, s * 0.34);
        ctx.stroke();
        ctx.restore();
      });

      // 额心金色火焰纹
      ctx.fillStyle = '#f2c972';
      ctx.beginPath();
      ctx.moveTo(0, -s * 0.33);
      ctx.quadraticCurveTo(s * 0.06, -s * 0.24, 0, -s * 0.16);
      ctx.quadraticCurveTo(-s * 0.06, -s * 0.24, 0, -s * 0.33);
      ctx.fill();

      // 鼻梁与嘴部
      ctx.fillStyle = '#fbf7ee';
      ctx.beginPath();
      ctx.moveTo(0, -s * 0.06);
      ctx.lineTo(s * 0.045, s * 0.08);
      ctx.lineTo(-s * 0.045, s * 0.08);
      ctx.closePath();
      ctx.fill();

      ctx.fillStyle = '#141316';
      ctx.beginPath();
      ctx.arc(0, s * 0.2, s * 0.06, 0, Math.PI, false);
      ctx.fill();
      ctx.restore();
    }

    function drawMiaoBatik(ctx, s) {
      // 靛蓝染布底色
      ctx.fillStyle = '#1c3563';
      ctx.fillRect(0, 0, s, s);

      // 模拟蜡染天然“冰纹”裂隙
      ctx.strokeStyle = 'rgba(218, 232, 248, 0.22)';
      ctx.lineWidth = 1.4;
      for (let i = 0; i < 28; i++) {
        let x = ((i * 73) % 100) / 100 * s;
        let y = ((i * 41) % 100) / 100 * s;
        ctx.beginPath();
        ctx.moveTo(x, y);
        for (let k = 0; k < 4; k++) {
          x += Math.sin(i + k * 2.1) * s * 0.09;
          y += Math.cos(i * 1.3 + k) * s * 0.09;
          ctx.lineTo(x, y);
        }
        ctx.stroke();
      }

      const cx = s / 2, cy = s / 2;
      ctx.strokeStyle = '#f3f7fb';
      ctx.fillStyle = '#f3f7fb';

      // 几何菱形外框
      ctx.lineWidth = s * 0.012;
      ctx.strokeRect(s * 0.07, s * 0.07, s * 0.86, s * 0.86);
      ctx.setLineDash([s * 0.015, s * 0.015]);
      ctx.strokeRect(s * 0.11, s * 0.11, s * 0.78, s * 0.78);
      ctx.setLineDash([]);

      // 中心苗族“蝴蝶妈妈”图腾
      ctx.save();
      ctx.translate(cx, cy);
      [-1, 1].forEach(dir => {
        ctx.save();
        ctx.scale(dir, 1);

        // 上翅
        ctx.lineWidth = s * 0.012;
        ctx.beginPath();
        ctx.moveTo(s * 0.03, -s * 0.02);
        ctx.bezierCurveTo(s * 0.16, -s * 0.34, s * 0.38, -s * 0.22, s * 0.26, -s * 0.01);
        ctx.closePath();
        ctx.stroke();

        // 翅内涡纹（窝妥纹）
        ctx.beginPath();
        for (let t = 0; t < Math.PI * 3.5; t += 0.2) {
          const r = t * s * 0.006;
          const px = s * 0.17 + Math.cos(t) * r;
          const py = -s * 0.12 + Math.sin(t) * r;
          ctx[t === 0 ? 'moveTo' : 'lineTo'](px, py);
        }
        ctx.stroke();

        // 下翅
        ctx.beginPath();
        ctx.moveTo(s * 0.03, s * 0.03);
        ctx.bezierCurveTo(s * 0.26, s * 0.05, s * 0.3, s * 0.28, s * 0.09, s * 0.22);
        ctx.closePath();
        ctx.stroke();

        // 点蜡圆点装饰
        [[0.15, 0.13], [0.22, -0.06], [0.1, -0.19]].forEach(([px, py]) => {
          ctx.beginPath();
          ctx.arc(s * px, s * py, s * 0.016, 0, Math.PI * 2);
          ctx.fill();
        });

        // 触须
        ctx.beginPath();
        ctx.moveTo(s * 0.02, -s * 0.13);
        ctx.quadraticCurveTo(s * 0.08, -s * 0.28, s * 0.15, -s * 0.28);
        ctx.stroke();
        ctx.restore();
      });

      // 蝶身
      ctx.beginPath();
      ctx.ellipse(0, 0, s * 0.032, s * 0.15, 0, 0, Math.PI * 2);
      ctx.fill();

      // 四角太阳花点缀
      [[-0.31, -0.31], [0.31, -0.31], [-0.31, 0.31], [0.31, 0.31]].forEach(([px, py]) => {
        ctx.beginPath();
        ctx.arc(s * px, s * py, s * 0.038, 0, Math.PI * 2);
        ctx.stroke();
        ctx.beginPath();
        ctx.arc(s * px, s * py, s * 0.014, 0, Math.PI * 2);
        ctx.fill();
      });
      ctx.restore();
    }

    // ===================== 3. 轻量化 Web Audio 音效 =====================
    let audioCtx = null;
    function playTone(freq, duration = 0.09, type = 'sine', vol = 0.12) {
      try {
        if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();
        osc.type = type;
        osc.frequency.setValueAtTime(freq, audioCtx.currentTime);
        gain.gain.setValueAtTime(vol, audioCtx.currentTime);
        gain.gain.exponentialRampToValueAtTime(0.001, audioCtx.currentTime + duration);
        osc.connect(gain);
        gain.connect(audioCtx.destination);
        osc.start();
        osc.stop(audioCtx.currentTime + duration);
      } catch (e) {}
    }

    function playWinChime() {
      [523.25, 659.25, 783.99, 1046.5].forEach((f, i) => {
        setTimeout(() => playTone(f, 0.22, 'triangle', 0.14), i * 95);
      });
    }

    // ===================== 4. 核心拼图引擎（AI随机凹凸切割 + 拖拽吸附） =====================
    let currentThemeIdx = 0;
    let customImage = null;
    let gridSize = 3;
    let boardSize = 360;
    let pieces = [];
    let solvedCount = 0;
    let zCounter = 10;
    let startTime = 0;
    let timerId = null;

    const sourceCanvas = document.createElement('canvas');
    const stageEl = document.getElementById('stage');
    const boardEl = document.getElementById('board');
    const ghostCanvas = document.getElementById('ghost');
    const trayEl = document.getElementById('tray');
    const themeTabsEl = document.getElementById('themeTabs');
    const progressText = document.getElementById('progressText');
    const timerText = document.getElementById('timerText');
    const modalBackdrop = document.getElementById('resultModal');

    // 初始化主题按钮
    function renderTabs() {
      themeTabsEl.innerHTML = '';
      HERITAGE_LIST.forEach((item, idx) => {
        const btn = document.createElement('button');
        btn.className = 'tab-btn' + (idx === currentThemeIdx && !customImage ? ' active' : '');
        btn.textContent = item.name;
        btn.onclick = () => {
          customImage = null;
          currentThemeIdx = idx;
          renderTabs();
          initGame();
        };
        themeTabsEl.appendChild(btn);
      });
    }

    // 绘制对称凹凸拼图边（严格数学咬合，无缝隙）
    function traceJigsawEdge(ctx, x1, y1, x2, y2, sign) {
      if (sign === 0) {
        ctx.lineTo(x2, y2);
        return;
      }
      const dx = x2 - x1;
      const dy = y2 - y1;
      const len = Math.hypot(dx, dy);
      const ux = dx / len, uy = dy / len;
      const nx = dy / len, ny = -dx / len; // 顺时针外法线
      const tab = len * 0.2 * sign;

      const pt = (t, n) => [x1 + dx * t + nx * n, y1 + dy * t + ny * n];

      ctx.lineTo(...pt(0.35, 0));
      ctx.bezierCurveTo(...pt(0.38, -tab * 0.2), ...pt(0.30, tab * 0.95), ...pt(0.50, tab * 0.95));
      ctx.bezierCurveTo(...pt(0.70, tab * 0.95), ...pt(0.62, -tab * 0.2), ...pt(0.65, 0));
      ctx.lineTo(x2, y2);
    }

    function createPiecePath(ctx, w, h, pad, edges) {
      ctx.beginPath();
      ctx.moveTo(pad, pad);
      traceJigsawEdge(ctx, pad, pad, pad + w, pad, edges.top);
      traceJigsawEdge(ctx, pad + w, pad, pad + w, pad + h, edges.right);
      traceJigsawEdge(ctx, pad + w, pad + h, pad, pad + h, edges.bottom);
      traceJigsawEdge(ctx, pad, pad + h, pad, pad, edges.left);
      ctx.closePath();
    }

    function formatTime(sec) {
      const m = String(Math.floor(sec / 60)).padStart(2, '0');
      const s = String(sec % 60).padStart(2, '0');
      return `${m}:${s}`;
    }

    function startTimer() {
      clearInterval(timerId);
      startTime = Date.now();
      timerText.textContent = '00:00';
      timerId = setInterval(() => {
        const sec = Math.floor((Date.now() - startTime) / 1000);
        timerText.textContent = formatTime(sec);
      }, 500);
    }

    function initGame() {
      // 清理旧碎片
      stageEl.querySelectorAll('.piece').forEach(el => el.remove());
      pieces = [];
      solvedCount = 0;
      zCounter = 10;

      // 自适应画板尺寸
      const maxW = Math.min(stageEl.clientWidth - 16, 400);
      boardSize = Math.max(260, Math.floor(maxW / gridSize) * gridSize);
      boardEl.style.width = boardSize + 'px';
      boardEl.style.height = boardSize + 'px';

      // 生成完整非遗原图（高分辨率 600×600）
      const hiRes = 600;
      sourceCanvas.width = hiRes;
      sourceCanvas.height = hiRes;
      const sctx = sourceCanvas.getContext('2d');
      if (customImage) {
        // 居中裁切为正方形
        const minSide = Math.min(customImage.width, customImage.height);
        const sx = (customImage.width - minSide) / 2;
        const sy = (customImage.height - minSide) / 2;
        sctx.drawImage(customImage, sx, sy, minSide, minSide, 0, 0, hiRes, hiRes);
      } else {
        HERITAGE_LIST[currentThemeIdx].draw(sctx, hiRes);
      }

      // 绘制底图水印参考
      ghostCanvas.width = boardSize;
      ghostCanvas.height = boardSize;
      ghostCanvas.getContext('2d').drawImage(sourceCanvas, 0, 0, boardSize, boardSize);

      // AI 随机生成凹凸咬合矩阵
      const hEdges = Array.from({ length: gridSize - 1 }, () =>
        Array.from({ length: gridSize }, () => (Math.random() > 0.5 ? 1 : -1))
      );
      const vEdges = Array.from({ length: gridSize }, () =>
        Array.from({ length: gridSize - 1 }, () => (Math.random() > 0.5 ? 1 : -1))
      );

      const pieceW = boardSize / gridSize;
      const pieceH = boardSize / gridSize;
      const pad = Math.ceil(pieceW * 0.28);

      // 计算托盘散落区域
      const trayTop = trayEl.offsetTop;
      const trayLeft = trayEl.offsetLeft;
      const trayW = trayEl.clientWidth;
      const trayH = trayEl.clientHeight;

      const boardLeft = boardEl.offsetLeft;
      const boardTop = boardEl.offsetTop;

      // 生成每块碎片 Canvas
      for (let r = 0; r < gridSize; r++) {
        for (let c = 0; c < gridSize; c++) {
          const edges = {
            top: r === 0 ? 0 : -hEdges[r - 1][c],
            bottom: r === gridSize - 1 ? 0 : hEdges[r][c],
            left: c === 0 ? 0 : -vEdges[r][c - 1],
            right: c === gridSize - 1 ? 0 : vEdges[r][c]
          };

          const canvas = document.createElement('canvas');
          canvas.width = Math.ceil(pieceW + pad * 2);
          canvas.height = Math.ceil(pieceH + pad * 2);
          canvas.className = 'piece';

          const ctx = canvas.getContext('2d');
          ctx.save();
          createPiecePath(ctx, pieceW, pieceH, pad, edges);
          ctx.clip();

          // 将原图对应区域映射到当前碎片
          ctx.drawImage(
            sourceCanvas,
            0, 0, hiRes, hiRes,
            pad - c * pieceW, pad - r * pieceH, boardSize, boardSize
          );
          ctx.restore();

          // 碎片轮廓描边，增强立体切口质感
          createPiecePath(ctx, pieceW, pieceH, pad, edges);
          ctx.strokeStyle = 'rgba(255, 250, 240, 0.72)';
          ctx.lineWidth = 1.6;
          ctx.stroke();

          // 目标吸附坐标（相对于 stage）
          const targetX = boardLeft + c * pieceW - pad;
          const targetY = boardTop + r * pieceH - pad;

          // 随机打散在下方碎片区
          const maxRandX = Math.max(10, trayW - canvas.width);
          const maxRandY = Math.max(10, trayH - canvas.height);
          const startX = trayLeft + Math.random() * maxRandX;
          const startY = trayTop + Math.random() * maxRandY;

          canvas.style.left = startX + 'px';
          canvas.style.top = startY + 'px';
          canvas.style.zIndex = ++zCounter;

          const pieceObj = {
            el: canvas,
            x: startX,
            y: startY,
            targetX,
            targetY,
            locked: false
          };bindDrag(pieceObj, pieceW);
          pieces.push(pieceObj);
          stageEl.appendChild(canvas);
        }
      }

      updateProgress();
      startTimer();
    }

    function bindDrag(piece, pieceW) {
      let dragging = false;
      let offsetX = 0;
      let offsetY = 0;

      piece.el.addEventListener('pointerdown', (e) => {
        if (piece.locked) return;
        dragging = true;
        piece.el.setPointerCapture(e.pointerId);
        piece.el.classList.add('dragging');
        piece.el.style.zIndex = ++zCounter;

        const stageRect = stageEl.getBoundingClientRect();
        offsetX = e.clientX - stageRect.left - piece.x;
        offsetY = e.clientY - stageRect.top - piece.y;
      });

      piece.el.addEventListener('pointermove', (e) => {
        if (!dragging || piece.locked) return;
        const stageRect = stageEl.getBoundingClientRect();
        piece.x = e.clientX - stageRect.left - offsetX;
        piece.y = e.clientY - stageRect.top - offsetY;

        // 限制不拖出舞台太远
        piece.x = Math.max(-40, Math.min(stageEl.clientWidth - piece.el.width + 40, piece.x));
        piece.y = Math.max(-20, Math.min(stageEl.clientHeight - piece.el.height + 20, piece.y));

        piece.el.style.left = piece.x + 'px';
        piece.el.style.top = piece.y + 'px';
      });

      const endDrag = () => {
        if (!dragging) return;
        dragging = false;
        piece.el.classList.remove('dragging');

        // 判定是否靠近正确位置 -> 自动吸附
        const dist = Math.hypot(piece.x - piece.targetX, piece.y - piece.targetY);
        const snapThreshold = Math.max(24, pieceW * 0.28);

        if (dist <= snapThreshold) {
          piece.x = piece.targetX;
          piece.y = piece.targetY;
          piece.el.style.left = piece.x + 'px';
          piece.el.style.top = piece.y + 'px';
          piece.el.style.zIndex = 2;
          piece.el.classList.add('locked');
          piece.locked = true;
          solvedCount++;
          playTone(620, 0.08, 'sine', 0.14);
          updateProgress();

          if (solvedCount === pieces.length) {
            onPuzzleComplete();
          }
        }
      };

      piece.el.addEventListener('pointerup', endDrag);
      piece.el.addEventListener('pointercancel', endDrag);
    }function updateProgress() {
      progressText.textContent = `${solvedCount} / ${gridSize * gridSize}`;
    }

    function onPuzzleComplete() {
      clearInterval(timerId);
      playWinChime();

      const item = HERITAGE_LIST[currentThemeIdx];
      document.getElementById('modalTitle').textContent = customImage ? '自定义非遗纹样 · 拼图完成' : item.fullTitle;
      document.getElementById('modalTime').textContent = '用时 ' + timerText.textContent;
      document.getElementById('modalImg').src = sourceCanvas.toDataURL('image/png');
      document.getElementById('modalEra').textContent = customImage ? '由你上传的专属非遗藏品' : item.era;
      document.getElementById('modalMeaning').textContent = customImage ? '每一幅传统纹样都承载着先民对自然与生活的美好祝愿。' : item.meaning;
      document.getElementById('modalKnowledge').textContent = customImage ? '你可以切换上方五大内置非遗主题（剪纸、青花瓷、皮影、脸谱、苗族蜡染）解锁完整文化图鉴。' : item.knowledge;

      setTimeout(() => modalBackdrop.classList.add('open'), 320);
    }

    // ===================== 5. 交互按钮绑定 =====================
    document.getElementById('gridSelect').addEventListener('change', (e) => {
      gridSize = Number(e.target.value);
      initGame();
    });

    document.getElementById('reshuffleBtn').addEventListener('click', () => {
      playTone(440, 0.06, 'triangle', 0.08);
      initGame();
    });const peekBtn = document.getElementById('peekBtn');
    const showPeek = () => ghostCanvas.classList.add('peek');
    const hidePeek = () => ghostCanvas.classList.remove('peek');
    peekBtn.addEventListener('pointerdown', showPeek);
    peekBtn.addEventListener('pointerup', hidePeek);
    peekBtn.addEventListener('pointerleave', hidePeek);

    // 上传自定义非遗图片
    document.getElementById('uploadInput').addEventListener('change', (e) => {
      const file = e.target.files[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = (ev) => {
        const img = new Image();
        img.onload = () => {
          customImage = img;
          renderTabs();
          initGame();
        };
        img.src = ev.target.result;
      };
      reader.readAsDataURL(file);
    });

    document.getElementById('closeModalBtn').addEventListener('click', () => {
      modalBackdrop.classList.remove('open');
    });

    document.getElementById('nextThemeBtn').addEventListener('click', () => {
      modalBackdrop.classList.remove('open');
      customImage = null;
      currentThemeIdx = (currentThemeIdx + 1) % HERITAGE_LIST.length;
      renderTabs();
      initGame();
    });

    // 启动游戏
    renderTabs();
    initGame();
  </script>
</body>
</html>
