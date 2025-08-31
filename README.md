# Atharvai
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Atharv.ai - AI Assistant</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <div class="app-container">
        <div class="sidebar">
            <div class="logo">
                <div class="logo-icon">A</div>
                <h1>Atharv.ai</h1>
            </div>
            
            <ul class="nav-menu">
                <li class="active" data-tab="chat"><i class="fas fa-comment"></i> <span>Chat</span></li>
                <li data-tab="settings"><i class="fas fa-cog"></i> <span>Settings</span></li>
                <li><i class="fas fa-history"></i> <span>History</span></li>
                <li><i class="fas fa-star"></i> <span>Upgrade</span></li>
                <li><i class="fas fa-question-circle"></i> <span>Help</span></li>
            </ul>
            
            <div class="user-section">
                <div class="user-avatar">U</div>
                <div class="user-info">
                    <div class="user-name">User</div>
                    <div class="user-status">Free Plan</div>
                </div>
            </div>
        </div>
        
        <div class="main-content">
            <div class="chat-header">
                <div class="chat-title">Chat with Atharv.ai</div>
                <div class="header-actions">
                    <button title="New chat"><i class="fas fa-plus"></i></button>
                    <button title="Clear history"><i class="fas fa-trash"></i></button>
                </div>
            </div>
            
            <div class="chat-messages" id="chatMessages">
                <div class="welcome-message">
                    <p>Hello! I'm Atharv.ai, your personal AI assistant. How can I help you today?</p>
                </div>
            </div>
            
            <div class="typing-indicator" id="typingIndicator">
                <span></span><span></span><span></span>
            </div>
            
            <div class="chat-input-container">
                <textarea class="chat-input" id="userInput" placeholder="Type your message here..." rows="1"></textarea>
                <button class="send-button" id="sendButton">
                    <i class="fas fa-paper-plane"></i>
                </button>
            </div>
        </div>
        
        <div class="settings-panel" id="settingsPanel">
            <h2 class="settings-title">Settings</h2>
            <div class="settings-group">
                <h3>Appearance</h3>
                <div class="settings-option">
                    <div class="option-label">Dark Mode</div>
                    <label class="switch">
                        <input type="checkbox"><span class="slider"></span>
                    </label>
                </div>
                <div class="settings-option">
                    <div class="option-label">Compact Mode</div>
                    <label class="switch">
                        <input type="checkbox"><span class="slider"></span>
                    </label>
                </div>
            </div>
            <div class="settings-group">
                <h3>AI Behavior</h3>
                <div class="settings-option">
                    <div class="option-label">Creative Responses</div>
                    <label class="switch">
                        <input type="checkbox" checked><span class="slider"></span>
                    </label>
                </div>
                <div class="settings-option">
                    <div class="option-label">Auto-correction</div>
                    <label class="switch">
                        <input type="checkbox" checked><span class="slider"></span>
                    </label>
                </div>
            </div>
            <div class="settings-group">
                <h3>Privacy</h3>
                <div class="settings-option">
                    <div class="option-label">Save Chat History</div>
                    <label class="switch">
                        <input type="checkbox" checked><span class="slider"></span>
                    </label>
                </div>
                <div class="settings-option">
                    <div class="option-label">Share Analytics</div>
                    <label class="switch">
                        <input type="checkbox"><span class="slider"></span>
                    </label>
                </div>
            </div>
        </div>
    </div>

    <script src="script.js"></script>
</body>
</html>
