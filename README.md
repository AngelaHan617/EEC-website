<!DOCTYPE html>
<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ECIC 经济学社</title>
    <script src="https://cdn.jsdelivr.net/npm/@supabase/supabase-js@2"></script>
    <style>
        /* ===== 全局 ===== */
        * { margin:0; padding:0; box-sizing:border-box; scroll-behavior:smooth; }
        body { font-family:'Segoe UI','PingFang SC',Roboto,sans-serif; background:#f8fafc; color:#1e293b; line-height:1.6; }
        :root {
            --primary: #0f2b4b;
            --primary-light: #1a3f64;
            --gold: #d4af37;
            --gold-light: #f5edc0;
            --gold-hover: #b8962a;
            --gray-50: #f8fafc;
            --gray-100: #f1f5f9;
            --gray-200: #e2e8f0;
            --shadow: 0 10px 25px -5px rgba(0,0,0,0.08);
            --radius: 16px;
        }
        a { color:var(--primary); text-decoration:none; }
        .container { max-width:1200px; margin:0 auto; padding:0 24px; }

        /* ===== 导航 ===== */
        .navbar {
            position:sticky; top:0; z-index:100;
            background:rgba(15,43,75,0.92); backdrop-filter:blur(8px);
            border-bottom:2px solid var(--gold);
            padding:0 24px; display:flex; align-items:center; justify-content:space-between; flex-wrap:wrap; height:68px;
        }
        .navbar .logo { font-size:1.4rem; font-weight:700; color:#fff; display:flex; align-items:center; gap:8px; }
        .navbar .logo span { color:var(--gold); }
        .nav-links { display:flex; gap:8px; flex-wrap:wrap; list-style:none; align-items:center; }
        .nav-links a { color:#e2e8f0; padding:6px 14px; border-radius:30px; font-size:0.85rem; font-weight:500; transition:0.2s; }
        .nav-links a:hover { background:var(--gold); color:var(--primary); }
        .admin-trigger { background:var(--gold); color:var(--primary); font-weight:700; padding:6px 16px; border-radius:30px; cursor:pointer; border:none; font-size:0.85rem; }
        .admin-trigger:hover { background:#fff; }

        /* ===== 编辑工具栏 ===== */
        .edit-toolbar {
            background:var(--gold-light); padding:10px 24px; border-radius:var(--radius);
            margin:16px 0; display:none; flex-wrap:wrap; gap:12px; align-items:center;
            border:2px solid var(--gold);
        }
        .edit-toolbar.active { display:flex; }
        .edit-toolbar .btn-sm { padding:6px 16px; font-size:0.85rem; border-radius:30px; border:none; background:var(--primary); color:#fff; cursor:pointer; font-weight:500; transition:0.2s; }
        .edit-toolbar .btn-sm:hover { background:var(--primary-light); }
        .edit-toolbar .btn-sm.gold { background:var(--gold); color:var(--primary); }
        .edit-toolbar .btn-sm.gold:hover { background:var(--gold-hover); }
        .edit-toolbar .btn-sm.outline { background:transparent; border:2px solid var(--primary); color:var(--primary); }
        .edit-toolbar .btn-sm.outline:hover { background:var(--primary); color:#fff; }
        .edit-status { font-weight:500; color:var(--primary); margin-left:auto; }

        /* ===== 可编辑区域 ===== */
        .editable { transition:background 0.2s, box-shadow 0.2s; border-radius:4px; padding:4px 8px; margin:-4px -8px; }
        .editable:hover { background:rgba(212,175,55,0.15); box-shadow:0 0 0 2px rgba(212,175,55,0.3); }
        .editable:focus { outline:2px solid var(--gold); background:#fff; box-shadow:0 0 0 4px rgba(212,175,55,0.1); }

        /* ===== 通用板块 ===== */
        .section { padding:70px 0; border-bottom:1px solid var(--gray-200); }
        .section:last-child { border-bottom:none; }
        .section-title { font-size:2.2rem; font-weight:700; color:var(--primary); margin-bottom:12px; display:inline-block; position:relative; }
        .section-title::after { content:''; position:absolute; bottom:-6px; left:0; width:60%; height:4px; background:var(--gold); border-radius:4px; }
        .section-sub { color:#64748b; margin-bottom:40px; font-size:1.1rem; }
        .card-grid { display:grid; grid-template-columns:repeat(auto-fill,minmax(300px,1fr)); gap:28px; }
        .card { background:#fff; border-radius:var(--radius); padding:24px; box-shadow:var(--shadow); transition:transform 0.15s, box-shadow 0.2s; border:1px solid var(--gray-100); }
        .card:hover { transform:translateY(-4px); box-shadow:0 20px 30px -10px rgba(0,0,0,0.1); }

        /* ----- 公众号文章列表风格的活动卡片 ----- */
        .activity-card {
            text-align: left;
            padding: 20px 24px;
        }
        .activity-card .pub-date {
            font-size:0.8rem;
            color:#94a3b8;
            margin-bottom:6px;
            letter-spacing:0.5px;
            border-bottom:1px dashed var(--gray-200);
            padding-bottom:6px;
        }
        .activity-card .activity-title {
            font-size:1.3rem;
            font-weight:700;
            color:var(--primary);
            margin:8px 0 10px;
            line-height:1.4;
        }
        .activity-card .activity-summary {
            color:#475569;
            font-size:0.95rem;
            display:-webkit-box;
            -webkit-line-clamp:2;
            -webkit-box-orient:vertical;
            overflow:hidden;
            margin-bottom:12px;
        }
        .activity-card .read-more {
            color:var(--gold);
            font-weight:600;
            cursor:pointer;
            background:none;
            border:none;
            padding:0;
            font-size:0.9rem;
        }
        .activity-card .read-more:hover { text-decoration:underline; }

        .btn { background:var(--primary); color:#fff; border:none; padding:10px 28px; border-radius:40px; font-weight:600; cursor:pointer; transition:0.2s; font-size:0.95rem; }
        .btn:hover { background:var(--primary-light); }
        .btn-gold { background:var(--gold); color:var(--primary); }
        .btn-gold:hover { background:var(--gold-hover); }
        .btn-outline { background:transparent; border:2px solid var(--primary); color:var(--primary); }
        .btn-outline:hover { background:var(--primary); color:#fff; }
        input, textarea, select { width:100%; padding:12px 16px; border:1px solid var(--gray-200); border-radius:12px; font-size:1rem; transition:0.2s; background:#fff; }
        input:focus, textarea:focus, select:focus { outline:2px solid var(--gold); border-color:transparent; }
        .admin-panel { background:#fff; border-radius:var(--radius); padding:30px; margin-top:30px; box-shadow:var(--shadow); border-left:6px solid var(--gold); display:none; }
        .admin-panel.active { display:block; }
        .file-zone { border:2px dashed var(--gray-200); padding:30px; text-align:center; border-radius:var(--radius); transition:0.2s; cursor:pointer; background:var(--gray-50); }
        .file-zone:hover { border-color:var(--gold); background:var(--gold-light); }
        .tag { display:inline-block; padding:4px 14px; border-radius:30px; font-size:0.75rem; font-weight:600; }
        .tag-macro { background:#dbeafe; color:#1e3a8a; }
        .tag-micro { background:#fce7f3; color:#9d174d; }
        .tag-heritage { background:#d1fae5; color:#065f46; }

        /* ===== 关于我们 ===== */
        .about-hero { text-align:center; padding:20px 0 10px; }
        .about-hero .icon-badge { font-size:4.5rem; background:var(--primary); color:#fff; width:120px; height:120px; border-radius:50%; display:flex; align-items:center; justify-content:center; margin:0 auto 20px; box-shadow:0 15px 30px -8px rgba(15,43,75,0.3); border:4px solid var(--gold); }
        .about-hero h1 { font-size:3rem; color:var(--primary); }
        .about-hero h1 small { font-size:1.2rem; font-weight:400; color:var(--gold); display:block; }
        .about-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(200px,1fr)); gap:20px; margin:30px 0; }
        .about-item { background:#fff; padding:20px; border-radius:var(--radius); border-top:5px solid var(--gold); box-shadow:var(--shadow); }
        .org-chart { display:flex; flex-direction:column; align-items:center; gap:12px; margin:30px 0; padding:20px; background:#fff; border-radius:var(--radius); box-shadow:var(--shadow); }
        .org-row { display:flex; gap:40px; flex-wrap:wrap; justify-content:center; }
        .org-card { background:var(--gray-100); padding:12px 28px; border-radius:40px; font-weight:600; border:2px solid var(--gold); }
        .org-card small { font-weight:400; color:#475569; }

        /* ===== 留言模态框 ===== */
        .modal-overlay { position:fixed; inset:0; background:rgba(0,0,0,0.5); backdrop-filter:blur(4px); z-index:999; display:none; justify-content:center; align-items:center; padding:20px; }
        .modal-overlay.active { display:flex; }
        .modal-box { background:#fff; max-width:600px; width:100%; max-height:80vh; overflow-y:auto; padding:30px; border-radius:var(--radius); position:relative; box-shadow:0 30px 60px rgba(0,0,0,0.3); }
        .modal-close { position:sticky; top:0; float:right; background:var(--gray-200); border:none; width:36px; height:36px; border-radius:50%; font-size:1.4rem; cursor:pointer; }
        .comment-item { background:var(--gray-50); padding:12px 16px; border-radius:12px; margin-bottom:10px; border-left:4px solid var(--gold); }
        .comment-item .meta { font-size:0.8rem; color:#64748b; }

        /* ===== 响应式 ===== */
        @media (max-width:768px) {
            .navbar { height:auto; padding:12px 16px; flex-direction:column; gap:8px; }
            .nav-links { justify-content:center; }
            .section-title { font-size:1.8rem; }
            .about-hero h1 { font-size:2.2rem; }
            .org-row { gap:16px; }
            .edit-toolbar { flex-direction:column; align-items:stretch; }
            .edit-toolbar .edit-status { margin-left:0; }
        }
        .mt-20 { margin-top:20px; }
        .mb-20 { margin-bottom:20px; }
        .flex-between { display:flex; justify-content:space-between; align-items:center; flex-wrap:wrap; gap:12px; }
        .text-center { text-align:center; }
        .hidden { display:none; }
    </style>
</head>
<body>

    <!-- ===== 导航 ===== -->
    <nav class="navbar">
        <div class="logo">📈 EEC-ECIC <span>经济学社</span></div>
        <ul class="nav-links">
            <a href="#about">关于我们</a>
            <a href="#resources">资源共享</a>
            <a href="#activities">活动列表</a>
            <a href="#articles">经济学人分享</a>
            <a href="#feedback">反馈&可持续</a>
            <a href="#future">Future Plan</a>
            <button class="admin-trigger" onclick="toggleAdmin()">🔑 管理</button>
        </ul>
    </nav>

    <div class="container" style="padding-top:20px;">

        <!-- 编辑工具栏 -->
        <div class="edit-toolbar" id="editToolbar">
            <button class="btn-sm gold" onclick="toggleEditMode()">🖊️ 切换编辑模式</button>
            <button class="btn-sm" onclick="saveEdits()">💾 保存修改</button>
            <button class="btn-sm outline" onclick="exportHTML()">📤 导出修改后的HTML</button>
            <button class="btn-sm outline" onclick="resetToDefault()">↩️ 恢复默认</button>
            <span class="edit-status" id="editStatus">⚪ 编辑模式已关闭</span>
        </div>

        <!-- ===== 板块1：关于我们 ===== -->
        <section class="section" id="about">
            <div class="about-hero">
                <div class="icon-badge">📊</div>
                <h1 class="editable" contenteditable="false">ECIC Economics Club <small>Invest your impact · Don't Just Study. Just do it.</small></h1>
                <p class="editable" contenteditable="false" style="max-width:700px; margin:12px auto; font-size:1.2rem; color:#475569;">
                    一个集科研、信息分享与交流、公益实践于一体的可持续社团
                </p>
                <p class="editable" contenteditable="false" style="font-weight:500; color:var(--gold);">核心价值：We turn your ideas into tangible business outcomes.</p>
            </div>

            <div class="about-grid">
                <div class="about-item"><strong>🎯 主旨</strong><br><span class="editable" contenteditable="false">培养严谨的研究能力、数据分析能力和学术写作能力，产出可衡量的成果。</span></div>
                <div class="about-item"><strong>⚡ 性质</strong><br><span class="editable" contenteditable="false">学术型 · 实践型 · 跨学科 (经济/商科/心理/物理/数学/传媒等)</span></div>
                <div class="about-item"><strong>📣 口号</strong><br><span class="editable" contenteditable="false">Don't Just Study. Just do it.</span></div>
            </div>

            <h3 style="color:var(--primary); margin:30px 0 12px;">🏛️ 组织架构</h3>
            <div class="org-chart">
                <div class="org-card"><span class="editable" contenteditable="false">👩‍🎓 社长：韩蕊阳 Angela <small>(Rabbithanruiyang)</small></span></div>
                <div style="font-size:1.5rem; color:var(--gold);">⬇</div>
                <div class="org-card"><span class="editable" contenteditable="false">👩‍🎓 副社长：刘书妍 Jessie <small>(15201871387)</small></span></div>
            </div>
        </section>

        <!-- ===== 板块2：资源共享 ===== -->
        <section class="section" id="resources" style="background:var(--gray-50);">
            <div class="container">
                <h2 class="section-title">📂 资源共享</h2>
                <p class="section-sub">管理员上传文档 · 分类：宏观经济 / 微观经济</p>

                <!-- 资源共享上传面板（默认展开） -->
                <div class="admin-panel active" id="adminPanelResources" style="border-left-color:var(--gold);">
                    <h3>🔐 上传文件</h3>
                    <div style="display:flex; gap:12px; flex-wrap:wrap; margin:16px 0;">
                        <select id="fileCategory" style="width:auto; flex:1; min-width:150px;">
                            <option value="macro">📈 宏观经济</option>
                            <option value="micro">📉 微观经济</option>
                        </select>
                        <input type="file" id="fileInput" style="flex:2; min-width:200px;">
                        <button class="btn btn-gold" onclick="uploadFile()">⬆ 上传</button>
                    </div>
                    <div id="uploadStatus" style="margin-top:8px; font-weight:500;"></div>
                    <hr style="margin:24px 0;">
                    <h4>📋 已上传文件</h4>
                    <div id="fileList" style="display:flex; flex-direction:column; gap:8px; margin-top:12px;"></div>
                </div>

                <div id="publicFileList" class="card-grid" style="margin-top:20px;"></div>
            </div>
        </section>

        <!-- ===== 板块3：活动列表 ===== -->
        <section class="section" id="activities">
            <div class="container">
                <h2 class="section-title">📅 活动列表</h2>
                <p class="section-sub">过往活动回顾 · 点击“阅读全文”查看详情并留言</p>
                <div id="activityGrid" class="card-grid"></div>
            </div>
        </section>

        <!-- ===== 板块4：经济学人分享 ===== -->
        <section class="section" id="articles" style="background:var(--gray-50);">
            <div class="container">
                <h2 class="section-title">📰 经济学人分享</h2>
                <p class="section-sub">每周解读 · 感悟分享 · 管理员发布</p>

                <div class="admin-panel" id="adminPanelArticles">
                    <h3>✍️ 发布新文章</h3>
                    <input type="text" id="articleTitle" placeholder="文章标题" style="margin-bottom:12px;">
                    <textarea id="articleContent" rows="4" placeholder="文章内容（支持Markdown/纯文本）" style="margin-bottom:12px;"></textarea>
                    <button class="btn btn-gold" onclick="publishArticle()">📤 发布文章</button>
                    <hr style="margin:24px 0;">
                    <h4>📌 管理文章</h4>
                    <div id="adminArticleList"></div>
                </div>
                <div style="text-align:right; margin:12px 0;">
                    <button class="btn btn-outline" onclick="toggleAdmin()">⚙️ 切换管理面板</button>
                </div>
                <div id="articleGrid" class="card-grid" style="margin-top:20px;"></div>
            </div>
        </section>

        <!-- ===== 板块5：反馈 & 可持续 ===== -->
        <section class="section" id="feedback">
            <div class="container">
                <h2 class="section-title">📝 活动反馈 & 社团可持续化</h2>
                <div style="display:grid; grid-template-columns:1fr 1fr; gap:40px;">
                    <!-- 左：问卷 -->
                    <div>
                        <h3 style="color:var(--primary);">📋 活动反馈问卷</h3>
                        <div style="background:#fff; padding:24px; border-radius:var(--radius); box-shadow:var(--shadow);">
                            <div style="margin-bottom:16px;">
                                <label>⭐ 满意度评分 (1-5)</label>
                                <select id="feedbackRating"><option value="5">5 - 非常满意</option><option value="4">4 - 满意</option><option value="3">3 - 一般</option><option value="2">2 - 不满意</option><option value="1">1 - 非常不满意</option></select>
                            </div>
                            <div style="margin-bottom:16px;">
                                <label>👍 最满意的环节</label>
                                <input type="text" id="feedbackHighlights" placeholder="例如：嘉宾分享、小组讨论...">
                            </div>
                            <div style="margin-bottom:16px;">
                                <label>👎 需要改进的地方</label>
                                <input type="text" id="feedbackImprovements" placeholder="请提出宝贵建议...">
                            </div>
                            <div style="margin-bottom:16px;">
                                <label>💡 其他建议</label>
                                <textarea id="feedbackSuggestions" rows="2" placeholder="任何想说的话..."></textarea>
                            </div>
                            <div style="margin-bottom:16px;">
                                <label>🤝 是否愿意继续参与后续活动？</label>
                                <select id="feedbackWilling"><option value="true">✅ 愿意</option><option value="false">❌ 暂不考虑</option></select>
                            </div>
                            <button class="btn btn-gold" onclick="submitFeedback()">提交反馈</button>
                            <div id="feedbackStatus" style="margin-top:8px;"></div>
                        </div>
                    </div>
                    <!-- 右：可持续化 -->
                    <div>
                        <h3 style="color:var(--primary);">🌱 社团可持续化</h3>
                        <div style="background:#fff; padding:24px; border-radius:var(--radius); box-shadow:var(--shadow);">
                            <h4>📢 招新计划</h4>
                            <div style="background:var(--gold-light); padding:16px; border-radius:12px; margin-bottom:20px; border-left:4px solid var(--gold);">
                                <div class="editable" contenteditable="false">
                                    <strong>ECIC 2026 秋季招新</strong><br>
                                    招新时间：9月1日 - 9月15日<br>
                                    招新对象：全体在校学生 (不限专业)<br>
                                    报名方式：联系社长韩蕊阳 (Rabbithanruiyang) 或副社长刘书妍 (15201871387)<br>
                                    面试形式：线下面试 + 简短经济学兴趣交流<br>
                                    期待你的加入，一起 Invest your impact！
                                </div>
                            </div>
                            <h4>📄 传承文档 / SOP</h4>
                            <p style="font-size:0.9rem; color:#64748b;">管理员上传社团运营手册、活动策划模板等文件</p>
                            <div class="admin-panel" id="adminPanelHeritage" style="display:block; margin-top:10px; border-left-color:var(--primary);">
                                <input type="file" id="heritageFileInput">
                                <button class="btn btn-outline" onclick="uploadHeritage()" style="margin-top:8px;">📎 上传传承文档</button>
                                <div id="heritageUploadStatus" style="margin-top:6px;"></div>
                            </div>
                            <div id="heritageFileList" style="margin-top:16px;"></div>
                        </div>
                    </div>
                </div>
            </div>
        </section>

        <!-- ===== 板块6：Future Plan ===== -->
        <section class="section" id="future" style="background:var(--gray-50);">
            <div class="container">
                <h2 class="section-title">🚀 Future Plan</h2>
                <p class="section-sub">未来发展规划与活动预告</p>
                <div style="background:#fff; padding:40px; border-radius:var(--radius); box-shadow:var(--shadow); border-top:6px solid var(--gold);">
                    <div class="editable" contenteditable="false" style="font-size:1.2rem; line-height:1.8;">
                        🌟 <strong>跨学科联动</strong>：与人类行为研究社、Shanghai Student Film Production Club 等联合举办学术沙龙与创意工坊。<br><br>
                        📰 <strong>《经济学报》创刊</strong>：每学期发布 1-2 期经济学报，欢迎新闻学、传媒等专业同学加入编辑部。<br><br>
                        🎥 <strong>创意视频系列</strong>：推出“小猫经济学”趣味剪辑视频，用生动方式解读经济现象。<br><br>
                        🤝 <strong>外部合作</strong>：计划邀请在读商科大学生分享专业细分与职业规划，搭建校友与在校生的桥梁。<br><br>
                        🔄 <strong>活动预告</strong>：下一学期将启动“行为经济学：奶茶店排队现象研究”课题组，敬请关注！
                    </div>
                </div>
            </div>
        </section>

    </div>

    <!-- ===== 留言模态框 ===== -->
    <div class="modal-overlay" id="commentModal">
        <div class="modal-box">
            <button class="modal-close" onclick="closeModal()">✕</button>
            <h3 id="modalActivityTitle" style="margin-bottom:16px;">活动详情</h3>
            <div id="modalActivityFullContent" style="color:#1e293b; margin-bottom:20px; line-height:1.8; white-space:pre-wrap;"></div>
            <hr>
            <h4>💬 留言板</h4>
            <div id="modalComments" style="margin:16px 0; max-height:200px; overflow-y:auto;"></div>
            <div style="display:flex; gap:12px; flex-wrap:wrap;">
                <input type="text" id="commentUsername" placeholder="你的名字 (选填)" style="flex:1; min-width:100px;">
                <input type="text" id="commentContent" placeholder="写留言..." style="flex:3; min-width:200px;">
                <button class="btn btn-gold" onclick="submitComment()">发送</button>
            </div>
            <div id="commentStatus" style="margin-top:8px;"></div>
        </div>
    </div>

    <script>
        // ================================================================
        // 1. SUPABASE 配置（请替换为你的实际密钥）
        // ================================================================
        const SUPABASE_URL = 'https://你的项目.supabase.co';
        const SUPABASE_ANON_KEY = '你的anon密钥';
        const supabase = window.supabase.createClient(SUPABASE_URL, SUPABASE_ANON_KEY);
        const ADMIN_PASSWORD = 'admin123';
        let currentActivityId = null;

        // ================================================================
        // 2. 管理员面板切换（其他面板仍需要密码，资源共享面板已默认展开）
        // ================================================================
        function toggleAdmin() {
            // 只切换除资源共享面板外的其他管理面板
            const panels = document.querySelectorAll('.admin-panel:not(#adminPanelResources)');
            let anyVisible = false;
            panels.forEach(p => { if (p.classList.contains('active')) anyVisible = true; });
            if (!anyVisible) {
                const pwd = prompt('请输入管理员密码：');
                if (pwd !== ADMIN_PASSWORD) { alert('密码错误'); return; }
            }
            panels.forEach(p => p.classList.toggle('active'));
            if (panels[0]?.classList.contains('active') || panels[1]?.classList.contains('active')) {
                loadArticlesAdmin();
                loadHeritage();
            }
        }

        // ================================================================
        // 3. 编辑功能（可视化编辑器）
        // ================================================================
        let editMode = false;

        function generateEditKeys() {
            let index = 0;
            document.querySelectorAll('.editable').forEach(el => {
                if (!el.dataset.editKey) {
                    el.dataset.editKey = 'edit-' + (index++);
                }
            });
        }

        function loadEdits() {
            const saved = localStorage.getItem('ecic_edits');
            if (!saved) return;
            try {
                const edits = JSON.parse(saved);
                document.querySelectorAll('.editable').forEach(el => {
                    const key = el.dataset.editKey;
                    if (key && edits[key] !== undefined) {
                        el.innerHTML = edits[key];
                    }
                });
            } catch(e) {}
        }

        function saveEdits() {
            const edits = {};
            document.querySelectorAll('.editable').forEach(el => {
                const key = el.dataset.editKey;
                if (key) {
                    edits[key] = el.innerHTML;
                }
            });
            localStorage.setItem('ecic_edits', JSON.stringify(edits));
            document.getElementById('editStatus').innerHTML = '✅ 修改已保存到本地';
            setTimeout(() => { document.getElementById('editStatus').innerHTML = '💾 修改已保存'; }, 2000);
        }

        function toggleEditMode() {
            editMode = !editMode;
            document.querySelectorAll('.editable').forEach(el => {
                el.contentEditable = editMode ? 'true' : 'false';
            });
            document.getElementById('editToolbar').classList.toggle('active', editMode);
            document.getElementById('editStatus').innerHTML = editMode ? '🟢 编辑模式已开启 (点击文字即可修改)' : '⚪ 编辑模式已关闭';
        }

        function exportHTML() {
            const doctype = '<!DOCTYPE html>\n';
            const html = document.documentElement.outerHTML;
            const blob = new Blob([doctype + html], { type: 'text/html' });
            const url = URL.createObjectURL(blob);
            const a = document.createElement('a');
            a.href = url;
            a.download = 'index_modified.html';
            document.body.appendChild(a);
            a.click();
            document.body.removeChild(a);
            URL.revokeObjectURL(url);
        }

        function resetToDefault() {
            if (!confirm('确定要恢复默认内容吗？所有修改将丢失。')) return;
            localStorage.removeItem('ecic_edits');
            location.reload();
        }

        // ================================================================
        // 4. 文件上传 (资源共享)
        // ================================================================
        async function uploadFile() {
            const fileInput = document.getElementById('fileInput');
            const category = document.getElementById('fileCategory').value;
            const file = fileInput.files[0];
            if (!file) { alert('请选择文件'); return; }

            if (SUPABASE_URL === 'https://你的项目.supabase.co') {
                alert('⚠️ 请先替换代码中的 SUPABASE_URL 和 SUPABASE_ANON_KEY！');
                return;
            }

            const filePath = `resources/${Date.now()}_${file.name}`;
            const { data, error } = await supabase.storage.from('club-files').upload(filePath, file);
            if (error) {
                document.getElementById('uploadStatus').innerHTML = '❌ 上传失败: ' + error.message;
                console.error('上传错误:', error);
                return;
            }

            const { data: urlData } = supabase.storage.from('club-files').getPublicUrl(filePath);
            const publicUrl = urlData.publicUrl;

            const { error: dbError } = await supabase.from('files').insert({
                name: file.name,
                url: publicUrl,
                category: category,
                file_type: file.type
            });
            if (dbError) {
                alert('数据库记录失败: ' + dbError.message);
                return;
            }

            document.getElementById('uploadStatus').innerHTML = '✅ 上传成功！';
            fileInput.value = '';
            loadFiles();
        }

        async function loadFiles() {
            const { data, error } = await supabase.from('files').select('*').order('created_at', { ascending: false });
            if (error) {
                console.error('加载文件列表失败:', error);
                return;
            }
            // 公共展示
            const publicList = document.getElementById('publicFileList');
            const macro = data.filter(f => f.category === 'macro');
            const micro = data.filter(f => f.category === 'micro');
            publicList.innerHTML = '';
            const renderGroup = (items, label, cls) => {
                if (items.length === 0) return `<div class="card"><p style="color:#94a3b8;">暂无${label}文件</p></div>`;
                return items.map(f => `<div class="card"><span class="tag ${cls}">${label}</span> <a href="${f.url}" target="_blank" style="display:block; margin-top:8px; font-weight:500;">📄 ${f.name}</a></div>`).join('');
            };
            publicList.innerHTML = `
                <div style="grid-column:1/-1;"><h4 style="color:var(--primary);">📈 宏观经济</h4><div class="card-grid" style="margin-top:8px;">${renderGroup(macro, '宏观经济', 'tag-macro')}</div></div>
                <div style="grid-column:1/-1;"><h4 style="color:var(--primary);">📉 微观经济</h4><div class="card-grid" style="margin-top:8px;">${renderGroup(micro, '微观经济', 'tag-micro')}</div></div>
            `;
            // 管理员列表
            const list = document.getElementById('fileList');
            list.innerHTML = data.map(f => `<div style="display:flex; justify-content:space-between; background:var(--gray-50); padding:8px 12px; border-radius:8px; border:1px solid var(--gray-200);"><span>📄 ${f.name}</span><span class="tag ${f.category==='macro'?'tag-macro':'tag-micro'}">${f.category}</span></div>`).join('');
        }

        // ================================================================
        // 5. 传承文档
        // ================================================================
        async function uploadHeritage() {
            const input = document.getElementById('heritageFileInput');
            const file = input.files[0];
            if (!file) { alert('请选择文件'); return; }
            if (SUPABASE_URL === 'https://你的项目.supabase.co') {
                alert('⚠️ 请先替换代码中的 SUPABASE_URL 和 SUPABASE_ANON_KEY！');
                return;
            }
            const filePath = `heritage/${Date.now()}_${file.name}`;
            const { error } = await supabase.storage.from('club-files').upload(filePath, file);
            if (error) { document.getElementById('heritageUploadStatus').innerHTML = '❌ ' + error.message; return; }
            const { data: urlData } = supabase.storage.from('club-files').getPublicUrl(filePath);
            const { error: dbError } = await supabase.from('files').insert({
                name: file.name,
                url: urlData.publicUrl,
                category: 'heritage',
                file_type: file.type
            });
            if (dbError) { alert('记录失败: ' + dbError.message); return; }
            document.getElementById('heritageUploadStatus').innerHTML = '✅ 上传成功！';
            input.value = '';
            loadHeritage();
        }

        async function loadHeritage() {
            const { data, error } = await supabase.from('files').select('*').eq('category', 'heritage').order('created_at', { ascending: false });
            if (error) return;
            const container = document.getElementById('heritageFileList');
            container.innerHTML = data.map(f => `<div style="padding:8px 12px; background:var(--gray-50); border-radius:8px; margin-bottom:6px; border:1px solid var(--gray-200);"><span class="tag tag-heritage">SOP/传承</span> <a href="${f.url}" target="_blank">📄 ${f.name}</a></div>`).join('');
        }

        // ================================================================
        // 6. 活动 + 留言（包含默认活动 "Marching Forward"）
        // ================================================================
        // 定义默认活动数据
        const defaultActivity = {
            title: 'Marching Forward｜30分钟，读懂三代女性的困境与前行',
            date: '2026-06-15',
            description: '女性的成长，从来不是一条坦途。从传统束缚到现代觉醒，不同时代的她们，在人生选择里挣扎、妥协、突破，藏着不为人知的困境与力量。',
            full_content: `女性的成长，从来不是一条坦途。从传统束缚到现代觉醒，不同时代的她们，在人生选择里挣扎、妥协、突破，藏着不为人知的困境与力量。

为看见每一位女性的真实处境、探讨平等路上的现实难题，我们举办"模拟人生·她的前行"主题分享会，30分钟沉浸式体验+深度圆桌，串联三代女性人生，聚焦政策落地痛点，共赴一场关于理解与思考的对话。

一、模拟人生：穿越三代，读懂她的困境
"你会如何选择？"——当我们站在不同时代女性的人生路口，才能真正看见她们的无奈与挣扎。
活动第一板块，我们将参与者分为三组，每组领取专属时代身份卡，限时8分钟沉浸式阅读、讨论，深度代入三个关键时代的女性人生：
• 传统压抑时代：被家庭、礼教束缚，人生被预设，选择空间极小，自我意愿常被忽视
• 经济转型时代：物质开始丰富，女性踏入职场，却面临家庭责任与职业发展的双重压力
• 现代发展时代：看似拥有更多自由与选择，却仍要面对职场偏见、性别凝视、平衡困境等隐形枷锁
8分钟的身份代入，不是简单的角色扮演，而是一次换位思考的共情之旅。每组围绕身份卡信息，聚焦核心问题：这个时代的女性，最核心的困境是什么？从婚姻选择、职业机会、家庭责任、自我价值等角度梳理，还原真实的人生痛点。
讨论结束后，各组依次分享观点。有人感慨传统时代的身不由己，有人共情转型时代的左右为难，也有人共鸣现代时代的隐形压力。不同时代，困境不同，但"不被看见、不被理解、难以自主"的核心挣扎，始终相通。

二、圆桌深谈：直面现实，追问政策落地难题
当我们看清三代女性的共同困境，便会自然思考：如今已有不少维护女性权益的政策，为何"看起来很好，落地却很难"？
活动第二板块，围绕三大核心问题，结合第一环节梳理的困境，展开深度圆桌讨论，直击现实痛点：
1. 政策为什么"看起来很好，却落地很难"？
从权益保障到福利支持，很多政策初衷温暖、设计完善，但在实际推进中，却常常遭遇层层阻碍。讨论中，我们聚焦现实壁垒：执行流程繁琐、配套措施缺失、基层落实不到位、资源分配不均......政策的美好愿景，终究要面对现实的复杂考验，最终难以真正触达有需要的女性。
2. 父权观念，是怎样让政策失效的？
比流程和资源更难突破的，是根深蒂固的传统观念。即便有政策撑腰，"男主外女主内""女性要顾家""女性不够理性"等固有认知，仍在无形中束缚女性：职场中，女性被默认要承担更多家庭责任，晋升机会受限；家庭里，女性被要求优先牺牲自我，平衡一切；社会中，女性的选择常被指指点点......旧观念不改变，再好的政策，也会被无形消解，难以真正落地生效。
3. 如果观念不变，政策能真正保护女性吗？
这是最直击本质的追问。政策是外部的保障，而观念是内在的枷锁。当社会、家庭、甚至女性自身，仍被固有偏见束缚时，政策能提供的只是底线保护，却无法真正让女性获得平等的尊重、自主的选择、自由的成长。没有观念的同步前行，政策只能"治标"，难以"治本"；只有打破偏见、更新认知，才能让政策真正发挥价值，让女性真正拥有底气。

三、Marching Forward：她的前行，是所有人的前行
30分钟的活动，很短，却浓缩了三代女性的人生重量；讨论的问题，很现实，却关乎每一位女性的当下与未来。
Marching Forward，从来不是女性一个人的前行，而是我们所有人观念的前行。
女性的困境，从来不是个体的难题，而是时代与观念交织的结果；女性的成长，也从来不是孤军奋战，需要社会、家庭、每一个人的理解、尊重与支持。
愿我们都能在这场对话中，看见她人的不易，理解她人的选择；愿每一位女性，都能挣脱枷锁、打破偏见，被看见、被尊重、被真正平等对待；愿我们都能一起，大步向前，奔赴更平等、更包容、更温暖的未来。`
        };

        // 检查并插入默认活动（若数据库中没有活动）
        async function ensureDefaultActivity() {
            if (SUPABASE_URL === 'https://你的项目.supabase.co') return; // 未配置则不执行
            const { data, error } = await supabase.from('activities').select('id').limit(1);
            if (error) {
                console.warn('无法检查活动表，可能未创建表:', error);
                return;
            }
            if (data.length === 0) {
                // 插入默认活动
                const { error: insertError } = await supabase.from('activities').insert({
                    title: defaultActivity.title,
                    date: defaultActivity.date,
                    description: defaultActivity.description,
                    full_content: defaultActivity.full_content,
                    cover_image: null
                });
                if (insertError) {
                    console.error('插入默认活动失败:', insertError);
                } else {
                    console.log('✅ 已自动添加默认活动 "Marching Forward"');
                }
            }
        }

        async function loadActivities() {
            const { data, error } = await supabase.from('activities').select('*').order('created_at', { ascending: false });
            if (error) {
                console.error('加载活动失败:', error);
                return;
            }
            const grid = document.getElementById('activityGrid');
            if (data.length === 0) {
                grid.innerHTML = `<div class="card" style="grid-column:1/-1; text-align:center; color:#94a3b8;">暂无活动，请添加。</div>`;
                return;
            }
            grid.innerHTML = data.map(a => `
                <div class="card activity-card">
                    <div class="pub-date">📅 ${a.date || '待定'}</div>
                    <div class="activity-title">${a.title}</div>
                    <div class="activity-summary">${a.description || ''}</div>
                    <button class="read-more" onclick="openModal('${a.id}','${a.title}','${a.full_content || a.description || ''}')">阅读全文 →</button>
                </div>
            `).join('');
        }

        let modalActivityId = null;
        function openModal(id, title, fullContent) {
            modalActivityId = id;
            document.getElementById('modalActivityTitle').innerText = title;
            document.getElementById('modalActivityFullContent').innerText = fullContent || '暂无详细内容';
            document.getElementById('commentModal').classList.add('active');
            loadComments(id);
        }
        function closeModal() {
            document.getElementById('commentModal').classList.remove('active');
        }

        async function loadComments(activityId) {
            const { data, error } = await supabase.from('comments').select('*').eq('activity_id', activityId).order('created_at', { ascending: false });
            if (error) return;
            const container = document.getElementById('modalComments');
            container.innerHTML = data.map(c => `<div class="comment-item"><div class="meta">👤 ${c.username || '匿名同学'} · ${new Date(c.created_at).toLocaleString()}</div><div>${c.content}</div></div>`).join('');
        }

        async function submitComment() {
            const content = document.getElementById('commentContent').value.trim();
            if (!content) { alert('请写点内容'); return; }
            const username = document.getElementById('commentUsername').value.trim() || '匿名同学';
            const { error } = await supabase.from('comments').insert({
                activity_id: parseInt(modalActivityId),
                username: username,
                content: content
            });
            if (error) { document.getElementById('commentStatus').innerHTML = '❌ 发送失败'; return; }
            document.getElementById('commentStatus').innerHTML = '✅ 留言成功！';
            document.getElementById('commentContent').value = '';
            loadComments(modalActivityId);
        }

        // ================================================================
        // 7. 经济学人文章
        // ================================================================
        async function loadArticles() {
            const { data, error } = await supabase.from('articles').select('*').order('created_at', { ascending: false });
            if (error) return;
            const grid = document.getElementById('articleGrid');
            grid.innerHTML = data.map(a => `
                <div class="card">
                    <div style="display:flex; justify-content:space-between; color:#94a3b8; font-size:0.85rem;">
                        <span>📰 ${a.author || 'EEC-ECIC'}</span>
                        <span>${new Date(a.created_at).toLocaleDateString()}</span>
                    </div>
                    <h3 style="margin:8px 0;">${a.title}</h3>
                    <p style="color:#475569; display:-webkit-box; -webkit-line-clamp:3; -webkit-box-orient:vertical; overflow:hidden;">${a.content}</p>
                </div>
            `).join('');
        }

        async function publishArticle() {
            const title = document.getElementById('articleTitle').value.trim();
            const content = document.getElementById('articleContent').value.trim();
            if (!title || !content) { alert('标题和内容不能为空'); return; }
            const { error } = await supabase.from('articles').insert({ title, content, author: '管理员' });
            if (error) { alert('发布失败: ' + error.message); return; }
            document.getElementById('articleTitle').value = '';
            document.getElementById('articleContent').value = '';
            alert('✅ 文章发布成功！');
            loadArticles();
            loadArticlesAdmin();
        }

        async function loadArticlesAdmin() {
            const { data, error } = await supabase.from('articles').select('*').order('created_at', { ascending: false });
            if (error) return;
            const container = document.getElementById('adminArticleList');
            container.innerHTML = data.map(a => `<div style="display:flex; justify-content:space-between; padding:6px 0; border-bottom:1px solid var(--gray-200);"><span>${a.title}</span><span style="color:#94a3b8;">${new Date(a.created_at).toLocaleDateString()}</span></div>`).join('');
        }

        // ================================================================
        // 8. 问卷反馈
        // ================================================================
        async function submitFeedback() {
            const rating = parseInt(document.getElementById('feedbackRating').value);
            const highlights = document.getElementById('feedbackHighlights').value;
            const improvements = document.getElementById('feedbackImprovements').value;
            const suggestions = document.getElementById('feedbackSuggestions').value;
            const willing = document.getElementById('feedbackWilling').value === 'true';

            const { error } = await supabase.from('feedbacks').insert({
                rating, highlights, improvements, suggestions, willing_to_join: willing
            });
            if (error) { document.getElementById('feedbackStatus').innerHTML = '❌ 提交失败'; return; }
            document.getElementById('feedbackStatus').innerHTML = '✅ 感谢你的反馈！';
            document.getElementById('feedbackHighlights').value = '';
            document.getElementById('feedbackImprovements').value = '';
            document.getElementById('feedbackSuggestions').value = '';
        }

        // ================================================================
        // 9. 初始化
        // ================================================================
        window.onload = async function() {
            generateEditKeys();
            loadEdits();
            // 确保默认活动存在
            await ensureDefaultActivity();
            // 加载所有数据
            loadFiles();
            loadActivities();
            loadArticles();
            loadHeritage();
            loadArticlesAdmin();
            // 默认关闭编辑模式
            document.querySelectorAll('.editable').forEach(el => el.contentEditable = 'false');
        };

        document.getElementById('commentModal').addEventListener('click', function(e) {
            if (e.target === this) closeModal();
        });
    </script>

</body>
</html>
