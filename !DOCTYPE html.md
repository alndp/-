<!DOCTYPE html>  
<html lang="zh-CN">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0">  
    <title>手机界面 - 优化消息</title>  
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">  
    <style>  
        * {  
            margin: 0;  
            padding: 0;  
            box-sizing: border-box;  
            font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;  
            -webkit-tap-highlight-color: transparent;  
            -webkit-user-select: none;  
            user-select: none;  
            touch-action: manipulation;  
        }  
          
        body {  
            background: #f5f5f7;  
            color: #333;  
            min-height: 100vh;  
            overflow-x: hidden;  
            display: flex;  
            flex-direction: column;  
            padding-bottom: 80px;  
        }  
          
        /* 内容区域样式 */  
        .content-section {  
            display: none;  
            padding: 20px;  
            min-height: calc(100vh - 80px);  
            animation: fadeIn 0.5s ease;  
            background: #fff;  
            padding-top: 60px; /* 为状态栏留出空间 */  
        }  
          
        .content-section.active {  
            display: block;  
        }  
          
        .app-grid {  
            display: grid;  
            grid-template-columns: repeat(4, 1fr);  
            gap: 20px;  
            padding: 20px 0;  
        }  
          
        .app-icon {  
            display: flex;  
            flex-direction: column;  
            align-items: center;  
            padding: 15px 10px;  
            border-radius: 15px;  
            background: rgba(255,255,255,0.7);  
            transition: all 0.3s;  
            cursor: pointer;  
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);  
            border: 1px solid rgba(0,0,0,0.05);  
        }  
          
        .app-icon:hover {  
            background: rgba(255,255,255,0.9);  
            transform: translateY(-5px);  
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);  
        }  
          
        .app-icon i {  
            font-size: 24px;  
            margin-bottom: 10px;  
            color: #333;  
        }  
          
        .app-icon span {  
            font-size: 12px;  
            color: #333;  
        }  
          
        .notification {  
            background: rgba(255,255,255,0.7);  
            border-radius: 15px;  
            padding: 15px;  
            margin: 15px 0;  
            display: flex;  
            align-items: center;  
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);  
            border: 1px solid rgba(0,0,0,0.05);  
        }  
          
        .notification i {  
            font-size: 20px;  
            margin-right: 15px;  
            color: #333;  
        }  
          
        .notification-content h3 {  
            font-size: 16px;  
            margin-bottom: 5px;  
            color: #333;  
        }  
          
        .notification-content p {  
            font-size: 14px;  
            color: #666;  
        }  
          
        .section-title {  
            font-size: 24px;  
            margin: 20px 0 15px;  
            color: #333;  
        }  
          
        /* 底部导航栏样式 */  
        .bottom-nav {  
            position: fixed;  
            bottom: 0;  
            left: 0;  
            width: 100%;  
            background: rgba(255, 255, 255, 0.95);  
            backdrop-filter: blur(10px);  
            display: flex;  
            justify-content: space-around;  
            padding: 10px 0;  
            z-index: 1000;  
            border-top: 1px solid rgba(0,0,0,0.1);  
        }  
          
        .nav-btn {  
            background: none;  
            border: none;  
            color: #8a8a8e;  
            padding: 10px;  
            cursor: pointer;  
            display: flex;  
            flex-direction: column;  
            align-items: center;  
            transition: all 0.3s;  
            border-radius: 10px;  
            width: 20%;  
            position: relative;  
        }  
          
        .nav-btn i {  
            font-size: 20px;  
            margin-bottom: 5px;  
        }  
          
        .nav-btn span {  
            font-size: 12px;  
        }  
          
        .nav-btn.active, .nav-btn:hover {  
            color: #000;  
        }  
          
        .nav-btn.active::after {  
            content: '';  
            position: absolute;  
            top: -5px;  
            width: 5px;  
            height: 5px;  
            background: #000;  
            border-radius: 50%;  
        }  
          
        /* 动画效果 */  
        @keyframes fadeIn {  
            from { opacity: 0; transform: translateY(10px); }  
            to { opacity: 1; transform: translateY(0); }  
        }  
          
        /* 状态栏样式 */  
        .status-bar {  
            display: flex;  
            justify-content: space-between;  
            padding: 10px 20px;  
            background: rgba(255,255,255,0.7);  
            position: fixed;  
            top: 0;  
            left: 0;  
            width: 100%;  
            z-index: 1001;  
            backdrop-filter: blur(5px);  
            border-bottom: 1px solid rgba(0,0,0,0.1);  
            height: 50px;  
        }  
          
        .status-left {  
            display: flex;  
            align-items: center;  
            color: #333;  
            font-weight: 600;  
        }  
          
        .status-right {  
            display: flex;  
            align-items: center;  
        }  
          
        .status-item {  
            margin-left: 10px;  
            font-size: 14px;  
            color: #333;  
        }  
          
        /* 聊天界面样式 */  
        .chat-header {  
            display: flex;  
            align-items: center;  
            padding: 10px 15px; /* 减少内边距 */  
            border-bottom: 1px solid rgba(0,0,0,0.1);  
            background: rgba(255,255,255,0.9);  
            position: sticky;  
            top: 0;  
            z-index: 10;  
            height: 60px; /* 固定高度 */  
        }  
          
        .back-btn {  
            background: none;  
            border: none;  
            font-size: 18px;  
            margin-right: 15px;  
            cursor: pointer;  
            color: #333;  
        }  
          
        .chat-contact {  
            display: flex;  
            align-items: center;  
            flex: 1;  
        }  
          
        .chat-contact-name {  
            font-weight: 600;  
            font-size: 16px;  
        }  
          
        .add-character-btn {  
            background: none;  
            border: none;  
            font-size: 20px;  
            color: #4cc9f0;  
            cursor: pointer;  
            padding: 5px;  
            border-radius: 50%;  
            width: 40px;  
            height: 40px;  
            display: flex;  
            align-items: center;  
            justify-content: center;  
        }  
          
        .add-character-btn:hover {  
            background: rgba(76, 201, 240, 0.1);  
        }  
          
        .chat-messages-container {  
            padding: 15px;  
            height: calc(100vh - 140px); /* 调整高度 */  
            overflow-y: auto;  
        }  
          
        .message {  
            margin-bottom: 15px;  
            padding: 10px 15px;  
            border-radius: 18px;  
            max-width: 80%;  
            position: relative;  
            animation: fadeIn 0.3s ease;  
        }  
          
        .message-sent {  
            background: #4cc9f0;  
            color: white;  
            margin-left: auto;  
            border-bottom-right-radius: 5px;  
        }  
          
        .message-received {  
            background: #f0f0f0;  
            color: #333;  
            border-bottom-left-radius: 5px;  
        }  
          
        .message-time {  
            font-size: 11px;  
            opacity: 0.7;  
            margin-top: 5px;  
            text-align: right;  
        }  
          
        .message-received .message-time {  
            text-align: left;  
        }  
          
        .chat-input-container {  
            display: flex;  
            padding: 10px 15px;  
            background: rgba(255,255,255,0.9);  
            border-top: 1px solid rgba(0,0,0,0.1);  
            position: fixed;  
            bottom: 80px;  
            width: 100%;  
        }  
          
        .chat-input {  
            flex: 1;  
            padding: 12px 15px;  
            border: 1px solid rgba(0,0,0,0.1);  
            border-radius: 20px;  
            font-size: 14px;  
            outline: none;  
        }  
          
        .send-btn {  
            background: #4cc9f0;  
            color: white;  
            border: none;  
            width: 40px;  
            height: 40px;  
            border-radius: 50%;  
            margin-left: 10px;  
            cursor: pointer;  
            display: flex;  
            align-items: center;  
            justify-content: center;  
        }  
          
        .send-btn:disabled {  
            background: #ccc;  
            cursor: not-allowed;  
        }  
          
        /* 添加人设模态框 */  
        .modal-overlay {  
            position: fixed;  
            top: 0;  
            left: 0;  
            width: 100%;  
            height: 100%;  
            background: rgba(0,0,0,0.5);  
            display: flex;  
            align-items: center;  
            justify-content: center;  
            z-index: 2000;  
            display: none;  
        }  
          
        .modal-overlay.active {  
            display: flex;  
        }  
          
        .character-modal {  
            background: white;  
            border-radius: 15px;  
            width: 90%;  
            max-width: 500px;  
            padding: 20px;  
            box-shadow: 0 10px 30px rgba(0,0,0,0.2);  
        }  
          
        .modal-header {  
            display: flex;  
            justify-content: space-between;  
            align-items: center;  
            margin-bottom: 20px;  
            padding-bottom: 15px;  
            border-bottom: 1px solid rgba(0,0,0,0.1);  
        }  
          
        .modal-title {  
            font-size: 18px;  
            font-weight: 600;  
        }  
          
        .close-modal {  
            background: none;  
            border: none;  
            font-size: 20px;  
            cursor: pointer;  
            color: #666;  
        }  
          
        .form-group {  
            margin-bottom: 15px;  
        }  
          
        .form-group label {  
            display: block;  
            margin-bottom: 5px;  
            font-weight: 600;  
            color: #333;  
        }  
          
        .form-group input, .form-group textarea, .form-group select {  
            width: 100%;  
            padding: 10px;  
            border: 1px solid rgba(0,0,0,0.1);  
            border-radius: 8px;  
            background: rgba(255,255,255,0.9);  
            font-size: 14px;  
        }  
          
        .form-group textarea {  
            height: 100px;  
            resize: vertical;  
        }  
          
        .form-group input:focus, .form-group textarea:focus, .form-group select:focus {  
            outline: none;  
            border-color: #4cc9f0;  
        }  
          
        .btn {  
            background: #4cc9f0;  
            color: white;  
            border: none;  
            padding: 10px 15px;  
            border-radius: 8px;  
            cursor: pointer;  
            font-size: 14px;  
            font-weight: 600;  
            transition: background 0.3s;  
            width: 100%;  
            margin-top: 10px;  
        }  
          
        .btn:hover {  
            background: #3aa8d0;  
        }  
          
        /* API配置样式 */  
        .api-config {  
            padding: 20px;  
            background: rgba(255,255,255,0.7);  
            border-radius: 15px;  
            margin: 20px 0;  
            box-shadow: 0 2px 8px rgba(0,0,0,0.05);  
            border: 1px solid rgba(0,0,0,0.05);  
        }  
          
        .config-title {  
            font-size: 18px;  
            margin-bottom: 15px;  
            color: #333;  
        }  
          
        .model-status {  
            margin-top: 10px;  
            padding: 10px;  
            border-radius: 8px;  
            background: #f0f0f0;  
            font-size: 14px;  
        }  
          
        .status-success {  
            background: #d4edda;  
            color: #155724;  
        }  
          
        .status-error {  
            background: #f8d7da;  
            color: #721c24;  
        }  
          
        .status-loading {  
            background: #fff3cd;  
            color: #856404;  
        }  
          
        /* 响应式设计 */  
        @media (max-width: 768px) {  
            .app-grid {  
                grid-template-columns: repeat(3, 1fr);  
            }  
        }  
          
        @media (max-width: 480px) {  
            .app-grid {  
                grid-template-columns: repeat(2, 1fr);  
            }  
              
            .chat-messages-container {  
                height: calc(100vh - 140px);  
            }  
        }  
    </style>  
</head>  
<body>  
    <!-- 状态栏 -->  
    <div class="status-bar">  
        <div class="status-left">  
            <span id="current-time">14:30</span>  
        </div>  
        <div class="status-right">  
            <span class="status-item"><i class="fas fa-signal"></i></span>  
            <span class="status-item"><i class="fas fa-wifi"></i></span>  
            <span class="status-item"><i class="fas fa-battery-three-quarters"></i></span>  
        </div>  
    </div>  
      
    <!-- 主屏幕内容 -->  
    <section id="home" class="content-section active">  
        <h2 class="section-title">主屏幕</h2>  
          
        <div class="app-grid">  
            <div class="app-icon" onclick="showSection('messages')">  
                <i class="fas fa-message"></i>  
                <span>消息</span>  
            </div>  
            <div class="app-icon" onclick="showSection('sms')">  
                <i class="fas fa-comment-alt"></i>  
                <span>短信</span>  
            </div>  
            <div class="app-icon">  
                <i class="fas fa-wallet"></i>  
                <span>钱包</span>  
            </div>  
            <div class="app-icon">  
                <i class="fas fa-store"></i>  
                <span>商店</span>  
            </div>  
            <div class="app-icon">  
                <i class="fas fa-phone"></i>  
                <span>电话</span>  
            </div>  
            <div class="app-icon">  
                <i class="fas fa-camera"></i>  
                <span>相机</span>  
            </div>  
            <div class="app-icon">  
                <i class="fas fa-music"></i>  
                <span>音乐</span>  
            </div>  
            <div class="app-icon">  
                <i class="fas fa-map"></i>  
                <span>地图</span>  
            </div>  
            <div class="app-icon">  
                <i class="fas fa-cloud-sun"></i>  
                <span>天气</span>  
            </div>  
            <div class="app-icon">  
                <i class="fas fa-calendar"></i>  
                <span>日历</span>  
            </div>  
            <div class="app-icon">  
                <i class="fas fa-clock"></i>  
                <span>时钟</span>  
            </div>  
            <div class="app-icon">  
                <i class="fas fa-photo-video"></i>  
                <span>相册</span>  
            </div>  
        </div>  
          
        <h2 class="section-title">通知</h2>  
          
        <div class="notification">  
            <i class="fas fa-envelope"></i>  
            <div class="notification-content">  
                <h3>新消息</h3>  
                <p>您有2条未读消息</p>  
            </div>  
        </div>  
          
        <div class="notification">  
            <i class="fas fa-calendar-check"></i>  
            <div class="notification-content">  
                <h3>日程提醒</h3>  
                <p>下午3点有会议</p>  
            </div>  
        </div>  
    </section>  
      
    <!-- 消息应用 -->  
    <section id="messages" class="content-section">  
        <div class="chat-header">  
            <button class="back-btn" onclick="showSection('home')">  
                <i class="fas fa-arrow-left"></i>  
            </button>  
            <div class="chat-contact">  
                <div class="chat-contact-name">消息</div>  
            </div>  
            <button class="add-character-btn" id="add-character-btn">  
                <i class="fas fa-plus"></i>  
            </button>  
        </div>  
          
        <div class="chat-messages-container" id="messages-chat">  
            <!-- 消息内容将在这里显示 -->  
        </div>  
          
        <!-- 移除了聊天输入框 -->  
    </section>  
      
    <!-- 短信应用 -->  
    <section id="sms" class="content-section">  
        <div class="chat-header">  
            <button class="back-btn" onclick="showSection('home')">  
                <i class="fas fa-arrow-left"></i>  
            </button>  
            <div class="chat-contact">  
                <div class="chat-contact-name">短信</div>  
            </div>  
        </div>  
          
        <div class="chat-messages-container" id="sms-chat">  
            <div class="message message-received">  
                <div>短信功能暂未开放</div>  
                <div class="message-time">14:30</div>  
            </div>  
        </div>  
          
        <!-- 移除了聊天输入框 -->  
    </section>  
      
    <!-- 探索内容 -->  
    <section id="explore" class="content-section">  
        <h2 class="section-title">发现</h2>  
          
        <div class="app-grid">  
            <div class="app-icon">  
                <i class="fas fa-compass"></i>  
                <span>探索</span>  
            </div>  
            <div class="app-icon">  
                <i class="fas fa-newspaper"></i>  
                <span>新闻</span>  
            </div>  
            <div class="app-icon">  
                <i class="fas fa-gamepad"></i>  
                <span>游戏</span>  
            </div>  
            <div class="app-icon">  
                <i class="fas fa-video"></i>  
                <span>视频</span>  
            </div>  
        </div>  
          
        <h2 class="section-title">热门推荐</h2>  
          
        <div class="notification">  
            <i class="fas fa-star"></i>  
            <div class="notification-content">  
                <h3>今日精选</h3>  
                <p>探索最新功能和内容</p>  
            </div>  
        </div>  
    </section>  
      
    <!-- 个人资料内容 -->  
    <section id="profile" class="content-section">  
        <h2 class="section-title">个人资料</h2>  
          
        <div class="notification">  
            <i class="fas fa-user"></i>  
            <div class="notification-content">  
                <h3>用户信息</h3>  
                <p>用户名: DemoUser</p>  
            </div>  
        </div>  
          
        <div class="notification">  
            <i class="fas fa-cog"></i>  
            <div class="notification-content">  
                <h3>账户设置</h3>  
                <p>管理您的账户信息</p>  
            </div>  
        </div>  
    </section>  
      
    <!-- 设置内容 -->  
    <section id="settings" class="content-section">  
        <h2 class="section-title">设置</h2>  
          
        <div class="notification">  
            <i class="fas fa-wifi"></i>  
            <div class="notification-content">  
                <h3>网络设置</h3>  
                <p>管理Wi-Fi和移动数据</p>  
            </div>  
        </div>  
          
        <div class="notification">  
            <i class="fas fa-bell"></i>  
            <div class="notification-content">  
                <h3>通知设置</h3>  
                <p>自定义通知偏好</p>  
            </div>  
        </div>  
          
        <div class="notification">  
            <i class="fas fa-palette"></i>  
            <div class="notification-content">  
                <h3>显示设置</h3>  
                <p>调整屏幕和亮度</p>  
            </div>  
        </div>  
          
        <div class="notification">  
            <i class="fas fa-shield-alt"></i>  
            <div class="notification-content">  
                <h3>隐私设置</h3>  
                <p>管理应用权限</p>  
            </div>  
        </div>  
          
        <!-- API功能 -->  
        <div class="api-config">  
            <h2 class="section-title">API配置</h2>  
              
            <div class="config-title">配置API连接</div>  
            <div class="form-group">  
                <label for="api-url">反代地址:</label>  
                <input type="text" id="api-url" placeholder="https://api.example.com/v1/chat/completions">  
            </div>  
            <div class="form-group">  
                <label for="api-key">API密钥:</label>  
                <input type="password" id="api-key" placeholder="输入您的API密钥">  
            </div>  
            <div class="form-group">  
                <label for="model-select">选择模型:</label>  
                <select id="model-select">  
                    <option value="gpt-3.5-turbo">GPT-3.5 Turbo</option>  
                    <option value="gpt-4">GPT-4</option>  
                    <option value="claude-3-sonnet">Claude 3 Sonnet</option>  
                    <option value="custom">自定义模型</option>  
                </select>  
            </div>  
            <div class="form-group" id="custom-model-group" style="display: none;">  
                <label for="custom-model">自定义模型名称:</label>  
                <input type="text" id="custom-model" placeholder="输入自定义模型名称">  
            </div>  
            <button class="btn" id="connect-btn">连接模型</button>  
            <div class="model-status" id="model-status">未连接</div>  
        </div>  
    </section>  
      
    <!-- 添加人设模态框 -->  
    <div class="modal-overlay" id="character-modal-overlay">  
        <div class="character-modal">  
            <div class="modal-header">  
                <div class="modal-title">添加新角色</div>  
                <button class="close-modal" id="close-character-modal">  
                    <i class="fas fa-times"></i>  
                </button>  
            </div>  
            <div class="form-group">  
                <label for="character-name">角色名称:</label>  
                <input type="text" id="character-name" placeholder="输入角色名称">  
            </div>  
            <div class="form-group">  
                <label for="character-avatar">角色头像 (可选):</label>  
                <input type="text" id="character-avatar" placeholder="输入头像字符 (如: A, B, C)">  
            </div>  
            <div class="form-group">  
                <label for="character-description">角色描述:</label>  
                <textarea id="character-description" placeholder="描述角色的性格、背景等信息"></textarea>  
            </div>  
            <button class="btn" id="save-character">保存角色</button>  
        </div>  
    </div>  
      
    <!-- 底部导航栏 -->  
    <nav class="bottom-nav">  
        <button class="nav-btn active" data-target="home">  
            <i class="fas fa-home"></i>  
            <span>主页</span>  
        </button>  
        <button class="nav-btn" data-target="explore">  
            <i class="fas fa-compass"></i>  
            <span>发现</span>  
        </button>  
        <button class="nav-btn" data-target="profile">  
            <i class="fas fa-user"></i>  
            <span>个人</span>  
        </button>  
        <button class="nav-btn" data-target="settings">  
            <i class="fas fa-cog"></i>  
            <span>设置</span>  
        </button>  
    </nav>  
  
    <script>  
        // 防止双击放大  
        document.addEventListener('touchstart', function(event) {  
            if (event.touches.length > 1) {  
                event.preventDefault();  
            }  
        });  
          
        let lastTouchEnd = 0;  
        document.addEventListener('touchend', function(event) {  
            const now = (new Date()).getTime();  
            if (now - lastTouchEnd <= 300) {  
                event.preventDefault();  
            }  
            lastTouchEnd = now;  
        }, false);  
          
        // 显示指定部分  
        function showSection(sectionId) {  
            document.querySelectorAll('.content-section').forEach(section => {  
                section.classList.remove('active');  
            });  
            document.getElementById(sectionId).classList.add('active');  
              
            // 更新导航栏激活状态  
            document.querySelectorAll('.nav-btn').forEach(btn => {  
                btn.classList.remove('active');  
            });  
              
            if (sectionId === 'home') {  
                document.querySelector('.nav-btn[data-target="home"]').classList.add('active');  
            }  
        }  
          
        document.addEventListener('DOMContentLoaded', function() {  
            // 获取所有导航按钮  
            const navButtons = document.querySelectorAll('.nav-btn');  
              
            // 更新时间和日期  
            function updateDateTime() {  
                const now = new Date();  
                const hour = now.getHours().toString().padStart(2, '0');  
                const minute = now.getMinutes().toString().padStart(2, '0');  
                  
                document.getElementById('current-time').textContent = `${hour}:${minute}`;  
            }  
              
            // 初始更新时间  
            updateDateTime();  
            // 每秒更新时间  
            setInterval(updateDateTime, 1000);  
              
            // 为每个按钮添加点击事件  
            navButtons.forEach(button => {  
                button.addEventListener('click', function() {  
                    // 获取目标内容区域的ID  
                    const targetId = this.getAttribute('data-target');  
                      
                    // 移除所有按钮的active类  
                    navButtons.forEach(btn => {  
                        btn.classList.remove('active');  
                    });  
                      
                    // 为当前点击的按钮添加active类  
                    this.classList.add('active');  
                      
                    // 隐藏所有内容区域  
                    document.querySelectorAll('.content-section').forEach(section => {  
                        section.classList.remove('active');  
                    });  
                      
                    // 显示目标内容区域  
                    document.getElementById(targetId).classList.add('active');  
                });  
            });  
              
            // 消息应用功能  
            const addCharacterBtn = document.getElementById('add-character-btn');  
              
            // 添加人设模态框  
            const characterModal = document.getElementById('character-modal-overlay');  
            const closeCharacterModal = document.getElementById('close-character-modal');  
            const saveCharacter = document.getElementById('save-character');  
              
            // 打开添加人设模态框  
            addCharacterBtn.addEventListener('click', function() {  
                characterModal.classList.add('active');  
            });  
              
            // 关闭添加人设模态框  
            closeCharacterModal.addEventListener('click', function() {  
                characterModal.classList.remove('active');  
            });  
              
            // 保存角色  
            saveCharacter.addEventListener('click', function() {  
                const name = document.getElementById('character-name').value.trim();  
                const avatar = document.getElementById('character-avatar').value.trim() || '?';  
                const description = document.getElementById('character-description').value.trim();  
                  
                if (!name) {  
                    alert('请输入角色名称');  
                    return;  
                }  
                  
                // 清空聊天记录并添加欢迎消息  
                const messagesChat = document.getElementById('messages-chat');  
                messagesChat.innerHTML = '';  
                addMessage(messagesChat, 'received', `你好！我是${name}，有什么可以帮你的吗？`);  
                  
                // 关闭模态框  
                characterModal.classList.remove('active');  
                  
                // 清空表单  
                document.getElementById('character-name').value = '';  
                document.getElementById('character-avatar').value = '';  
                document.getElementById('character-description').value = '';  
            });  
              
            // API配置功能  
            const modelSelect = document.getElementById('model-select');  
            const customModelGroup = document.getElementById('custom-model-group');  
            const connectBtn = document.getElementById('connect-btn');  
            const modelStatus = document.getElementById('model-status');  
              
            modelSelect.addEventListener('change', function() {  
                if (this.value === 'custom') {  
                    customModelGroup.style.display = 'block';  
                } else {  
                    customModelGroup.style.display = 'none';  
                }  
            });  
              
            connectBtn.addEventListener('click', function() {  
                const apiUrl = document.getElementById('api-url').value;  
                const apiKey = document.getElementById('api-key').value;  
                const model = modelSelect.value === 'custom' ?   
                    document.getElementById('custom-model').value : modelSelect.value;  
                  
                if (!apiUrl || !apiKey) {  
                    modelStatus.textContent = '请填写完整的API配置信息';  
                    modelStatus.className = 'model-status status-error';  
                    return;  
                }  
                  
                modelStatus.textContent = '正在连接模型...';  
                modelStatus.className = 'model-status status-loading';  
                  
                // 模拟连接过程  
                setTimeout(() => {  
                    modelStatus.textContent = '模型连接成功！';  
                    modelStatus.className = 'model-status status-success';  
                }, 1500);  
            });  
              
            // 添加消息到聊天界面  
            function addMessage(container, type, text) {  
                const messageDiv = document.createElement('div');  
                messageDiv.className = `message message-${type}`;  
                  
                const now = new Date();  
                const time = `${now.getHours()}:${now.getMinutes().toString().padStart(2, '0')}`;  
                  
                messageDiv.innerHTML = `  
                    <div>${text}</div>  
                    <div class="message-time">${time}</div>  
                `;  
                  
                container.appendChild(messageDiv);  
                container.scrollTop = container.scrollHeight;  
            }  
        });  
    </script>  
</body>  
</html>  
  
