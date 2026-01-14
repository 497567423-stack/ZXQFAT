<html lang="zh-CN">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
    <title>猪琪的美食冒险（卡通小猪版）</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: "微软雅黑", sans-serif;
        }

        body {
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            background-color: #f0f8ff;
            padding: 10px;
            touch-action: none; /* 禁用默认触屏行为 */
        }

        .game-container {
            position: relative;
            border: 5px solid #8b4513;
            border-radius: 10px;
            background-color: #e8f4f8;
            max-width: 100%;
            overflow: hidden;
        }

        #gameCanvas {
            display: block;
            width: 100%;
            height: auto;
        }

        .game-info {
            margin-top: 15px;
            font-size: 22px;
            color: #333;
            text-align: center;
        }

        .controls {
            margin-top: 10px;
            font-size: 16px;
            color: #666;
            text-align: center;
        }

        /* 电脑端攻击键提示 */
        .pc-attack-hint {
            position: absolute;
            top: 10px;
            right: 10px;
            background-color: rgba(0,0,0,0.6);
            color: white;
            padding: 8px 12px;
            border-radius: 5px;
            font-size: 14px;
            display: block;
        }

        .game-over {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            background-color: rgba(0, 0, 0, 0.8);
            color: white;
            padding: 30px;
            border-radius: 10px;
            font-size: 28px;
            text-align: center;
            display: none;
            z-index: 10;
        }

        .restart-btn {
            margin-top: 20px;
            padding: 10px 20px;
            font-size: 20px;
            background-color: #4CAF50;
            color: white;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            touch-action: manipulation;
        }

        .restart-btn:hover {
            background-color: #45a049;
        }

        /* 打击效果遮罩 */
        .hit-effect {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background-color: rgba(255,69,0,0.2);
            display: none;
            z-index: 5;
        }

        /* 移动端虚拟摇杆样式 */
        .mobile-controls {
            position: fixed;
            bottom: 20px;
            left: 0;
            width: 100%;
            display: flex;
            justify-content: space-between;
            padding: 0 20px;
            pointer-events: none; /* 防止遮挡游戏区域点击 */
            z-index: 8;
        }

        .joystick-container {
            width: 120px;
            height: 120px;
            position: relative;
            pointer-events: auto;
        }

        .joystick-base {
            width: 100%;
            height: 100%;
            background-color: rgba(0,0,0,0.3);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
        }

        .joystick-knob {
            width: 60px;
            height: 60px;
            background-color: rgba(255,255,255,0.8);
            border-radius: 50%;
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            touch-action: none;
        }

        .attack-btn {
            width: 80px;
            height: 80px;
            border-radius: 50%;
            background-color: rgba(255,0,0,0.7);
            color: white;
            font-size: 18px;
            border: none;
            display: flex;
            align-items: center;
            justify-content: center;
            pointer-events: auto;
            touch-action: manipulation;
        }

        .attack-btn:active {
            background-color: rgba(255,0,0,0.9);
        }

        /* 响应式适配 */
        @media (max-width: 768px) {
            .game-info {
                font-size: 18px;
            }
            .controls {
                font-size: 14px;
            }
            .game-over {
                font-size: 22px;
                padding: 20px;
            }
            .restart-btn {
                font-size: 18px;
                padding: 8px 16px;
            }
        }

        @media (min-width: 769px) {
            .mobile-controls {
                display: none; /* 电脑端隐藏虚拟摇杆 */
            }
        }
    </style>
</head>
<body>
    <div class="game-container">
        <canvas id="gameCanvas" width="800" height="600"></canvas>
        <div class="pc-attack-hint">攻击 (空格键) 冷却: <span id="attackHintCd">0</span></div>
        <div class="hit-effect" id="hitEffect"></div>
        <div class="game-over" id="gameOver">
            <p id="gameOverText"></p>
            <button class="restart-btn" onclick="restartGame()">重新开始</button>
        </div>
    </div>
    <div class="game-info">
        猪琪的体重: <span id="weight">100</span> 斤 (目标: 500斤) | 攻击冷却: <span id="attackCd">0</span>
    </div>
    <div class="controls">
        🖥️ 电脑端：方向键移动 | 空格键攻击 | 📱 手机端：左侧摇杆移动 | 右侧按钮攻击 | 🍗 鸡腿+5斤（吃掉1秒后重生） | 👹 冯川-5斤（需攻击后才能食用，会追逐猪琪）
    </div>

    <!-- 移动端虚拟控制按钮 -->
    <div class="mobile-controls">
        <div class="joystick-container" id="joystickContainer">
            <div class="joystick-base"></div>
            <div class="joystick-knob" id="joystickKnob"></div>
        </div>
        <button class="attack-btn" id="attackBtn" ontouchstart="handleMobileAttackStart()" ontouchend="handleMobileAttackEnd()">攻击</button>
    </div>

    <script>
        // 获取DOM元素
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const weightDisplay = document.getElementById('weight');
        const attackCdDisplay = document.getElementById('attackCd');
        const attackHintCd = document.getElementById('attackHintCd');
        const gameOverScreen = document.getElementById('gameOver');
        const gameOverText = document.getElementById('gameOverText');
        const hitEffect = document.getElementById('hitEffect');
        const joystickContainer = document.getElementById('joystickContainer');
        const joystickKnob = document.getElementById('joystickKnob');
        const attackBtn = document.getElementById('attackBtn');

        // 游戏核心配置（保留原优化参数）
        const GAME_CONFIG = {
            pigSize: 60,          // 猪琪大小（略增大适配卡通形象）
            foodSize: 40,         // 鸡腿大小
            bossSize: 60,         // 冯川大小
            moveSpeed: 5,         // 猪琪移动速度
            bossMoveSpeed: 1.8,   // 冯川移动速度（降低至1.8，更易躲避）
            chaseFactor: 0.8,     // 追逐权重
            randomFactor: 0.2,    // 随机移动权重
            initialWeight: 100,   // 初始体重
            winWeight: 500,       // 通关体重（从200改为500）
            foodWeightGain: 5,    // 食物增加体重
            bossWeightLoss: 5,    // 冯川减少体重
            foodCount: 30,        // 初始食物数量
            bossCount: 3,         // BOSS数量
            attackRange: 80,      // 攻击范围（适配猪琪新大小）
            attackCd: 800,        // 攻击冷却时间（毫秒）
            hitDuration: 200,     // 打击效果显示时间
            bossHp: 2,            // BOSS血量
            attackDamage: 1,      // 每次攻击伤害
            foodRefreshDelay: 1000// 食物刷新延迟（1秒）
        };

        // 游戏状态
        let gameState = {
            pig: { x: canvas.width/2, y: canvas.height/2, dx: 0, dy: 0 },
            foods: [],
            bosses: [],
            weight: GAME_CONFIG.initialWeight,
            gameOver: false,
            // 键盘/触屏状态
            keys: {
                ArrowUp: false,
                ArrowDown: false,
                ArrowLeft: false,
                ArrowRight: false,
                Space: false
            },
            // 攻击状态
            attack: {
                isAttacking: false,
                lastAttackTime: 0,
                currentCd: 0
            },
            // 移动端摇杆状态
            joystick: {
                isActive: false,
                startX: 0,
                startY: 0,
                currentX: 0,
                currentY: 0,
                maxDistance: 60 // 摇杆最大移动距离
            }
        };

        // 初始化食物（生成初始30个）
        function initFoods() {
            gameState.foods = [];
            for (let i = 0; i < GAME_CONFIG.foodCount; i++) {
                addNewFood();
            }
        }

        // 新增：生成单个新食物（随机位置）
        function addNewFood() {
            const food = {
                x: Math.random() * (canvas.width - GAME_CONFIG.foodSize),
                y: Math.random() * (canvas.height - GAME_CONFIG.foodSize),
                eaten: false
            };
            gameState.foods.push(food);
        }

        // 新增：食物刷新函数（延迟1秒重生）
        function refreshFood(foodIndex) {
            setTimeout(() => {
                if (!gameState.gameOver) {
                    // 重置该食物状态，重新分配随机位置
                    gameState.foods[foodIndex] = {
                        x: Math.random() * (canvas.width - GAME_CONFIG.foodSize),
                        y: Math.random() * (canvas.height - GAME_CONFIG.foodSize),
                        eaten: false
                    };
                }
            }, GAME_CONFIG.foodRefreshDelay);
        }

        // 初始化BOSS
        function initBosses() {
            gameState.bosses = [];
            for (let i = 0; i < GAME_CONFIG.bossCount; i++) {
                gameState.bosses.push({
                    x: Math.random() * (canvas.width - GAME_CONFIG.bossSize),
                    y: Math.random() * (canvas.height - GAME_CONFIG.bossSize),
                    eaten: false,
                    defeated: false,
                    hp: GAME_CONFIG.bossHp,
                    hitFrame: 0
                });
            }
        }

        // 初始化游戏
        function initGame() {
            gameState = {
                pig: { x: canvas.width/2, y: canvas.height/2, dx: 0, dy: 0 },
                foods: [],
                bosses: [],
                weight: GAME_CONFIG.initialWeight,
                gameOver: false,
                // 键盘/触屏状态
                keys: {
                    ArrowUp: false,
                    ArrowDown: false,
                    ArrowLeft: false,
                    ArrowRight: false,
                    Space: false
                },
                // 攻击状态
                attack: {
                    isAttacking: false,
                    lastAttackTime: 0,
                    currentCd: 0
                },
                // 移动端摇杆状态
                joystick: {
                    isActive: false,
                    startX: 0,
                    startY: 0,
                    currentX: 0,
                    currentY: 0,
                    maxDistance: 60
                }
            };
            
            initFoods();
            initBosses();
            weightDisplay.textContent = gameState.weight;
            attackCdDisplay.textContent = 0;
            attackHintCd.textContent = 0;
            gameOverScreen.style.display = 'none';
            resetJoystick(); // 重置摇杆位置
            gameLoop();
        }

        // 绘制猪琪（核心优化：卡通小猪样式）
        function drawPig() {
            const { x, y } = gameState.pig;
            const isAttacking = gameState.attack.isAttacking;
            const pigHalf = GAME_CONFIG.pigSize / 2;
            const headX = x + pigHalf;
            const headY = y + pigHalf;
            
            // 攻击范围显示
            if (isAttacking) {
                ctx.fillStyle = 'rgba(255,0,0,0.2)';
                ctx.beginPath();
                ctx.arc(headX, headY, GAME_CONFIG.attackRange/2, 0, Math.PI * 2);
                ctx.fill();
            }
            
            // 1. 猪身体（椭圆形，更卡通）
            ctx.fillStyle = '#f8c471';
            ctx.beginPath();
            ctx.ellipse(headX, headY + 10, pigHalf, pigHalf - 5, 0, 0, Math.PI * 2);
            ctx.fill();
            
            // 身体阴影（增加立体感）
            ctx.fillStyle = '#f5b041';
            ctx.beginPath();
            ctx.ellipse(headX + 5, headY + 12, pigHalf - 3, pigHalf - 8, 0, 0, Math.PI * 2);
            ctx.fill();
            
            // 2. 猪脑袋（圆形）
            ctx.fillStyle = '#f8c471';
            ctx.beginPath();
            ctx.arc(headX, headY - 15, pigHalf - 10, 0, Math.PI * 2);
            ctx.fill();
            
            // 3. 猪耳朵（攻击时变大）
            const earSize = isAttacking ? 15 : 12;
            ctx.fillStyle = '#f5b041';
            // 左耳朵
            ctx.beginPath();
            ctx.ellipse(headX - 18, headY - 25, earSize, earSize + 5, Math.PI/4, 0, Math.PI * 2);
            ctx.fill();
            // 右耳朵
            ctx.beginPath();
            ctx.ellipse(headX + 18, headY - 25, earSize, earSize + 5, -Math.PI/4, 0, Math.PI * 2);
            ctx.fill();
            
            // 4. 猪眼睛（弯弯的，更可爱）
            ctx.fillStyle = 'black';
            const eyeSize = isAttacking ? 4 : 3;
            // 左眼
            ctx.beginPath();
            ctx.arc(headX - 10, headY - 18, eyeSize, 0, Math.PI * 2);
            ctx.fill();
            // 右眼
            ctx.beginPath();
            ctx.arc(headX + 10, headY - 18, eyeSize, 0, Math.PI * 2);
            ctx.fill();
            
            // 5. 猪鼻子（椭圆，更卡通）
            const noseSize = isAttacking ? 12 : 10;
            ctx.fillStyle = '#e67e22';
            ctx.beginPath();
            ctx.ellipse(headX, headY - 8, noseSize, noseSize - 3, 0, 0, Math.PI * 2);
            ctx.fill();
            
            // 6. 鼻孔
            ctx.fillStyle = 'brown';
            ctx.beginPath();
            ctx.arc(headX - 4, headY - 8, 2, 0, Math.PI * 2);
            ctx.fill();
            ctx.beginPath();
            ctx.arc(headX + 4, headY - 8, 2, 0, Math.PI * 2);
            ctx.fill();
            
            // 7. 腮红（粉色，增加可爱度）
            ctx.fillStyle = 'rgba(255, 182, 193, 0.6)';
            ctx.beginPath();
            ctx.arc(headX - 18, headY - 12, 8, 0, Math.PI * 2);
            ctx.fill();
            ctx.beginPath();
            ctx.arc(headX + 18, headY - 12, 8, 0, Math.PI * 2);
            ctx.fill();
            
            // 8. 微笑的嘴巴
            ctx.strokeStyle = 'brown';
            ctx.lineWidth = 2;
            ctx.beginPath();
            ctx.arc(headX, headY - 3, 8, 0.2 * Math.PI, 0.8 * Math.PI);
            ctx.stroke();
        }

        // 绘制食物（真实鸡腿）
        function drawFoods() {
            gameState.foods.forEach(food => {
                if (!food.eaten) {
                    const centerX = food.x + GAME_CONFIG.foodSize/2;
                    const centerY = food.y + GAME_CONFIG.foodSize/2;

                    // 1. 绘制鸡腿骨头（浅棕色）
                    ctx.fillStyle = '#d2b48c';
                    ctx.beginPath();
                    ctx.moveTo(centerX + 10, centerY - 5);
                    ctx.lineTo(centerX + 20, centerY - 10);
                    ctx.lineTo(centerX + 18, centerY - 5);
                    ctx.lineTo(centerX + 10, centerY);
                    ctx.fill();

                    // 骨头纹理
                    ctx.strokeStyle = '#b8860b';
                    ctx.lineWidth = 1;
                    ctx.beginPath();
                    ctx.moveTo(centerX + 12, centerY - 8);
                    ctx.lineTo(centerX + 16, centerY - 3);
                    ctx.stroke();

                    // 2. 绘制鸡腿肉（金黄色渐变效果）
                    // 鸡肉主体
                    ctx.fillStyle = '#ffcc66';
                    ctx.beginPath();
                    ctx.ellipse(centerX, centerY, GAME_CONFIG.foodSize/2, GAME_CONFIG.foodSize/3, 0, 0, Math.PI * 2);
                    ctx.fill();

                    // 鸡肉阴影（增加立体感）
                    ctx.fillStyle = '#ff9933';
                    ctx.beginPath();
                    ctx.ellipse(centerX + 5, centerY + 3, GAME_CONFIG.foodSize/2 - 3, GAME_CONFIG.foodSize/3 - 3, 0, 0, Math.PI * 2);
                    ctx.fill();

                    // 3. 绘制鸡皮纹理
                    ctx.strokeStyle = '#cc7722';
                    ctx.lineWidth = 2;
                    ctx.beginPath();
                    ctx.arc(centerX, centerY, GAME_CONFIG.foodSize/2 - 2, 0.2 * Math.PI, 0.8 * Math.PI);
                    ctx.stroke();

                    // 4. 鸡腿标识文字
                    ctx.fillStyle = 'white';
                    ctx.font = '12px Arial';
                    ctx.textAlign = 'center';
                    ctx.fillText('鸡腿', centerX, centerY + GAME_CONFIG.foodSize/2 + 5);
                }
            });
        }

        // 绘制BOSS冯川
        function drawBosses() {
            gameState.bosses.forEach(boss => {
                if (!boss.eaten && !boss.defeated) {
                    if (boss.hitFrame % 2 === 0) {
                        ctx.globalAlpha = 0.5;
                    } else {
                        ctx.globalAlpha = 1;
                    }
                    
                    ctx.fillStyle = '#e74c3c';
                    ctx.beginPath();
                    ctx.arc(boss.x + GAME_CONFIG.bossSize/2, boss.y + GAME_CONFIG.bossSize/2, GAME_CONFIG.bossSize/2, 0, Math.PI * 2);
                    ctx.fill();
                    
                    ctx.fillStyle = 'white';
                    ctx.beginPath();
                    ctx.arc(boss.x + 20, boss.y + 20, 8, 0, Math.PI * 2);
                    ctx.arc(boss.x + 40, boss.y + 20, 8, 0, Math.PI * 2);
                    ctx.fill();
                    
                    ctx.fillStyle = 'black';
                    ctx.beginPath();
                    ctx.arc(boss.x + 20, boss.y + 20, 4, 0, Math.PI * 2);
                    ctx.arc(boss.x + 40, boss.y + 20, 4, 0, Math.PI * 2);
                    ctx.fill();
                    
                    ctx.globalAlpha = 1;
                    ctx.fillStyle = '#333';
                    ctx.fillRect(boss.x + 10, boss.y - 15, GAME_CONFIG.bossSize - 20, 8);
                    ctx.fillStyle = '#e74c3c';
                    const hpWidth = (boss.hp / GAME_CONFIG.bossHp) * (GAME_CONFIG.bossSize - 20);
                    ctx.fillRect(boss.x + 10, boss.y - 15, hpWidth, 8);
                    
                    ctx.fillStyle = 'white';
                    ctx.font = '14px Arial';
                    ctx.textAlign = 'center';
                    ctx.fillText('冯川', boss.x + GAME_CONFIG.bossSize/2, boss.y + GAME_CONFIG.bossSize/2 + 20);
                    
                    if (boss.hitFrame > 0) {
                        boss.hitFrame--;
                    }
                } else if (boss.defeated && !boss.eaten) {
                    ctx.fillStyle = '#ec7063';
                    ctx.beginPath();
                    ctx.arc(boss.x + GAME_CONFIG.bossSize/2, boss.y + GAME_CONFIG.bossSize/2, GAME_CONFIG.bossSize/2, 0, Math.PI * 2);
                    ctx.fill();
                    
                    ctx.fillStyle = 'white';
                    ctx.font = '14px Arial';
                    ctx.textAlign = 'center';
                    ctx.fillText('可食用', boss.x + GAME_CONFIG.bossSize/2, boss.y + GAME_CONFIG.bossSize/2 + 20);
                }
            });
        }

        // 移动BOSS（追逐猪琪）
        function moveBosses() {
            const pigCenterX = gameState.pig.x + GAME_CONFIG.pigSize/2;
            const pigCenterY = gameState.pig.y + GAME_CONFIG.pigSize/2;
            
            gameState.bosses.forEach(boss => {
                if (!boss.eaten && !boss.defeated) {
                    const bossCenterX = boss.x + GAME_CONFIG.bossSize/2;
                    const bossCenterY = boss.y + GAME_CONFIG.bossSize/2;
                    
                    // 计算朝向猪琪的方向向量
                    const dxToPig = pigCenterX - bossCenterX;
                    const dyToPig = pigCenterY - bossCenterY;
                    
                    // 归一化方向向量（确保移动速度恒定）
                    const distance = Math.hypot(dxToPig, dyToPig);
                    const normalizedDx = dxToPig / distance;
                    const normalizedDy = dyToPig / distance;
                    
                    // 混合追逐移动和随机移动
                    const chaseDx = normalizedDx * GAME_CONFIG.chaseFactor;
                    const chaseDy = normalizedDy * GAME_CONFIG.chaseFactor;
                    const randomDx = (Math.random() - 0.5) * 2 * GAME_CONFIG.randomFactor;
                    const randomDy = (Math.random() - 0.5) * 2 * GAME_CONFIG.randomFactor;
                    
                    // 最终移动方向
                    const finalDx = (chaseDx + randomDx) * GAME_CONFIG.bossMoveSpeed;
                    const finalDy = (chaseDy + randomDy) * GAME_CONFIG.bossMoveSpeed;
                    
                    // 更新BOSS位置
                    boss.x += finalDx;
                    boss.y += finalDy;
                    
                    // 边界检测
                    if (boss.x < 0) boss.x = 0;
                    if (boss.x > canvas.width - GAME_CONFIG.bossSize) boss.x = canvas.width - GAME_CONFIG.bossSize;
                    if (boss.y < 0) boss.y = 0;
                    if (boss.y > canvas.height - GAME_CONFIG.bossSize) boss.y = canvas.height - GAME_CONFIG.bossSize;
                }
            });
        }

        // 攻击检测
        function checkAttack() {
            const now = Date.now();
            const { attack } = gameState;
            const pigCenterX = gameState.pig.x + GAME_CONFIG.pigSize/2;
            const pigCenterY = gameState.pig.y + GAME_CONFIG.pigSize/2;
            
            attack.currentCd = Math.max(0, GAME_CONFIG.attackCd - (now - attack.lastAttackTime));
            attackCdDisplay.textContent = Math.ceil(attack.currentCd / 100);
            attackHintCd.textContent = Math.ceil(attack.currentCd / 100);
            
            if (gameState.keys.Space && attack.currentCd === 0) {
                attack.isAttacking = true;
                attack.lastAttackTime = now;
                
                hitEffect.style.display = 'block';
                setTimeout(() => {
                    hitEffect.style.display = 'none';
                }, GAME_CONFIG.hitDuration);
                
                gameState.bosses.forEach(boss => {
                    if (!boss.eaten && !boss.defeated) {
                        const bossCenterX = boss.x + GAME_CONFIG.bossSize/2;
                        const bossCenterY = boss.y + GAME_CONFIG.bossSize/2;
                        const distance = Math.hypot(pigCenterX - bossCenterX, pigCenterY - bossCenterY);
                        
                        if (distance < GAME_CONFIG.attackRange) {
                            boss.hp -= GAME_CONFIG.attackDamage;
                            boss.hitFrame = 10;
                            
                            if (boss.hp <= 0) {
                                boss.defeated = true;
                            }
                        }
                    }
                });
                
                setTimeout(() => {
                    attack.isAttacking = false;
                }, GAME_CONFIG.hitDuration);
                
                // 重置攻击按键状态
                gameState.keys.Space = false;
            }
        }

        // 碰撞检测（保留食物刷新触发）
        function checkCollisions() {
            const pigRect = {
                x: gameState.pig.x,
                y: gameState.pig.y,
                width: GAME_CONFIG.pigSize,
                height: GAME_CONFIG.pigSize
            };
            
            // 食物碰撞检测
            gameState.foods.forEach((food, index) => {
                if (!food.eaten) {
                    const foodRect = {
                        x: food.x,
                        y: food.y,
                        width: GAME_CONFIG.foodSize,
                        height: GAME_CONFIG.foodSize
                    };
                    
                    if (checkRectCollision(pigRect, foodRect)) {
                        food.eaten = true;
                        gameState.weight += GAME_CONFIG.foodWeightGain;
                        weightDisplay.textContent = gameState.weight;
                        // 触发食物刷新
                        refreshFood(index);
                    }
                }
            });
            
            // BOSS碰撞检测
            gameState.bosses.forEach(boss => {
                if (!boss.eaten) {
                    const bossRect = {
                        x: boss.x,
                        y: boss.y,
                        width: GAME_CONFIG.bossSize,
                        height: GAME_CONFIG.bossSize
                    };
                    
                    if (checkRectCollision(pigRect, bossRect)) {
                        if (boss.defeated) {
                            boss.eaten = true;
                            gameState.weight -= GAME_CONFIG.bossWeightLoss;
                            if (gameState.weight < 0) gameState.weight = 0;
                            weightDisplay.textContent = gameState.weight;
                        } else {
                            gameOver(false);
                        }
                    }
                }
            });
            
            // 通关检测
            if (gameState.weight >= GAME_CONFIG.winWeight) {
                gameOver(true);
            }
        }

        // 矩形碰撞检测
        function checkRectCollision(rect1, rect2) {
            return rect1.x < rect2.x + rect2.width &&
                   rect1.x + rect1.width > rect2.x &&
                   rect1.y < rect2.y + rect2.height &&
                   rect1.y + rect1.height > rect2.y;
        }

        // 更新猪的位置（适配移动端摇杆）
        function updatePigPosition() {
            let { x, y } = gameState.pig;
            const joystick = gameState.joystick;
            
            // 电脑端键盘控制
            if (gameState.keys.ArrowUp) y -= GAME_CONFIG.moveSpeed;
            if (gameState.keys.ArrowDown) y += GAME_CONFIG.moveSpeed;
            if (gameState.keys.ArrowLeft) x -= GAME_CONFIG.moveSpeed;
            if (gameState.keys.ArrowRight) x += GAME_CONFIG.moveSpeed;
            
            // 移动端摇杆控制
            if (joystick.isActive) {
                // 计算摇杆偏移量
                const dx = joystick.currentX - joystick.startX;
                const dy = joystick.currentY - joystick.startY;
                const distance = Math.hypot(dx, dy);
                
                if (distance > 0) {
                    // 归一化方向
                    const normalizedDx = dx / distance;
                    const normalizedDy = dy / distance;
                    
                    // 应用移动
                    x += normalizedDx * GAME_CONFIG.moveSpeed;
                    y += normalizedDy * GAME_CONFIG.moveSpeed;
                }
            }
            
            // 边界检测
            if (x < 0) x = 0;
            if (x > canvas.width - GAME_CONFIG.pigSize) x = canvas.width - GAME_CONFIG.pigSize;
            if (y < 0) y = 0;
            if (y > canvas.height - GAME_CONFIG.pigSize) y = canvas.height - GAME_CONFIG.pigSize;
            
            gameState.pig.x = x;
            gameState.pig.y = y;
        }

        // 游戏结束
        function gameOver(isWin) {
            gameState.gameOver = true;
            gameOverScreen.style.display = 'block';
            
            if (isWin) {
                gameOverText.textContent = `恭喜！猪琪达到了${GAME_CONFIG.winWeight}斤，通关成功！`;
            } else {
                gameOverText.textContent = `游戏结束！猪琪被冯川攻击了，体重：${gameState.weight}斤`;
            }
        }

        // 重新开始游戏
        function restartGame() {
            initGame();
        }

        // 游戏主循环
        function gameLoop() {
            if (gameState.gameOver) return;
            
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            
            updatePigPosition();
            moveBosses();
            checkAttack();
            checkCollisions();
            
            drawPig();
            drawFoods();
            drawBosses();
            
            requestAnimationFrame(gameLoop);
        }

        // ==================== 移动端控制逻辑 ====================
        // 重置摇杆位置
        function resetJoystick() {
            const joystick = gameState.joystick;
            joystick.isActive = false;
            joystick.currentX = joystickContainer.offsetLeft + joystickContainer.offsetWidth / 2;
            joystick.currentY = joystickContainer.offsetTop + joystickContainer.offsetHeight / 2;
            joystick.startX = joystick.currentX;
            joystick.startY = joystick.currentY;
            
            // 更新UI
            joystickKnob.style.transform = 'translate(-50%, -50%)';
        }

        // 处理摇杆触摸开始
        function handleJoystickStart(e) {
            e.preventDefault();
            if (gameState.gameOver) return;
            
            const joystick = gameState.joystick;
            joystick.isActive = true;
            
            // 获取触摸位置
            const touch = e.touches[0];
            joystick.startX = touch.clientX;
            joystick.startY = touch.clientY;
            joystick.currentX = touch.clientX;
            joystick.currentY = touch.clientY;
            
            updateJoystickUI();
        }

        // 处理摇杆触摸移动
        function handleJoystickMove(e) {
            e.preventDefault();
            if (!gameState.joystick.isActive || gameState.gameOver) return;
            
            const joystick = gameState.joystick;
            const touch = e.touches[0];
            
            // 计算摇杆最大移动范围
            const dx = touch.clientX - joystick.startX;
            const dy = touch.clientY - joystick.startY;
            const distance = Math.hypot(dx, dy);
            
            if (distance > joystick.maxDistance) {
                // 限制在最大范围内
                const ratio = joystick.maxDistance / distance;
                joystick.currentX = joystick.startX + dx * ratio;
                joystick.currentY = joystick.startY + dy * ratio;
            } else {
                joystick.currentX = touch.clientX;
                joystick.currentY = touch.clientY;
            }
            
            updateJoystickUI();
        }

        // 处理摇杆触摸结束
        function handleJoystickEnd(e) {
            e.preventDefault();
            resetJoystick();
        }

        // 更新摇杆UI位置
        function updateJoystickUI() {
            const joystick = gameState.joystick;
            const containerRect = joystickContainer.getBoundingClientRect();
            
            // 计算相对位置
            const x = joystick.currentX - containerRect.left - containerRect.width / 2;
            const y = joystick.currentY - containerRect.top - containerRect.height / 2;
            
            // 更新旋钮位置
            joystickKnob.style.transform = `translate(${x}px, ${y}px)`;
        }

        // 移动端攻击按钮处理
        function handleMobileAttackStart() {
            if (gameState.gameOver) return;
            gameState.keys.Space = true;
        }

        function handleMobileAttackEnd() {
            // 由攻击检测逻辑自动重置，这里仅做保险
            gameState.keys.Space = false;
        }

        // ==================== 事件监听 ====================
        // 键盘事件监听
        document.addEventListener('keydown', (e) => {
            if (gameState.gameOver) return;
            
            if (e.key in gameState.keys) {
                gameState.keys[e.key] = true;
            }
        });

        document.addEventListener('keyup', (e) => {
            if (e.key in gameState.keys) {
                gameState.keys[e.key] = false;
            }
        });

        // 移动端摇杆事件监听
        joystickKnob.addEventListener('touchstart', handleJoystickStart);
        document.addEventListener('touchmove', handleJoystickMove);
        document.addEventListener('touchend', handleJoystickEnd);
        document.addEventListener('touchcancel', handleJoystickEnd);

        // 初始化游戏
        initGame();
    </script>
</body>
</html>
